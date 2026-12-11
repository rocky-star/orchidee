# Research: Turbo Vision (`magiblot/tvision`) & Visual Basic for DOS Architecture

This document catalogs the core architectural patterns of Borland Turbo
Vision 2.0 (specifically the modernized `magiblot/tvision` C++ port in
`tvision/`) and Microsoft Visual Basic for MS-DOS 1.0 (in `vbdos/` and
first-party documentation).
It concludes with a boundary analysis identifying which patterns to
preserve vs. modernize across Orchidée's **Compositor** (Surface Tree +
C API) and **Python Toolkit** (native async, signal/slot, widgets,
window manager).

---

## 1. View / Group Hierarchy, Z-Order, Clipping, and Shadows

### 1.1 Tree Structure and Circular Z-Order

In `tvision/include/tvision/views.h` and `tvision/source/tvision/tgroup.cpp`,
every visual element derives from `TView` (holding `origin`, `size`,
`state`, `options`, `eventMask`, `growMode`, `dragMode`, `helpCtx`,
`cursor`, `owner`, and `next`).
Container nodes derive from `TGroup : public TView`, adding `last`,
`current`, `clip`, `phase`, `buffer`, `lockFlag`, and `endState`.

`TGroup` stores children in a **circular singly-linked list** anchored
at `TGroup::last`:

- `TGroup::first()` (`tgroup.cpp:216-222`) returns `last ? last->next : 0`.
  Thus `first()` is the **frontmost (topmost)** view in Z-order, and
  `last` is the **backmost (bottommost)** view (for example,
  `TDesktop::background` or `TWindow::frame` when inserted last, though
  `TWindow` inserts `frame` first and later children on top of or
  around it depending on `insertBefore`).
- `TGroup::insert(p)` (`tgroup.cpp:386-389`) calls
  `insertBefore(p, first())`, placing new views at the front of the
  list (`last->next`).
- `TView::nextView()` (`tview.cpp:658-664`) walks forward toward `last`
  (returning `0` at `owner->last`), while `TView::prev()` walks the
  circular ring until `res->next == this`.
- `TView::makeFirst()` and `TView::putInFrontOf(Target)`
  (`tview.cpp:607-610, 693-726`) relink a child in Z-order and perform
  minimal occlusion-aware redraws via `drawHide` / `drawShow` without
  repainting the whole screen.

### 1.2 Cell Model (`TScreenCell`) and Row Buffers (`TDrawBuffer`)

Original Borland DOS Turbo Vision packed each screen cell into a 16-bit
`ushort` (`char character; uchar attribute;` under `__BORLANDC__` in
`include/tvision/scrncell.h:17-25`).
`magiblot/tvision` generalizes `TScreenCell` (`scrncell.h:233-244`)
into a trivially copyable struct pairing:

1. `TScreenCharacter` (`scrncell.h:77-107`): stores up to 15 bytes of
   UTF-8 text plus 4-bit flags (`fWide`, `fTrail`, `fOverflow`) so
   double-width glyphs and combining marks occupy two cells cleanly.
2. `TColorAttr` (`include/tvision/colors.h:592-645`): a 64-bit packed
   attribute encoding foreground (`27` bits: `TColorDefault`,
   4-bit `TColorBIOS`, 24-bit `TColorRGB`, or 8-bit `TColorXTerm`),
   background (`27` bits), and `10` style bits (`slBold`, `slItalic`,
   `slUnderline`, `slBlink`, `slReverse`, `slStrike`, and private
   `slWindowShadow = 0x200`).

Views normally compose a single row at a time into a `TDrawBuffer`
(`include/tvision/drawbuf.h`, `source/tvision/drivers.cpp`) using
`moveChar`, `moveStr`, `moveCStr` (toggling foreground/highlight colors
on `~`), `moveBuf`, `putChar`, and `putAttribute`, then flush spans via
`TView::writeBuf`, `writeLine`, `writeStr`, or `writeChar`.
`magiblot/tvision` also introduces `TDrawSurface` and `TSurfaceView`
(`include/tvision/surface.h`, `source/tvision/tsurface.cpp`), providing
a 2D `TScreenCell` offscreen canvas with viewport offset `delta`.

### 1.3 Overdraw-Free Recursive Span Clipping (`TView::writeView`)

Turbo Vision avoids a painter's-algorithm full-screen redraw by clipping
each horizontal scanline span at write time (`source/tvision/tvwrite.cpp`):

1. `TVWrite::L0` clips the local `(x, y, count)` span to `[0, dest->size.x)`
   and checks `0 <= Y < dest->size.y`.
2. `TVWrite::L10` transforms `X`, `Y`, `Count` into `owner`'s coordinates
   (requires `dest->state & sfVisible`), and clips against `owner->clip`
   (`TRect` damage/clip rect used during `drawUnderRect` and unbuffered
   `draw()`).
