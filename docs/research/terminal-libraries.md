# Survey: Terminal Libraries and Backend Primitives for the Compositor

Wayfinder research ticket #2 evaluates building the Compositor's
terminal I/O, escape-sequence parsing/emission, and screen-diffing
layer from scratch (paired with small permissive libraries) versus
basing on or borrowing from `termbox2`, `libtickit`, `ncurses`,
`notcurses`, and `magiblot/tvision`'s internal platform driver
(`/home/lawrence/项目/orchidee/tvision`).

## Executive Summary and Recommendation

**Recommendation:** Build the Compositor's terminal backend **from
scratch in C++ (exposing a clean C API)**, paired with small
permissive Unicode libraries (`libgrapheme` [ISC] or `utf8proc` [MIT]),
and **selectively borrow MIT-licensed primitives and patterns** from
`magiblot/tvision`'s platform layer (`ansiwrit.cpp`, `colors.cpp`,
`dispbuff.cpp`, `termio.cpp`, and `win32con.cpp`).

None of the four standalone terminal libraries (`termbox2`,
`libtickit`, `ncurses`, `notcurses`) satisfies all five requirements:

- **`termbox2`** (MIT) lacks upstream Windows ConPTY support,
  automatic color downgrade, synchronized output (`DECSET 2026`),
  bracketed paste (`2004`), focus events (`1004`), Kitty keyboard /
  `modifyOtherKeys`, and multi-instance isolation.
- **`libtickit`** (MIT) has no native Windows/ConPTY backend and
  depends on `unibilium`, which is **LGPLv3+**, creating static-linking
  friction for Windows, macOS, and standalone Python wheels.
- **`ncurses`** (MIT-X11) lacks native support for synchronized output,
  Kitty keyboard, bracketed paste, and focus events, ships as outdated
  5.7 (no truecolor) on macOS, rejects MSVC upstream, and fights
  non-exclusive event loops and explicit surface compositors.
- **`notcurses`** (Apache-2.0) has strong protocol coverage and
  `ncplane` alpha blending, **but** fails the packaging and licensing
  requirements: it mandates GNU `libunistring` (**LGPLv3+ / GPLv2+**),
  depends on `ncurses`/`tinfo`, rejects MSVC (requiring MSYS2 UCRT64),
  and its child `ncplane`s do **not** clip to parent bounds.
- **`magiblot/tvision`** (MIT) cannot be linked directly because its
  `Platform` is a process-global singleton that installs signal
  handlers (`SIGINT`, `SIGTSTP`, `SIGSEGV`, etc.) and requires
  `ncursesw` on Unix, **but** its decoupled ANSI writer, HCL color
  quantizer, row-damage screen differ, and VT/ConPTY input parsers are
  MIT-licensed and directly adaptable.

## Comparison Matrix