3. `TVWrite::L20` walks siblings from `owner->last->next` (`first()`,
   frontmost) down to `Target`:
   - If a visible sibling `next` covers the entire span `[X, Count)`, the
     write terminates immediately (zero overdraw).
   - If `next` covers the left portion, `X` advances past `next`.
   - If `next` splits the span in the middle (`X < next->origin.x` and
     `Count > next->origin.x + next->size.x`), `TVWrite::L30` saves the
     right-hand state, recurses on the left sub-span, and then resumes
     the right sub-span (`X = esi`).
4. `TVWrite::L40` / `L50` triggers when `L20` reaches `Target`:
   - If `owner->buffer != 0` (buffered group, `ofBuffered`), cells are
     written into `owner->buffer` (and if `owner->buffer ==
     TScreen::screenBuffer`, forwarded to `THardwareInfo::screenWrite` ->
     `DisplayBuffer::screenWrite` in `source/platform/dispbuff.cpp:77-99`,
     which marks per-row dirty ranges `rowDamage[y]`).
   - If `owner->lockFlag == 0`, `L40` recurses upward via `L10(owner)` so
     the span continues clipping against `owner`'s ancestors up to the
     root `TProgram`.
   - `TGroup::lock()` / `unlock()` (`tgroup.cpp:431-435, 555-559`)
     batches multi-child updates on buffered groups and triggers a single
     `drawView()` flush when `lockFlag` returns to `0`.

Separately, `TView::exposed()` (`source/tvision/tvexposd.cpp`) runs an
analogous top-down visibility check before `TView::drawView()` calls
`draw()`, skipping `draw()` altogether for completely occluded views.

### 1.4 Translucent / Dimmed Drop Shadows

Views with `state & sfShadow` (such as `TWindow`, `TDialog`, and
`TMenuBox`) cast a shadow of `shadowSize = {2, 1}` columns/rows to the
right and bottom (`source/tvision/tview.cpp:35`).
Crucially, Turbo Vision does **not** draw opaque shadow characters:

- In `TVWrite::L20` (`tvwrite.cpp:167-191`), when an underlying view's
  scanline passes under a sibling's shadow region (rows
  `origin.y + shadowSize.y` to `origin.y + size.y + shadowSize.y - 1`,
  and columns `origin.x + size.x` to `origin.x + size.x + shadowSize.x`
  or bottom strip `origin.x + shadowSize.x` to
  `origin.x + size.x + shadowSize.x`), `TVWrite` increments shadow
  counter `edx` and splits via `L30`, allowing the underlying view's
  **characters** to pass through.
- In `TVWrite::copyCell` / `copyShort2Cell`, when `edx != 0`,
  `TVWrite::applyShadow` (`tvwrite.cpp:61-86`) replaces the cell's
  attribute while preserving its glyph:
  - In Borland 8-bit BIOS mode, it checks against `shadowAttr` (`0x08`,
    dark gray on black) or `shadowAttrInv` (`0x80`) to avoid double
    application, falling back to `shadowAttr` or `shadowAttrInv` if the
    underlying background is black (`!(attr & 0xF0)`).
  - In `magiblot/tvision`, `applyShadow` tests the private style bit
    `slWindowShadow` (`colors.h:588`) so nested shadows never re-darken
    an already shadowed cell, applies `shadowAttr` (or
    `shadowAttr.reversed()` when `attr.getBackground().toBIOS(false) ==
    0`), and sets `slWindowShadow`.
- When a shadowed view moves or hides, `TView::locate` and
  `TView::drawUnderView` (`tview.cpp:394-402, 595-604`) expand the
  dirty `TRect` by `shadowSize` so uncovered cells re-render without
  stale shadow attributes.

---

## 2. Event and Command Routing

### 2.1 `TEvent` Union and Input Queueing

`TEvent` (`include/tvision/system.h:241-253`) is a tagged union of:

- `what`: bitmask (`evMouseDown`, `evMouseUp`, `evMouseMove`,
  `evMouseAuto`, `evMouseWheel`, `evKeyDown`, `evCommand`,
  `evBroadcast`, `evNothing = 0`).
- `mouse` (`MouseEventType`, `system.h:69-76`): `where`, `eventFlags`
  (`meMouseMoved`, `meDoubleClick`, `meTripleClick`),
  `controlKeyState`, `buttons`, `wheel`.
- `keyDown` (`KeyDownEvent`, `system.h:192-205`): BIOS `keyCode` /
  `charScan`, `controlKeyState`, plus `magiblot/tvision`'s UTF-8 `text`
  buffer and `textLength` (allowing IME/Unicode input and bracketed
  paste detection via `kbPaste` in `tevent.cpp:310-408`).
- `message` (`MessageEvent`, `system.h:217-239`): `command` (`ushort`)
  and payload union (`infoPtr`, `infoLong`, `infoWord`, `infoInt`,
  `infoByte`, `infoChar`).

### 2.2 `getEvent` / `putEvent` / `idle` Loop

`TProgram::getEvent` (`source/tvision/tprogram.cpp:134-167`):

1. Checks the **single-slot** pushback buffer `TProgram::pending`
   (populated by `TProgram::putEvent`, `tprogram.cpp:307-310`).
   Note that `putEvent` overwrites `pending` rather than maintaining a
   FIFO queue; it is designed for immediate single-event re-injection
   (for example, a button or menu converting `evKeyDown` into
   `evCommand`, or a modal menu forwarding an outside click).
2. Otherwise waits via `TEventQueue::waitForEvents(eventWaitTimeout())`
   (bounded by `TProgram::eventTimeoutMs = 20` ms and `timerQueue`),
   polls `getMouseEvent()`, then `getKeyEvent()`, and if neither yields
   an event, calls `TProgram::idle()` (`tprogram.cpp:217-229`).
   `idle()` updates `statusLine`, broadcasts `cmCommandSetChanged` if
   `commandSetChanged` is set, and fires expired timers as `evBroadcast`
   (`cmTimerExpired`).
3. Before returning the event to the active `TGroup::execute()` loop,
   `TProgram::getEvent` gives `statusLine` first shot at `evKeyDown` and
   clicks inside `statusLine`, and intercepts `cmScreenChanged`
   (`SIGWINCH` / terminal resize) to invoke `setScreenMode`.

### 2.3 Three-Mode Routing in `TGroup::handleEvent`

`TGroup::handleEvent` (`source/tvision/tgroup.cpp:324-384`) partitions
events using two masks from `include/tvision/views.h:199-200`:

- `positionalEvents = evMouse & ~evMouseWheel` (`evMouseDown`,
  `evMouseUp`, `evMouseMove`, `evMouseAuto`).
- `focusedEvents = evKeyboard | evCommand` (`evKeyDown`, `evCommand`).
- Everything else (notably `evBroadcast` and `evMouseWheel`) falls into
  the **broadcast** branch.

Routing behavior in `TGroup::handleEvent`:

1. **Focused routing (`focusedEvents`)**:
   - **Phase 1 (`phPreProcess`)**: `forEach` child in front-to-back
     Z-order; only children with `options & ofPreProcess` (such as
     `TMenuBar`, `TStatusLine`, `TButton`, `TLabel`) receive the event.
   - **Phase 2 (`phFocused`)**: Only `current` (the focused child)
     receives the event.
   - **Phase 3 (`phPostProcess`)**: `forEach` child with
     `options & ofPostProcess` (for example, `TButton` handling Alt/plain
     hotkeys or `TLabel` focusing its `link` when no focused editor
     consumed the key).
2. **Positional routing (`positionalEvents`)**:
   - Dispatches via `firstThat(hasMouse, &event)` to the **topmost**
     visible child whose `containsMouse(event)` returns `True`
     (front-to-back hit-testing).
   - `TView::handleEvent` (`tview.cpp:551-559`) automatically handles
     unfocused `evMouseDown` on `ofSelectable` views by calling
     `focus()` and clearing the event unless `ofFirstClick` is set.
3. **Broadcast routing (`else`, e.g., `evBroadcast`, `evMouseWheel`)**:
   - Iterates `forEach(doHandleEvent, &hs)` across all children matching
     `eventMask`.
   - `message(receiver, what, command, infoPtr)` (`misc.cpp:23-37`)
     constructs a synchronous `TEvent` and invokes
     `receiver->handleEvent(event)` directly, returning `infoPtr` if the
     event was cleared (`evNothing`)—an idiomatic request-reply pattern
     (for example, `cmSelectWindowNum` or `cmDefault`).

Every handler signals consumption by calling `clearEvent(event)`
(`event.what = evNothing; event.message.infoPtr = this;`).
Disabled views (`state & sfDisabled`) are skipped for `positionalEvents`
and `focusedEvents`, while still receiving `evBroadcast` (for example,
`TButton` listening for `cmCommandSetChanged` at `tbutton.cpp:258-261`).

### 2.4 Global Command Set (`TCommandSet` / `cm*`)