| Criterion | From Scratch + Small Libs (Borrow `tvision`) | `magiblot/tvision` Driver (As-Is) | `notcurses` | `libtickit` | `ncurses` | `termbox2` |
| --- | --- | --- | --- | --- | --- | --- |
| **POSIX (Linux, macOS, BSD)** | Full (`termios`, `TIOCGWINSZ`) | Full (via `ncursesw` + `tinfo`) | Full | Full | Full (macOS ships 5.7) | Full |
| **Windows ConPTY / VT** | Full (MSVC + MinGW; VT + `ReadConsoleInputW`) | Full (MSVC + MinGW; VT + `ReadConsoleInputW`) | MSYS2 UCRT64 MinGW only; no MSVC | None (WSL only) | MinGW experimental (`#win32con`, 6.3+); no MSVC | None upstream (PR #123 `windows.sh` only) |
| **License (MPL-2.0 + static wheels)** | Clean (MIT / ISC / MPL-2.0) | MIT (optional GPL `libgpm` off) | Apache-2.0, **but mandatory `libunistring` (LGPLv3+ / GPLv2+)** | MIT, **but `unibilium` is LGPLv3+** | MIT-X11 | MIT |
| **Linux Distro vs. Static Fallback** | Zero system deps; trivial static wheels | Requires `ncursesw` on Unix as-is | Distro-packaged; static wheels/MSVC blocked | Debian/Homebrew; static blocked by `unibilium` | Distro-packaged; macOS 5.7 & terminfo path issues | Header-only (AUR only); no Windows |
| **24-bit RGB + 256/16/B&W Downgrade** | Yes (HCL perceptual quantizer) | Yes (`ansiwrit.cpp` + `colors.cpp`) | Yes (via terminfo) | Yes (via `unibilium`) | 6.1+ (`RGB` cap); broken on macOS 5.7 | Truecolor opt-in; no auto RGB downgrade |
| **SGR Mouse (`?1006h`)** | Yes | Yes (`TermIO::parseSGRMouse`) | Yes (`NCMICE_*`) | Yes (`TICKIT_TERMCTL_MOUSE`) | Yes (terminfo/v6 quirks) | Yes |
| **Kitty Keyboard / `modifyOtherKeys`** | Yes | Yes (`>5u` + `>4;1m`) | Yes | Partial (`fixterms` / `modifyOtherKeys`) | No (breaks on Kitty disambiguation) | No |
| **Sync Output (`DECSET 2026`)** | Yes (`?2026$p` + `?2026h/l`) | Not yet (easy to add) | Yes | No | No | No |
| **Bracketed Paste (`2004`)** | Yes | Yes (`state.bracketedPaste`) | Yes (`NCKEY_PASTE`) | No dedicated `TERMCTL` | No native event | No |
| **Focus Events (`1004`)** | Yes (`CSI I` / `CSI O`) | Not yet (easy to add) | Raw stream only (no `NCKEY_FOCUS`) | No dedicated `TERMCTL` | No native event | No |
| **Surface Tree + Shadows** | Native (compositor owns tree) | Singleton `Platform` + `TView` | `ncplane` alpha, **no parent clipping** | `TickitWindow` clips, no alpha shadows | `panel` flat z-order, no clipping/alpha | Flat single buffer |
| **Non-Exclusive Event Loop** | Native (FD/handle or push-bytes) | Owns `EventWaiter` + `SignalHandler` | `notcurses_inputready_fd()` | `tickit_term_input_readable()` | Owns `wgetch` + `ESCDELAY` | `tb_get_fds()` + global state |

---

## Detailed Evaluation by Option

### 1. `termbox2`

- **Primary sources:**
  [github.com/termbox/termbox2](https://github.com/termbox/termbox2),
  [termbox2.h](https://raw.githubusercontent.com/termbox/termbox2/master/termbox2.h),
  [PR #123 (`windows.sh`)](https://github.com/termbox/termbox2/pull/123)
- **Platform & Windows ConPTY:** Built directly on POSIX `termios.h`,
  `ioctl`, and `ttyfd`/`resizefd` polling.
  Upstream `termbox2.h` has **no** native Windows ConPTY or Win32
  console support; Windows has only been explored via an unmerged/external
  `windows.sh` source-surgery script (PR #123) or POSIX layers
  (MSYS2/WSL).
- **Licensing:** MIT License (`termbox2.h`), fully compatible with
  MPL-2.0 and static linking.
- **Packaging & static fallback:** Distributed as a single-header C
  library (`#define TB_IMPL`) with zero external dependencies.
  Not packaged in Debian, Ubuntu, or Fedora official repos (available in
  Arch AUR).
  Vendoring is trivial on POSIX, but fails to cover native Windows.
- **Protocol coverage:**
  - *Color:* Opt-in 24-bit RGB (`TB_OUTPUT_TRUECOLOR` when
    `TB_OPT_ATTR_W >= 32`), plus manual `TB_OUTPUT_256`, `216`,
    `GRAYSCALE`, and `NORMAL` modes.
    It does **not** automatically quantize RGB cell values down to
    256/16/B&W when running on limited terminals.
  - *Input & modern extensions:* Supports SGR mouse (`?1006h` ->
    `TB_EVENT_MOUSE`) and optional Extended Grapheme Clusters
    (`TB_OPT_EGC`).
    Events are strictly `TB_EVENT_KEY`, `TB_EVENT_RESIZE`, and
    `TB_EVENT_MOUSE`; there is **no** support for Kitty keyboard,
    `modifyOtherKeys`, synchronized output (`DECSET 2026`), bracketed
    paste (`2004`), or focus events (`1004`).
- **Compositor suitability:** Poor.
  `termbox2` exposes a single flat global cell array (`tb_cell_buffer()`),
  lacks surface trees, clipping, or alpha/shadow primitives, and keeps
  internal state in process-global structs.
  While `tb_get_fds(&ttyfd, &resizefd)` allows polling in an external
  loop, global state and missing modern protocols make it inadequate as
  a compositor backend.

### 2. `libtickit`

- **Primary sources:**
  [github.com/leonerd/libtickit](https://github.com/leonerd/libtickit),
  `tickit.h`, `tickit_term_build(3)`, `tickit_term_input_readable(3)`,
  `tickit_window_new(3)`
- **Platform & Windows ConPTY:** Targets POSIX exclusively (file
  descriptors, `termios`, `SIGWINCH`).
  No native Windows or ConPTY backend exists; Windows use requires WSL.
- **Licensing:** `libtickit` itself is MIT-licensed, and its input
  engine (`libtermkey` heritage) is MIT-licensed.
  **Critical blocker:** `libtickit` depends on **`unibilium`** as its
  terminfo backend, and `unibilium` is licensed under **LGPLv3+**
  (`LGPL-3.0-or-later`).
  Static linking for standalone Windows/macOS binaries or Python wheels
  would pull in LGPLv3+ obligations.
- **Packaging & static fallback:** Available via Debian/Ubuntu
  (`libtickit-dev`), Homebrew (`libtickit`), and Arch AUR (`libtickit`),
  pulling in `unibilium` and `libtermkey`.
  No Windows support exists for static fallback.
- **Protocol coverage:**
  - *Color:* Supports 256-color and 24-bit RGB attributes via `TickitPen`
    and `TICKIT_TERMCTL_COLORS`, using `unibilium` for terminfo output.
  - *Input & modern extensions:* Supports SGR mouse
    (`TICKIT_TERMCTL_MOUSE`), altscreen (`TICKIT_TERMCTL_ALTSCREEN`),
    cursor visibility (`TICKIT_TERMCTL_CURSORVIS`), and `fixterms` /
    `modifyOtherKeys` key parsing.
    However, `TickitTermCtl` lacks synchronized output (`DECSET 2026`),
    bracketed paste (`2004`), focus events (`1004`), and full Kitty
    keyboard progressive enhancement (event types, base-layout keys).
- **Compositor suitability:** Mixed-to-poor.
  `TickitTerm` offers clean non-exclusive event-loop integration via
  `tickit_term_input_readable()` and `tickit_term_build()`, and
  `TickitWindow` models parent/child clipping and z-order.
  However, `TickitWindow` is a callback-driven (`TICKIT_EV_EXPOSE`)
  widget window system without cell-level alpha/shadow blending, and the
  lack of Windows ConPTY plus the LGPLv3+ `unibilium` dependency rule
  it out.

### 3. `ncurses`

- **Primary sources:**
  [invisible-island.net/ncurses/](https://invisible-island.net/ncurses/),
  [ncurses(3x)](https://invisible-island.net/ncurses/man/ncurses.3x.html),
  [curs_mouse(3x)](https://invisible-island.net/ncurses/man/curs_mouse.3x.html)
- **Platform & Windows ConPTY:** Ubiquitous on Linux, macOS, and BSD.
  Since v6.3 (Nov 2021), ncurses added an experimental Windows terminal
  driver (`#win32con` / `ms-terminal`, refined in 6.4/6.5) usable under
  MinGW/MSYS2, **but** upstream autoconf/Makefiles do not support MSVC
  and require `-DNCURSES_STATIC` plus `TERMINFO` path configuration when
  statically linked.
- **Licensing:** MIT-X11-style permissive license (`COPYING`, since
  ncurses 4.2), compatible with MPL-2.0 and static linking.
- **Packaging & static fallback:** Universally packaged on Linux
  (`libncursesw`, `libtinfo`), **but** macOS ships system `ncurses` 5.7
  without 24-bit `RGB` terminfo capabilities (requiring Homebrew `ncurses`
  6.x keg-only paths).
  Standalone Python wheels statically linking `ncurses` still face
  `terminfo` database lookup failures in minimal containers or on
  Windows unless an external `terminfo` tree is bundled.
- **Protocol coverage:**
  - *Color:* 24-bit direct color added in ncurses 6.1 (`RGB` terminfo
    extension), unavailable on stock macOS 5.7.
  - *Input & modern extensions:* SGR mouse is supported via terminfo
    (`NCURSES_MOUSE_VERSION > 1`), though constrained by curses mouse
    masks.
    Ncurses has **no** native support for synchronized output
    (`DECSET 2026`), Kitty keyboard (`CSI > u`—enabling Kitty
    disambiguation breaks standard curses key maps), bracketed paste
    (`2004`), or focus events (`1004`).
- **Compositor suitability:** Poor.
  `WINDOW` / `libpanel` offer only flat z-order with no parent-child
  clipping and no translucent/dimmed shadow compositing.
  Its `wgetch` / `ESCDELAY` input state machine and global `stdscr` /
  `SP` state fight external event loops and multi-instance C library
  APIs.

### 4. `notcurses`

- **Primary sources:**
  [github.com/dankamongmen/notcurses](https://github.com/dankamongmen/notcurses),
  [src/lib/in.c](https://github.com/dankamongmen/notcurses/blob/master/src/lib/in.c),
  [include/notcurses/nckeys.h](https://github.com/dankamongmen/notcurses/blob/master/include/notcurses/nckeys.h),
  `src/lib/termdesc.c`, `src/lib/windows.c`, `INSTALL.md`
- **Platform & Windows ConPTY:** Full support on Linux, FreeBSD,
  DragonFly BSD, and macOS.
  On Windows, `src/lib/windows.c` uses `SetConsoleMode` with
  `ENABLE_VIRTUAL_TERMINAL_INPUT` and `ENABLE_VIRTUAL_TERMINAL_PROCESSING`
  for Windows 10 (1903+) ConPTY / Windows Terminal.
  **Critical build blocker:** `INSTALL.md` explicitly requires MSYS2
  64-bit UCRT64 (`mingw-w64-ucrt-x86_64-*`); upstream **does not
  support MSVC**.
  Additionally, ConPTY intercepts terminal queries, limiting remote/end
  terminal capability probing.
- **Licensing:** Notcurses itself is Apache-2.0.
  **Critical licensing blocker:** Notcurses has a **mandatory** build
  and runtime dependency on **GNU `libunistring`** (`unigbrk.h` for
  Extended Grapheme Clusters), which is dual-licensed **LGPLv3+ or
  GPLv2+**.
  Even with `-DUSE_MULTIMEDIA=none`, static fallback on Windows, macOS,
  or standalone Python wheels would statically embed LGPLv3+ code.
  It also requires `ncurses`/`tinfo` (6.1+) and optionally GPLv2+ `libgpm`.
- **Packaging & static fallback:** Packaged in Debian/Ubuntu
  (`libnotcurses-dev`), Fedora (`notcurses-devel`), Arch, FreeBSD, and
  Homebrew.
  However, PyPI only distributes `sdist` (no pre-built Windows wheels),
  and static wheels would have to bundle `libunistring` (LGPLv3+) and
  `ncurses` + `terminfo` without MSVC.
- **Protocol coverage:** Strongest among existing C libraries: native
  24-bit RGB with terminfo downgrade, SGR mouse (`NCMICE_*`), Kitty
  keyboard (`CSI > ... u` with press/repeat/release) and `modifyOtherKeys`,
  synchronized output (`DECSET 2026` via `SUMQUERY` + `CSI ? 2026 h/l`),
  and bracketed paste (`NCKEY_PASTE`).
  Note that `nckeys.h` defines `NCKEY_RESIZE`, `NCKEY_SIGNAL`,
  `NCKEY_EOF`, and `NCKEY_PASTE`, without a dedicated `NCKEY_FOCUS`
  synthesized constant for `?1004h`.
- **Compositor suitability:** Partially aligned, structurally redundant.
  `ncpile` + `ncplane` provide z-order (`ncplane_move_above`/`below`),
  alpha blending (`NCALPHA_BLEND` for dimmed shadows), and non-exclusive
  input polling via `notcurses_inputready_fd()`.
  **Crucial gap:** In Notcurses, parent-child binding (`ncplane_create`)
  only provides relative coordinates and lifetime—**child `ncplane`s do
  not clip to their parent's bounds**.
  Adopting Notcurses would still require building our own clipping tree
  while surrendering control over cell layout, signals, and packaging to
  a heavy C runtime.

### 5. `magiblot/tvision`'s Internal Platform/Terminal Driver

- **Primary sources (in `/home/lawrence/项目/orchidee/tvision`):**
  `COPYRIGHT`, `CMakeLists.txt`, `source/CMakeLists.txt`,
  `include/tvision/internal/platform.h`,
  `source/platform/platform.cpp`, `source/platform/termio.cpp`,
  `source/platform/ansiwrit.cpp`, `source/platform/colors.cpp`,
  `source/platform/dispbuff.cpp`, `include/tvision/internal/dispbuff.h`,
  `source/platform/win32con.cpp`, `source/platform/unixcon.cpp`,
  `source/platform/ncurdisp.cpp`, `source/platform/ncursinp.cpp`,
  `source/platform/events.cpp`, `source/platform/conctl.cpp`,
  `source/platform/sighandl.cpp`, `include/tvision/scrncell.h`,
  `include/tvision/colors.h`, `source/tvision/tvwrite.cpp`
- **Platform & Windows ConPTY:**
  - *Windows:* First-class MSVC and MinGW support (`win32con.cpp`,
    `conctl.cpp`), testing `ENABLE_VIRTUAL_TERMINAL_PROCESSING` and
    `DISABLE_NEWLINE_AUTO_RETURN`.
    On ConPTY / Windows Terminal, `Win32Display` routes output through the
    exact same `AnsiScreenWriter` as Unix, while `Win32Input` reads
    unambiguous `INPUT_RECORD`s via `ReadConsoleInputW` (with
    surrogate-pair assembly and AltGr handling).
    It also includes legacy Win32 console fallbacks (`WriteConsoleOutputW`)
    which are out of scope for Orchidee and can be omitted.
  - *Unix:* `source/CMakeLists.txt` **hard-requires `ncursesw`** (or
    `ncurses` on Apple) plus `tinfow`/`tinfo`.
    However, `NcursesDisplay` (`ncurdisp.cpp`) only uses ncurses for
    `newterm`, `endwin`, `COLORS`, `curs_set`, and `resize_term`—all cell
    drawing bypasses ncurses completely through `AnsiScreenWriter`!
    Eliminating `ncursesw` in favor of direct `termios` + `TIOCGWINSZ` +
    `COLORTERM`/`TERM` probing is straightforward.
- **Licensing:** MIT License (`COPYRIGHT`) for all of magiblot's platform
  code and bundled helpers (Milo Yip's `fast_utoa` [MIT], Bjoern
  Hoehrmann's UTF-8 DFA [MIT], Markus Kuhn's `wcwidth` [permissive]).
  (Borland's public-domain/disclaimer notice applies only to legacy
  Turbo Vision views; optional `libgpm` is controlled by
  `TV_BUILD_USING_GPM=OFF`.)
- **Packaging & static fallback:** Not packaged as a standalone terminal
  library.
  Using it as-is on Unix inherits `ncursesw` linkage (and macOS ncurses
  5.7 `COLORS` limits unless `COLORTERM=truecolor` overrides it, which
  `TermCap::getDisplayCapabilities` in `ansiwrit.cpp` already does).
  Extracting the platform primitives without `ncursesw` removes all
  system library dependencies.
- **Protocol coverage:**
  - *Color:* `TColor` / `TColorAttr` (`colors.h`) packs 24-bit RGB,
    XTerm256, BIOS, or Default into 64 bits; `ansiwrit.cpp` and
    `colors.cpp` implement fast integer HCL perceptual quantization down
    to XTerm256, XTerm16, 8-color (with `boldIsBright` / `blinkIsBright`
    quirks), and monochrome (`slBold`, `slUnderline`, `slReverse`).
  - *Input & modern extensions:* `termio.cpp` already implements SGR
    mouse (`?1006h`), `modifyOtherKeys` (`\x1B[>4;1m`), Kitty keyboard
    (`CSI > 5 u` + full `parseKittyKey` including `base-layout-key`
    shortcut mapping for non-Latin layouts), bracketed paste
    (`?2004h`), `win32-input-mode` (`?9001h` + `Win32InputModeUnwrapper`
    for ConPTY issue #15083), and DSR exit draining.
  - *Gaps (confirmed by repo search):* Neither synchronized output
    (`DECSET 2026`) nor focus events (`?1004h`) are implemented, though
    both fit cleanly into `DisplayBuffer::flushScreen` and `TermIO`.
- **Compositor suitability:** Cannot use `Platform` directly, **ideal to
  borrow from**.
  As-is, `Platform` (`platform.h`, `platform.cpp`) is a process-global
  singleton coupled to `TEvent`/`TView`, `ConsoleCtl` (`/dev/tty` or
  `AllocConsole`), `EventWaiter` (`select()`), and `SignalHandler`
  (`sighandl.cpp` hooks `SIGINT`, `SIGQUIT`, `SIGABRT`, `SIGSEGV`,
  `SIGTSTP`, etc.—unacceptable inside a reusable C/Python library).
  By contrast, its underlying components—`DisplayBuffer` (row-damage
  `Range` diffing + wide-character spill prevention), `AnsiScreenWriter`
  (buffered SGR delta emitter), `colors.cpp` (HCL quantization),
  `TermIO`, and `Win32Input`—are clean, modular, and easy to adapt into
  an instance-scoped C++ backend.

### 6. Building from Scratch Paired with Small Permissive Libraries

Building the Compositor's backend in C++ (C++17/20, exposing an
`extern "C"` API) while borrowing `tvision`'s MIT primitives and pairing
with small permissive libraries solves every constraint cleanly:

- **Platform & Windows ConPTY:**
  - *POSIX (Linux, macOS, BSD):* Raw `termios`, `TIOCGWINSZ` /
    `SIGWINCH` self-pipe (opt-in or host-driven), and direct VT/ANSI I/O
    on caller-supplied or opened TTY FDs—zero `ncurses`/`tinfo`
    dependency.
  - *Windows 10+ (ConPTY / Windows Terminal):* Native Win32 API via MSVC
    and MinGW (`SetConsoleMode` with `ENABLE_VIRTUAL_TERMINAL_PROCESSING`
    + `DISABLE_NEWLINE_AUTO_RETURN` on output; `ReadConsoleInputW` or
    `ENABLE_VIRTUAL_TERMINAL_INPUT` on input, following `tvision`'s
    `win32con.cpp`).
    No MSYS2 requirement, no `terminfo` files, no legacy pre-ConPTY
    console workarounds.
- **Small permissive libraries (zero GPL/LGPL):**
  - *Unicode grapheme clusters & display width:* **`libgrapheme`** (ISC
    license, tiny static C library implementing UAX #29 grapheme cluster
    boundaries) or **`utf8proc`** (MIT + Unicode data terms), replacing
    `tvision`'s outdated Unicode 5.0 `wcwidth.c` and avoiding
    `notcurses`'s LGPLv3+ `libunistring`.
  - *UTF-8 decoding & fast integer formatting:* Bjoern Hoehrmann's UTF-8
    DFA (MIT) and Milo Yip's `fast_utoa` (MIT), both already proven in
    `tvision`.
  - *Optional reference/parsers:* `libtermkey` (MIT) is lightweight if
    preferred, though `tvision`'s `TermIO` already covers Kitty keyboard,
    `modifyOtherKeys`, SGR mouse, bracketed paste, and `win32-input-mode`
    in ~1,000 lines of dependency-free C++.
    (`libvterm`, also MIT, implements terminal *emulation*—VT stream to
    grid—which is useful if the Compositor ever embeds child terminal
    panes, rather than driving the host terminal.)
- **Protocol coverage (100%):**
  1. 24-bit RGB + automatic HCL downgrade to 256 / 16 / 8 / monochrome
     (adapted from `tvision`'s `ansiwrit.cpp` and `colors.cpp`, plus
     optional `OSC 10`/`11` or `COLORTERM` probing).
  2. SGR mouse (`?1006h` with press/drag/motion `?1003h` option and
     wheel).
  3. Kitty keyboard (`CSI > ... u` progressive enhancement + base-layout
     key mapping) and `modifyOtherKeys` (`CSI > 4;1 m`).
  4. Synchronized output (`DECSET 2026`: probe via `DECRPM` `\x1B[?2026$p`
     or opt-in, wrapping each flushed frame in `\x1B[?2026h` ...
     `\x1B[?2026l`).
  5. Bracketed paste (`?2004h` / `200~` ... `201~`).
  6. Focus events (`?1004h` / `CSI I` & `CSI O`).
- **Compositor & C API architecture:**
  - The Compositor owns the **Surface Tree** (explicit parent/child
    surfaces, z-order, hierarchical scissor clipping, and cell-level
    alpha/luminance dimming for translucent shadows—resolved before
    downsampling to 256/16 colors).
  - The terminal backend owns only:
    1. A double-buffered target grid with row-dirty spans and wide-char
       spill/trail handling (modeled on `tvision`'s `DisplayBuffer`),
       emitting minimal SGR/cursor deltas into a contiguous byte buffer
       bracketed by `DECSET 2026`.
    2. A re-entrant VT/Win32 input parser (`InputState` per backend
       instance, zero globals).
  - **Non-exclusive event-loop integration:** Expose both an optional
    self-contained polling helper and zero-ownership I/O hooks:
    - `orch_term_poll_handle()` (returns the TTY FD / Win32 `HANDLE` so
      `epoll`, `kqueue`, `IOCP`, `libuv`, or Python `asyncio` can watch
      it).
    - `orch_term_feed_input(bytes, len)` + `orch_term_drain_output()` so
      even custom streams (SSH, tests, PTY harnesses) work without owning
      stdin/stdout or installing global signal handlers.