Commands `0..255` are tracked globally in `TView::curCommandSet`
(`tview.cpp:43-56`, `tcmdset.cpp`).
Active views (like `TWindow::setState` at `twindow.cpp:172-195`) enable
or disable command bits (`cmClose`, `cmZoom`, `cmResize`, `cmNext`,
`cmPrev`) on focus gain/loss, setting `TView::commandSetChanged = True`.
On the next `TProgram::idle()`, `cmCommandSetChanged` is broadcast so
`TMenuView`, `TStatusLine`, and `TButton` automatically sync their
disabled state and redraw.
Commands `> 255` bypass `curCommandSet` checks (`tview.cpp:176`).

---

## 3. Modal Loops and Dialog Lifecycles

### 3.1 Re-Entrant Nested Event Loops (`TGroup::execView`)

Turbo Vision implements modality via **nested, synchronous event loops**
on the C++ call stack rather than state machines:

- `TGroup::execute()` (`tgroup.cpp:173-186`) loops while `endState == 0`,
  calling `getEvent(e)` and `handleEvent(e)`, and re-entering the loop
  if `!valid(endState)`.
- `TGroup::execView(TView *p)` (`tgroup.cpp:188-214`):
  1. Saves `p->options`, `p->owner`, `TheTopView`, `current`, and the
     global `TCommandSet` (`getCommands(saveCommands)`).
  2. Sets `TheTopView = p`, strips `ofSelectable` from `p`, sets
     `sfModal` on `p`, and focuses `p` via `setCurrent(p, enterSelect)`.
  3. Inserts `p` if `saveOwner == 0`.
  4. Calls `p->execute()`—blocking the caller until `endModal(cmd)` sets
     `endState = cmd` and `valid(cmd)` succeeds.
  5. Removes `p` if it inserted it, restores `saveCurrent`, clears
     `sfModal`, restores `p->options`, `TheTopView`, and `saveCommands`.
- Because `execView` saves and restores `TheTopView` and `curCommandSet`
  on the stack, dialogs, alert boxes (`MsgBox`), and submenus
  (`TMenuView::execute` at `tmnuview.cpp:383`) nest arbitrarily deeply.

### 3.2 `TDialog` Lifecycle and `valid()` Protocol

- `TProgram::executeDialog(TDialog *pD, void *data)`
  (`tprogram.cpp:111-126`) encapsulates the Borland dialog pattern:
  1. `validView(pD)` checks `lowMemory()` and `pD->valid(cmValid)`
     (`tprogram.cpp:338-353`); if either fails, it destroys `pD` and
     returns `0`.
  2. `pD->setData(data)` transfers a C struct buffer sequentially into
     child controls (`TGroup::setData`, `tgroup.cpp:495-507`).
  3. `deskTop->execView(pD)` runs the modal loop.
  4. `TDialog::handleEvent` (`tdialog.cpp:52-93`) maps `kbEsc` to
     `evCommand(cmCancel)` and `kbEnter` to `evBroadcast(cmDefault)`
     (caught by the current default `TButton`), and maps `cmOK`,
     `cmCancel`, `cmYes`, `cmNo` to `endModal(cmd)`.
  5. Before `execute()` exits, `TDialog::valid(command)` (`tdialog.cpp:95`)
     short-circuits to `True` for `cmCancel`; otherwise `TGroup::valid`
     (`tgroup.cpp:566-577`) runs `valid(command)` on every child (e.g.,
     `TInputLine` invoking its `TValidator`, `include/tvision/validate.h`).
     If any child returns `False`, the dialog stays open.
  6. On success (`c != cmCancel`), `pD->getData(data)` extracts the
     edited struct and `destroy(pD)` tears down the dialog.

Notice also how `TView::dragView` (`tview.cpp:232-358`), `TFrame` close
tracking (`tframe.cpp:157-158`), `TStatusLine` tracking
(`tstatusl.cpp:164-168`), and `TButton` click tracking
(`tbutton.cpp:199-206`) run mini-modal capture loops (`while
(mouseEvent(event, evMouseMove))` or `keyEvent(event)`) directly on the
call stack.

---

## 4. Palette and Color-Mapping Indirection

### 4.1 Hierarchical `TPalette` Chains (`TView::mapColor`)

Turbo Vision decouples widget drawing from concrete hardware colors via
tree-walk palette indirection (`source/tvision/mapcolor.cpp:20-38`,
`source/tvision/palette.cpp`):

1. Each widget class overrides `getPalette()` returning a `TPalette`
   whose slot `0` stores the palette length (`data[0] = len`), and slots
   `1..len` store **1-based indices into the immediate owner's palette**.
2. `TView::mapColor(uchar index)`:
   - Reads `p = getPalette()`.
     If `p[0] != 0`, validates `1 <= index <= p[0]` (else returns
     `errorAttr = 0xCF`) and maps `color = p[index]`.
     If `p[0] == 0` (no local palette, e.g., `TView` default), passes
     `index` straight through.
   - If `color == 0`, returns `errorAttr`.
   - If `owner != 0`, tail-recurses `owner->mapColor(color)`.
   - Only at the root (`TProgram`, where `owner == 0`) do palette entries
     represent concrete screen attributes (`TColorAttr`).
3. `TView::getColor(ushort color)` (`tview.cpp:484-494`) resolves a
   pair of palette indices packed into high/low bytes (`0xHHLL`) into a
   `TAttrPair` for `TDrawBuffer::moveCStr` (`~` shortcut highlighting).

For example, a `TButton` in a gray `TDialog` maps palette slot `1`
(normal button) through `cpButton[1] = 0x0A` -> `TDialog` slot `10`
(`cpGrayDialog[10] = 0x29`) -> `TProgram` slot `41` (`cpAppColor[41] =
0x20`, black on green) or `cpAppMonochrome[41] = 0x07`.

### 4.2 Color, Black-and-White, and Monochrome Palettes

`TProgram::getPalette()` (`tprogram.cpp:169-181`, `include/tvision/app.h:142-173`)
selects among three 135-entry root palettes based on `TProgram::appPalette`:

- `apColor` (`cpAppColor`): 16-color CGA/EGA/VGA BIOS attributes.
- `apBlackWhite` (`cpAppBlackWhite`): grayscale attributes (`0x07`,
  `0x0F`, `0x70`, `0x78`, `0x7F`, `0x08`) for LCD/composite B&W screens.
- `apMonochrome` (`cpAppMonochrome`): MDA monochrome attributes (`0x07`
  normal, `0x0F` bright, `0x70` reverse video, `0x01` underline).

Crucially, `TProgram::initScreen()` (`tprogram.cpp:244-267`) adapts
chrome affordances for `smMono`: it sets `shadowSize = {0, 0}` and sets
`TView::showMarkers = True`, causing `TButton` (`tbutton.cpp:89-99,
154-158`), `TCluster` (`tcluster.cpp:118-120`), and `TLabel`
(`tlabel.cpp:65-66`) to draw explicit ASCII bracket/arrow markers
(`[ ]`, `< >`, `►`) around focused or default items when color contrast
alone cannot distinguish state.

### 4.3 `magiblot/tvision` Modernization of `TColorAttr`

`magiblot/tvision` keeps `TPalette` and `mapColor` intact for backward
compatibility, while widening `TPalette::data` from `uchar*` to
`TColorAttr*` (`include/tvision/views.h:314`, `palette.cpp:32-37`) and
providing `TColorConversion` (`source/platform/colors.cpp`) to quantize
24-bit RGB or xterm-256 colors down to xterm-16 or 4-bit BIOS attributes
when needed by terminal backends.

---

## 5. Window Management & Chrome

### 5.1 Application Shell (`TProgram`, `TMenuBar`, `TStatusLine`, `TDeskTop`)

`TProgram::TProgram()` (`tprogram.cpp:54-81`) constructs the top-level
shell with `buffer = TScreen::screenBuffer` and inserts three standard
children via `TProgInit` factory hooks:

1. `deskTop` (`TDeskTop`, `app.h:90-126`, `tdesktop.cpp`): spans rows
   `1 .. height - 2` (`gfGrowHiX | gfGrowHiY`), owns a `TBackground`
   checkerboard fill, manages document windows/dialogs, handles `cmNext`
   (`selectNext(False)`) and `cmPrev` (`current->putInFrontOf(background)`),
   and provides `tile(r)` and `cascade(r)`.
2. `statusLine` (`TStatusLine`, `tstatusl.cpp`): 1-row bar anchored at
   bottom (`gfGrowLoY | gfGrowHiX | gfGrowHiY`), displaying active
   `TStatusItem` hotkey chips filtered by the active `TopView()->getHelpCtx()`
   range (`TStatusDef::min..max`), updating on `idle()`.
3. `menuBar` (`TMenuBar`, `tmenubar.cpp`): 1-row bar anchored at top
   (`gfGrowHiX`, `ofPreProcess`), launching nested `TMenuBox` popups
   modally via `owner->execView` (`tmnuview.cpp:382-384, 505-516`).

### 5.2 Window & Frame (`TWindow` and `TFrame`)

`TWindow` (`twindow.cpp:37-57`) is a `TGroup` with `sfShadow`,
`ofSelectable | ofTopSelect`, `gfGrowAll | gfGrowRel`, `flags = wfMove |
wfGrow | wfClose | wfZoom`, and a child `TFrame` (`tframe.cpp`).
`TWindow::standardScrollBar` (`twindow.cpp:197-210`) embeds scrollbars
along the bottom/right frame borders.

`TFrame` (`tframe.cpp:35-207`) renders all window chrome and mediates
pointer interactions:

- **Chrome rendering**: draws double-line active borders vs. single-line
  passive borders, centered `title`, optional window number `1..9`
  (selectable via `Alt+1..9` in `TProgram::handleEvent`,
  `tprogram.cpp:187-202`), close icon `[■]` (`wfClose`), zoom/unzoom
  icon `[↑]`/`[↕]` (`wfZoom`), and bottom-left/bottom-right resize
  corners (`wfGrow`).
- **Mouse/keyboard drag-and-resize**: clicking the top title bar (`wfMove`),
  middle-dragging the interior, clicking the bottom-right/bottom-left
  corners (`dmDragGrow` / `dmDragGrowLeft`), or pressing `Ctrl+F5`
  (`cmResize`) invokes `TView::dragView` (`tview.cpp:232-358`).
  `dragView` sets `sfDragging` (turning the frame green/highlighted),
  tracks mouse moves or arrow/`Ctrl+arrow`/`Shift+arrow`/`Home`/`End`/
  `PgUp`/`PgDn` keys inside `owner->getExtent()`, clamps to
  `sizeLimits(min, max)` (`minWinSize = {16, 6}`), calls `locate(r)`
  live on every step, and restores `saveBounds` on `kbEsc`.
- **Zoom, Tile, and Cascade**:
  - `TWindow::zoom()` (`twindow.cpp:218-230`) toggles between `zoomRect`
    and `maxSize` from `sizeLimits`.
  - `TDeskTop::cascade(r)` (`tdesktop.cpp:79-98`) stacks visible
    `ofTileable` windows diagonally by `(1, 1)` cells after checking
    minimum size limits.
  - `TDeskTop::tile(r)` (`tdesktop.cpp:216-235`) factors `numTileable`
    into balanced grid columns/rows (`mostEqualDivisors`) and distributes
    leftover windows across columns (`calcTileRect`), wrapping the batch
    in `lock()` / `unlock()` so all windows repaint together.

---

## 6. Visual Basic for DOS (VBDOS) Architectural Contrasts

Microsoft Visual Basic 1.0 for MS-DOS (`vbdos/`) brought the Windows VB
RAD paradigm to DOS text mode, yielding a fundamentally different
application architecture from Turbo Vision.

### 6.1 Form/Control Property-Event Model vs. TV Class Subclassing

| Dimension | Turbo Vision (`tvision/`) | Visual Basic for DOS (`vbdos/`) |
| :--- | :--- | :--- |
| **Composition** | C++ inheritance (`TView` / `TGroup` / `TDialog`); custom behavior by overriding `draw()`, `handleEvent()`, `valid()`. | Visual form definitions (`.FRM`) + property tables (`PROP_*` in `CUSTINCL.BI:36-100`); code attaches to named control events (`Sub cmdOK_Click()`). |
| **Event Loop** | Explicit `TProgram::run()` -> `TGroup::execute()` and nested `execView()` loops. | Implicit runtime `DOEVENTS` loop managed by VBDOS (`README.TXT:916`, `COMPAT.TXT:109`), entered after startup form/module yields; explicit `DOEVENTS` pumps queued UI events during long tasks. |
| **Dispatch** | Centralized `handleEvent(TEvent&)` chain + `evCommand` (`cm*`) / `evBroadcast` bus. | Per-control direct event-procedure callbacks (`EVENT_Click`, `EVENT_Change`, `EVENT_GotFocus`, `EVENT_LostFocus`, `EVENT_KeyDown`, `EVENT_KeyPress`, `EVENT_KeyUp`, `EVENT_Mouse*`, `EVENT_Paint`, `EVENT_Resize`, `EVENT_Timer` in `CUSTINCL.BI:139-160`). |
| **Dialog Data** | Bulk `setData(void*)` / `getData(void*)` struct transfer + `TValidator` on `valid()`. | Direct property read/write (`txtSearchFind.Text`, `chkSearchCase.Value` in `CMNDLG.BAS:361-363`) and `Tag` / `Cancel` flags. |
| **Modal Flow** | `deskTop->execView(dlg)` returns `cm*` command code. | `frm.SHOW 1` (`MODAL = 1`, `CONSTANT.BI:161`, `CMNDLG.BAS:214`) blocks caller until form calls `HIDE` or `UNLOAD` (`CMNDLG.BAS:218-223`); note hiding a modal form clears modality (`README.TXT:278-282`). |
| **Custom Widgets** | Subclass `TView` / `TGroup` directly in the same language. | Compiled C/ASM/BASIC Quick Libraries calling VBDOS runtime hooks (`InvokeEvent`, `InvokeMethod`, `GetProperty`, `SetProperty`, `SetAttribute`, `GetContainer` in `CUSTEVNT.BAS:68-81`, `CUSTEVNT.C:60-73`). |
| **Theming** | Hierarchical `TPalette` index mapping (`mapColor`). | Global `SCREEN.ControlPanel(0..17)` array (`CONSTANT.BI:244-262`: `THREE_D`, `DESKTOP_PATTERN`, `ACTIVE_WINDOW_SHADOW`, `ACCESSKEY_FORECOLOR`, etc.) plus per-control `ForeColor`/`BackColor` properties (`CMNDLG.BAS:326-350`). |

### 6.2 Focus, `TabIndex` / `TabStop`, Access Keys, and Control Attributes

Whereas Turbo Vision navigates focus strictly by the circular `TGroup`
child insertion order (`TGroup::findNext` at `tgroup.cpp:224-245`,
testing `ofSelectable` and `sfVisible`/`sfDisabled`) and wires label
mnemonics via an explicit pointer `TLabel::link` (`tlabel.cpp:32, 76-81`),
VBDOS decouples visual Z-order/container order from keyboard traversal:

1. **Explicit `TabIndex` and `TabStop`** (`CUSTINCL.BI:54, 70`):
   every control on a form carries an integer `TabIndex` (`0..N-1`)
   defining `Tab`/`Shift+Tab` sequence independently of paint order, and
   a boolean `TabStop` allowing controls to be skipped during `Tab`
   traversal while still accepting focus programmatically (`SetFocus`)
   or via access keys.
2. **Implicit Label-to-Control Access Keys**:
   VBDOS captions mark access keys with `&` (for example `"Find and
   &Verify"`, `CMNDLG.BAS:314`), rather than TV's `~X~` tilde pairs.
   Because `Label` controls cannot hold focus (`ATTR_AcceptFocus =
   FALSE`), pressing a label's `Alt+key` causes VBDOS to advance focus
   to the next focusable control in `TabIndex` order (`Label.TabIndex +
   1`) without needing an explicit pointer link.
3. **Custom Control Behavioral Attributes (`SetAttribute`)**:
   VBDOS's custom-control API (`README.TXT:748-815`, `CUSTINCL.BI:23-32`)
   cleanly separates four low-level compositor/focus contracts via
   `SetAttribute(CID, AID, Value)`:
   - `ATTR_AccessKey` (ASCII shortcut character)
   - `ATTR_AcceptFocus` (whether control can receive focus)
   - `ATTR_TrapArrowKeys` (whether arrow keys go to control `KeyDown`
     instead of acting like `Tab`, as command buttons do)
   - `ATTR_TextCursor` (`TC_NoCursor`, `TC_Underscore`, `TC_Block` at
     `CurrentX`, `CurrentY`)
4. **Form-Level `Default` and `Cancel` Buttons**:
   Instead of TV's `TDialog::handleEvent` translating `kbEnter` ->
   `cmDefault` broadcast and `kbEsc` -> `cmCancel`, VBDOS marks button
   controls directly via `.Default = TRUE` and `.Cancel = TRUE`
   properties (`CMNDLG.BAS:206-207, 308-309`).
5. **Deferred Teardown and Quirk Lessons**:
   VBDOS's `README.TXT` and `COMPAT.TXT` document two classic runtime
   pitfalls to avoid: (a) referencing an unloaded form's property
   implicitly re-loads it hidden, preventing process exit (`README.TXT:264-275`),
   and (b) unloading a control or form inside an active call stack
   defers structure deallocation until control returns to the top-most
   `DOEVENTS` loop (`COMPAT.TXT:106-111`), plus hard limits (`254`
   controls per form, `16` active timers, `README.TXT:360-369`).

---

## 7. Synthesis: Orchidée Architectural Boundary

Orchidée splits responsibilities between a **C Compositor (Surface Tree
+ C API)** and a **Python Toolkit (native `asyncio`, signal/slot,
widgets, window manager)**.
Mapping the classic TV and VBDOS patterns across this boundary gives a
clean division of labor:

### 7.1 Preserve in the C Compositor (Surface Tree + C API)

| Classic Pattern | Why Preserve Here | Concrete Modernization for Orchidée |
| :--- | :--- | :--- |
| **Surface / Group tree + Z-order** (`TGroup` / `TView` / `TDrawSurface`) | Spatial tree, Z-ordering, and damage tracking belong in native C for low-latency rendering and zero Python per-cell loops. | Replace intrusive singly-linked lists (`next`/`last`) with explicit parent-child surface nodes and handle IDs across the C ABI; keep `TScreenCell` (UTF-8 clusters + wide-char trail + `TColorAttr`) and `TDrawSurface` (`surface.h`) as the core buffer primitive. |
| **Overdraw-free scanline clipping** (`TVWrite`) + **buffered damage** (`DisplayBuffer::rowDamage`) | Eliminates terminal flicker and redundant ANSI escape emission when windows overlap. | Maintain front-to-back occlusion clipping in C during surface composition, driven by dirty rects and `lock()`/`unlock()` transaction batching rather than synchronous per-widget `writeView` callbacks into Python. |
| **Attribute-only drop shadows** (`sfShadow` + `applyShadow` / `slWindowShadow`) | Translucent shadows over arbitrary background text are one of TV's signature visual strengths. | Keep the non-destructive shadow pass in the C compositor using a dedicated style/shadow flag (`slWindowShadow` analog) or alpha/dimmed RGB blending on `TColorRGB` cells, never overwriting glyphs. |
| **Compositor cursor & hit-test primitives** (`containsMouse`, `ATTR_TextCursor`) | Native hit-testing (topmost visible surface at `(x, y)`) and hardware caret placement belong next to the surface tree. | Expose hit-test queries and surface cursor state (`x, y`, shape: none/underscore/block) through the C API so Python doesn't duplicate geometry math. |
| **Terminal color degradation** (`TColorAttr` + `TColorConversion`) | Terminal capabilities vary (truecolor, 256-color, 16-color, mono). | Keep `TColor` (`Default`/`BIOS`/`RGB`/`XTerm`) and automatic quantization in the C backend; expose `showMarkers` / mono capability flags to the toolkit. |

### 7.2 Modernize in the Python Toolkit (Async, Signal/Slot, Widgets, WM)

| Classic Pattern | Why Modernize (What to Replace) | Recommended Orchidée Python Design |
| :--- | :--- | :--- |
| **Synchronous nested `execView` modal loops & `DOEVENTS`** | Nested C/C++ stack loops (`TGroup::execView`, `TMenuView::execute`, `dragView` mouse loops) block callers, complicate teardown, and fight Python `asyncio` coroutines. | Replace stack-blocking `execView` with **`await dialog.exec()`** (`asyncio.Future` / modal stack in the Python event dispatcher) and **stateful pointer capture** (for drag/resize/menus) driven by the single top-level async event loop—eliminating `DOEVENTS` re-entrancy hazards. |
| **Monolithic `handleEvent` overrides & global `TCommandSet`** | TV's `handleEvent` switch-statements and 256-bit global `curCommandSet` mix low-level input, command routing, and widget logic, requiring subclassing for every button action. | Adopt VBDOS's **signal/slot callbacks** (`clicked`, `changed`, `got_focus`, `lost_focus`) paired with TV's **three-phase routing** (capture/preprocess -> focused target -> bubble/postprocess) and scoped **Actions/Commands** (replacing the 256-command global bitset with scoped command handlers and enabled state bindings). |
| **Single-slot `pending` (`putEvent`) & `idle()` polling** | A 1-event `pending` buffer loses events if two re-injections occur; polling at `20 ms` wastes CPU and couples timers to idle ticks. | Use an **async FIFO event/intent queue** in Python fed by the C input reader, with native `asyncio` timers (`call_later` / tasks) instead of `TProgram::idle()` polling. |
| **Insertion-order focus & `TLabel::link` pointers** | Coupling tab order to Z-order/paint order breaks when windows restack or layouts change. | Adopt VBDOS's explicit **`tab_index` / `tab_stop`** (plus optional explicit label `buddy` or `tab_index + 1` fallback), `&`/`~` mnemonic registration, and `accept_focus` / `trap_arrow_keys` traits (`ATTR_*`). |
| **1-based byte-array `TPalette` chains** | TV's raw numeric index strings (`"\x0A\x0B..."`) are opaque, brittle across deep nesting, and limited to 1-byte indices. | Replace positional byte strings with **semantic theme tokens / style sheets** (e.g., `button.normal`, `window.frame.active`) resolved in Python (or cached into integer style IDs in C), preserving TV's `Color` / `BlackWhite` / `Monochrome` (`show_markers`) fallback profiles. |
| **Bulk `setData(void*)`/`getData(void*)` & `TValidator`** | Unsafe C struct pointer arithmetic is unpythonic and fragile. | Replace with typed widget properties/data binding, Pydantic/callable **validators**, and async/awaitable `valid()` hooks before modal resolution. |
| **Window Manager (`TDeskTop`, `TWindow`, `TFrame`)** | TV's `TFrame` drag/resize/zoom/tile/cascade UX is proven and crisp, but `TFrame` hard-casts `owner` to `TWindow*`. | Preserve TV's desktop WM behaviors (`wfMove`, `wfGrow`, `wfClose`, `wfZoom`, `tile`, `cascade`, `Alt+1..9`, `Ctrl+F5` keyboard move/resize) in a clean Python Window Manager coordinating C compositor surfaces via explicit interfaces. |
