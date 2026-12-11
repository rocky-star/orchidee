# Wayfinder Research #3: Unicode Grapheme, Cell-Width, and Terminal Capability Databases

## Scope and Evaluation Criteria

This note surveys primary-source options for two foundational terminal
subsystems in `orchidee` (Wayfinder):

1. UTF-8 grapheme cluster segmentation (UAX #29) and terminal
   cell-width calculation (UAX #11 East Asian Width, UTS #51 emoji
   presentation, variation selectors VS15/VS16, and ZWJ sequences).
2. Terminal capability detection across POSIX (`Linux`, `macOS`, `BSD`)
   and Windows (`ConPTY` / Virtual Terminal).

Each candidate is evaluated under three constraints:

- **Cross-platform support**: POSIX (`Linux`, `macOS`, `BSD`) plus
  Windows `ConPTY`/VT.
- **Packaging model**: Dynamic linking against standard Linux
  distribution packages (`Debian`/`Ubuntu`, `Fedora`, `Arch`) versus
  static/vendored fallback on Windows, `macOS`, and standalone Python
  wheels.
- **Licensing**: Permissive `MPL-2.0`-compatible licenses only (no
  `GPL`; avoid `LGPL` because static/combined distribution in
  standalone wheels and binaries triggers copyleft/relinking duties).

---

## 1. Existing Baseline: How `magiblot/tvision` Works Today

Inspection of `/home/lawrence/项目/orchidee/tvision` shows that
`magiblot/tvision` predates modern grapheme-cluster terminal protocols
and relies on single-codepoint width queries plus `ncursesw` on POSIX.

### 1.1 UTF-8 Decoding and Grapheme Handling

- **Codepoint-by-codepoint UTF-8 decoding**:
  `tvision/source/platform/ttext.cpp` implements Bjoern Hoehrmann's DFA
  (`ttext::decode_utf8`, `ttext::mbtowc`, `ttext::mblen`) rather than a
  UAX #29 state machine.
- **No UAX #29 grapheme segmentation**: `TText::measure`
  (`tvision/source/platform/ttext.cpp#L121-L135`) counts
  `metrics.graphemeCount += (width > 0);`, equating graphemes with
  non-zero-width codepoints.
- **Zero-width appending with ZWJ rejection**: `TText::drawOneImpl`
  (`tvision/source/platform/ttext.cpp#L289-L403`) folds `width == 0`
  codepoints into the preceding `TScreenCell` via
  `TScreenCharacter::appendZeroWidthChar`
  (`tvision/include/tvision/scrncell.h#L184-L205`), capped at a fixed
  15-byte buffer (`char _text[15]` with `fOverflow`).
  `ttext::isZeroWidthJoiner` (`ttext.cpp#L289-L295`) explicitly drops
  `U+200D` (`ZERO WIDTH JOINER`) so ZWJ sequences are never joined into
  a cell.

### 1.2 Terminal Cell-Width Calculation

`Platform::charOps.width` in `tvision/source/platform/platfchr.cpp`
dispatches per platform:

- **POSIX** (`unixCharWidth`, `platfchr.cpp#L53-L56`): Calls libc
  `wcwidth(wc)` under `setlocale(LC_ALL, "")` (`platfchr.cpp#L40`).
  Width reflects the host OS `LC_CTYPE` locale database, which lags
  recent Unicode releases and cannot account for multi-codepoint
  sequences (`VS15`, `VS16`, `ZWJ`, regional indicators).
- **Linux Console** (`linuxConsoleCharWidth`, `platfchr.cpp#L57-L79`):
  When `ConsoleCtl::isLinuxConsole()` holds, switches to a hardcoded
  Markus Kuhn `wcwidth` table dated `2007-05-26` returning `1` or `2`
  (no zero-width characters).
- **Windows** (`WinWidth::calcWidth`,
  `tvision/source/platform/winwidth.cpp#L60-L100`): On non-legacy VT
  consoles, allocates a per-thread offscreen
  `CONSOLE_TEXTMODE_BUFFER`, writes the UTF-16 character followed by a
  sentinel `'#'` via `WriteConsoleW`, inspects
  `CONSOLE_SCREEN_BUFFER_INFO::dwCursorPosition.X - 1`, and reads back
  `'#'` via `ReadConsoleOutputCharacterW` to work around
  `microsoft/terminal#11756`. Results are memoized per thread and reset on
  font changes (`tvision/source/platform/win32con.cpp#L334-L341`). Legacy
  consoles return UTF-16 code-unit length (`winwidth.cpp#L71-L73`).

### 1.3 Terminal Capability Detection

- **Build-time linking**: `tvision/source/CMakeLists.txt#L91-L128`
  requires `ncursesw` (falling back to `ncurses` on Apple) and
  optionally `tinfow`/`tinfo` on non-Windows targets.
- **Minimal terminfo reliance**: `NcursesDisplay::create`
  (`tvision/source/platform/ncurdisp.cpp#L18-L63`) calls `newterm()`,
  `start_color()`, and `curs_set()`, and passes `COLORS` as
  `tentativeColorCount` to `TermCap::getDisplayCapabilities`
  (`tvision/source/platform/ansiwrit.cpp#L13-L46`). Actual screen
  rendering bypasses `ncurses` windows and emits raw CSI/SGR sequences
  through `AnsiScreenWriter`.
- **Static heuristics and environment overrides**:
  `TermCap::getDisplayCapabilities` (`ansiwrit.cpp#L13-L46`) upgrades
  color depth from `$COLORTERM` (`truecolor` / `24bit`), promotes
  `TERM=xterm` from 8 to 16 colors, and sets `qfBoldIsBright |
  qfBlinkIsBright | qfNoItalic | qfNoUnderline` for the Linux console.
- **Selective runtime probing and raw protocol enables**:
  `TermIO::keyModsOn` (`tvision/source/platform/termio.cpp#L299-L340`)
  unconditionally emits XTerm `modifyOtherKeys` (`CSI > 4 ; 1 m`),
  Kitty keyboard protocol (`CSI > 5 u`), ConPTY `win32-input-mode`
  (`CSI ? 9001 h`), far2l extensions, and bracketed paste (`CSI ? 2004
  h`). For OSC 52 clipboard read support, it reads `$TERM` for
  `alacritty`/`foot`, otherwise sends `XTGETTCAP`
  (`DCS + q ... ST` for `kitty-query-clipboard_control`) plus `OSC 60`
  (`allowWindowOps`), followed by `CSI 2J` to erase any echoed escape
  bytes. On exit, `TermIO::consumeUnprocessedInput`
  (`termio.cpp#L977-L1002`) sends DSR (`CSI 6n`) and drains input up
  to 200 ms.
- **Windows VT probing**: `Win32ConsoleAdapter::initOutputMode`
  (`tvision/source/platform/win32con.cpp#L80-L104`) checks `isWine()`
  (because Wine reports success for `ENABLE_VIRTUAL_TERMINAL_PROCESSING`
  without supporting VT) and probes `ENABLE_VIRTUAL_TERMINAL_PROCESSING`
  via `SetConsoleMode`/`GetConsoleMode` to select `Direct` 24-bit VT
  rendering vs. legacy 16-color Win32 console calls.

---

## 2. UTF-8 Grapheme Segmentation and Terminal Cell Width

### 2.1 Why Codepoint Width Is Insufficient

Three Unicode standards interact in terminal rendering:

- **UAX #29 (Unicode Text Segmentation)** defines Extended Grapheme
  Clusters so base characters, combining marks, skin-tone modifiers,
  regional indicator pairs, variation selectors, and ZWJ sequences form
  one indivisible unit (https://www.unicode.org/reports/tr29/).
- **UAX #11 (East Asian Width)** classifies codepoints (`W`, `F`, `H`,
  `Na`, `N`, `A`), mapping wide CJK and default-emoji characters to 2
  cells and narrow/neutral characters to 1 cell
  (https://www.unicode.org/reports/tr11/).
- **UTS #51 (Unicode Emoji)** defines emoji presentation defaults and
  sequences: `VS15` (`U+FE0E`) selects narrow text presentation (1 cell
  in conforming terminals), `VS16` (`U+FE0F`) selects wide emoji
  presentation (2 cells), and `ZWJ` (`U+200D`) binds multi-emoji
  sequences into a single 2-cell cluster
  (https://www.unicode.org/reports/tr51/).

Terminals implementing **DEC Mode 2027** (`CSI ? 2027 h`, originated in
Contour and adopted by Ghostty, WezTerm, etc.) align cursor advancement
with UAX #29 clusters rather than per-codepoint `wcwidth`
(https://contour-terminal.org/vt-extensions/grapheme-clustering/,
https://mitchellh.com/writing/grapheme-clusters-in-terminals). Even
without Mode 2027, an application using a grapheme-cluster engine must
know whether the host terminal wraps or splits ZWJ/VS16 sequences.

### 2.2 Candidate Comparison

| Library | License | UAX #29 Graphemes | UAX #11 / Cell Width | VS15 / VS16 / ZWJ Cluster Width | Linux Dynamic Pkg (`Deb`/`Fed`/`Arch`) | Static / Windows / Wheel Story |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`utf8proc`** | `MIT` + Unicode Data License | Yes (`utf8proc_grapheme_break_stateful`) | Per-codepoint `utf8proc_charwidth` | No built-in cluster width; needs thin wrapper | `libutf8proc-dev` / `utf8proc-devel` / `libutf8proc` | CMake + MSVC/POSIX; ~300-400 KB static |
| **`libgrapheme`** | `ISC` | Yes (`grapheme_next_character_break_utf8`) | None | None | AUR only (not in Deb/Fed/Arch core) | POSIX `Makefile` only; ~400 KB `.a`; no MSVC CMake |
| **`uni-algo`** | `MIT` OR `Unlicense` (+ Unicode) | Yes (`una::views::grapheme::utf8`) | None (core props only) | None | AUR only (Deb prospective) | C++17 header-only/CMake; `vcpkg`; easy static |
| **`ICU` (`icu4c`)** | `Unicode-3.0` | Yes (`ubrk_open(UBRK_CHARACTER)`) | `UCHAR_EAST_ASIAN_WIDTH` | Needs cluster wrapper | `libicu-dev` / `libicu-devel` / `icu` (soname churn) | Heavy (~20-30 MB `icudata.a` unfiltered; 1-3 MB filtered) |
| **Generated UCD tables** | `Unicode-3.0` (data) + `MPL-2.0` (code) | Custom/exact UAX #29 DFA | Custom/exact UAX #11 table | Built directly into cluster width fn | N/A (header/object in tree) | Zero external deps; identical across all targets & wheels |

### 2.3 Detailed Findings per Option

#### `utf8proc` (`JuliaStrings/utf8proc`)

- **License**: `MIT` ("Expat") plus Unicode Data License notices in
  `LICENSE.md` (https://github.com/JuliaStrings/utf8proc). Permissive
  and `MPL-2.0`-compatible.
- **Unicode & API**: Tracks recent Unicode standards (`v2.9.0` = Unicode
  15.1, `v2.10.x` = Unicode 16, `v2.11.0` = Unicode 17, `v2.12.0` =
  Unicode 18). Provides `utf8proc_grapheme_break_stateful()` for full
  UAX #29 stateful extended grapheme cluster breaking, plus
  `utf8proc_charwidth()` and `utf8proc_charwidth_ambiguous()`
  (https://juliastrings.github.io/utf8proc/).
- **Width limitation**: `utf8proc_charwidth()` accepts a single
  `utf8proc_int32_t` codepoint. It returns `0` for `VS15`, `VS16`, and
  `ZWJ` independently, so it cannot adjust width for `base + VS16` ->
  `2` or `emoji + VS15` -> `1` without a cluster-level wrapper using
  `utf8proc_grapheme_break_stateful()` and `utf8proc_get_property()`.
- **Distribution & Portability**: Official `CMakeLists.txt` supports
  POSIX, Windows MSVC/MinGW, and static or shared linking. Universally
  available as a shared system library on Linux (`libutf8proc-dev` on
  Debian/Ubuntu, `utf8proc-devel` on Fedora, `libutf8proc` on Arch Extra)
  and small enough to vendor statically for Windows and Python wheels.

#### `libgrapheme` (`suckless.org`)

- **License**: `ISC` (https://libs.suckless.org/libgrapheme/).
  Permissive and `MPL-2.0`-compatible.
- **Unicode & API**: Freestanding C99 library (no libc runtime
  dependency) implementing UAX #29 grapheme, word, sentence, and line
  breaks (`grapheme_next_character_break_utf8()`) for Unicode 15.0/15.1+.
- **Width limitation**: Does not provide `wcwidth()` or East Asian Width
  properties; a separate width table and cluster-width rule engine are
  still required.
- **Distribution & Portability**: Uses a POSIX `Makefile` and
  `./configure` without native CMake or MSVC support (Windows builds
  require MinGW/MSYS2 or custom build rules). Absent from official
  Debian and Fedora repositories and present only in Arch AUR, making
  Linux distro dynamic linking impractical. Static archive size is
  ~400 KB.

#### `uni-algo` (`uni-algo/uni-algo`)

- **License**: Dual-licensed `Unlicense OR MIT`, with Unicode data under
  `Unicode-3.0` (https://github.com/uni-algo/uni-algo). Permissive and
  `MPL-2.0`-compatible.
- **Unicode & API**: Modern C++17 library with CMake support and
  `una::views::grapheme::utf8` (`uni_algo/ranges_grapheme.h`) for UAX #29
  segmentation, plus general codepoint properties (`uni_algo/prop.h`).
- **Width limitation**: Does not implement `wcwidth` or UAX #11 East
  Asian Width properties out of the box.
- **Distribution & Portability**: Available via `vcpkg`, Homebrew, and
  Arch AUR, but not in official Debian, Fedora, or Arch main repos.
  Suitable for header-only/static vendoring, not distro dynamic linking.

#### `ICU` (`unicode-org/icu`)

- **License**: `Unicode-3.0` (modern ICU)
  (https://github.com/unicode-org/icu). Permissive and
  `MPL-2.0`-compatible.
- **Unicode & API**: Provides UAX #29 via `UBreakIterator`
  (`ubrk_open(UBRK_CHARACTER, ...)`), UAX #11 via
  `u_getIntPropertyValue(c, UCHAR_EAST_ASIAN_WIDTH)`, and emoji
  properties (`UCHAR_EMOJI`, `UCHAR_EMOJI_PRESENTATION`). Still needs a
  cluster-level width policy for `VS15`/`VS16`/ZWJ terminal cells.
- **Distribution & Portability**: Packaged in all Linux distros
  (`libicu-dev`, `libicu-devel`, `icu`), though soname bumps across OS
  versions complicate prebuilt binary portability. For static builds
  (Windows, standalone Python wheels), default `libicudata.a` adds
  ~20-30+ MB (~25-45 MB total binary bloat) unless stripped via a
  custom `ICU_DATA_FILTER_FILE` (~1-3 MB minimum), making it excessively
  heavy for a TUI library.

#### Generated / Custom UCD Tables

- **License**: Data tables derived from Unicode Character Database (UCD)
  files (`GraphemeBreakProperty.txt`, `EastAsianWidth.txt`,
  `emoji-data.txt`, `DerivedCoreProperties.txt`) fall under
  `Unicode-3.0`; the generator and runtime state machine are `MPL-2.0`.
- **Capabilities**: Directly encodes UAX #29 extended grapheme cluster
  state transitions, UAX #11 widths, UTS #51 default emoji presentation,
  `VS15`/`VS16` overrides, `ZWJ` sequence collapsing, regional indicator
  pairs, and configurable Ambiguous (`A`) width, matching Mode 2027
  semantics (and optionally terminal-quirk overrides like `jquast/wcwidth`
  + `ucs-detect`, https://pypi.org/project/wcwidth/).
- **Distribution & Portability**: Zero external dependencies, no ABI or
  distro packaging mismatches, tiny footprint (tens of KB using staged
  bit-packed tables), and identical behavior across POSIX, Windows
  ConPTY, macOS, and Python wheels. Trade-off is maintaining an offline
  UCD table-generation script when bumping Unicode versions.

---

## 3. Terminal Capability Detection

### 3.1 Candidate Comparison

| Approach | License | POSIX (`Linux`/`macOS`/`BSD`) | Windows `ConPTY` / VT | Linux Distro Dynamic Link | Static / Python Wheel Story | Accuracy on Modern Features (`RGB`, `2026`, `2027`, `OSC 52`) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`terminfo` via `ncurses`/`libtinfo`** | `MIT-X11` (ncurses `COPYING`) | Yes (`/usr/share/terminfo`) | No system DB or native DLL (MinGW/vcpkg ports only) | `libtinfo-dev`/`ncurses-devel`/`ncurses` (`libncursesw.so` on Arch) | Poor on Windows/macOS (stale OS DB or missing `ncursesw`) | Poor over SSH/containers and lags `RGB`, `2026`, `2027`, Kitty keys |
| **`unibilium`** | **`LGPL-3.0-or-later`** | Yes | MSYS2 only (no native MSVC) | `libunibilium-dev`/`unibilium-devel`/`unibilium` | **Disqualified (LGPLv3)** for static wheels | Reads compiled terminfo only; same stale-DB issue |
| **`$TERM` + Runtime Probing** | Project-owned (`MPL-2.0`) | Yes (raw tty I/O) | Partial/varies (`DECRQM` works; ConPTY quirks exist) | N/A (zero external deps) | Self-contained | High: `DECRQM` verifies `2026`/`2027`; `XTGETTCAP` queries terminal |
| **Static Fallback Profiles** | Project-owned (`MPL-2.0`) | Yes | Yes (Win32 VT + `$WT_SESSION`) | N/A (zero external deps) | Self-contained | Good baseline when combined with env vars & OS probes |

### 3.2 Detailed Findings per Option

#### `terminfo` via `ncurses` / `libtinfo`

- **License**: Permissive MIT/X11-derived `ncurses` license (`COPYING`),
  non-copyleft and `MPL-2.0`-compatible (includes a standard
  no-endorsement/advertising clause).
- **Capabilities & API**: `setupterm()`, `tigetflag()`, `tigetnum()`,
  and `tigetstr()` read compiled terminfo binaries indexed by `$TERM`.
- **Platform & Packaging Caveats**:
  - **Linux**: `libtinfo` is split into `libtinfo-dev` (Debian/Ubuntu)
    or bundled in `ncurses-devel` (Fedora), whereas Arch Linux ships
    `libncursesw.so` in `ncurses` without a separate `libtinfo` package.
  - **macOS**: System SDK ships `libncurses` without `libncursesw` and
    an older `/usr/share/terminfo` database; Homebrew `ncurses` is
    keg-only and requires `TERMINFO` overrides if used.
  - **Windows**: No system `libtinfo`/`ncurses` or `/usr/share/terminfo`
    exists. While upstream `ncurses` has MinGW/vcpkg Win32/ConPTY
    drivers (`#win32con`, `ms-terminal`), relying on `ncurses` forces a
    heavy non-native dependency into Windows builds and Python wheels.
  - **Capability Blind Spots**: System `terminfo` entries lag terminal
    emulators (especially over SSH, inside `tmux`/containers, or for
    `RGB`/`Tc`, Mode `2026`, Mode `2027`, and Kitty keyboard extensions).

#### `unibilium` (`mauke/unibilium` / `neovim/unibilium`)

- **License**: **`LGPL-3.0-or-later`**
  (https://github.com/neovim/unibilium). Although `MPL-2.0` permits
  combining into a Larger Work under `LGPL` (Section 3.3), `LGPL-3.0`
  imposes reverse-engineering and relinking/object-distribution duties on
  statically linked executables and Python wheels. **Avoid / reject**
  under the permissive-licensing rule.
- **Technical note**: Parses compiled terminfo files without `ncurses`,
  packaged in Debian/Fedora/Arch/MSYS2, but offers no native MSVC
  build and shares `terminfo`'s stale-database limitation.

#### `$TERM` + Runtime Probing (`DA1`, `DA2`, `XTGETTCAP`, `DECRQM`)

- **Protocol Primitives** (zero external dependencies, `MPL-2.0`):
  - **DA1 (`CSI c` / `CSI 0 c`)**: Queries terminal conformance class and
    core extensions (https://vt100.net/docs/vt510-rm/DA1.html).
  - **DA2 (`CSI > c` / `CSI > 0 c`)**: Queries terminal model code
    (`Pp`) and firmware version (`Pv`) for version-specific quirk
    workarounds (https://vt100.net/docs/vt510-rm/DA2.html).
  - **DECRQM (`CSI ? Ps $ p`) -> DECRPM (`CSI ? Ps ; Pm $ y`)**: Queries
    whether DEC private modes are supported, set (`1`), reset (`2`), or
    unknown (`0`) (https://vt100.net/docs/vt510-rm/DECRQM.html).
    Crucial for probing **Mode 2026** (synchronized output) and **Mode
    2027** (UAX #29 grapheme clustering)
    (https://contour-terminal.org/vt-extensions/grapheme-clustering/).
    Supported by Ghostty, Contour, WezTerm, Kitty, foot, and Windows
    Terminal / ConPTY (https://github.com/microsoft/terminal).
  - **XTGETTCAP (`DCS + q <hex> ST`)**: Queries capability strings
    directly from the terminal emulator, bypassing stale remote
    `terminfo` files over SSH.
- **Operational Caveats**:
  - Requires raw/non-canonical tty mode, bounded read timeouts (to avoid
    hanging over slow SSH or dumb pipes), and a fallback delimiter like
    `DA1` or `DSR` (`CSI 6n`) so unsupported queries do not stall startup.
  - Legacy terminals or `conhost.exe` may ignore or echo unknown DCS/OSC
    strings; `tvision` mitigates this on `XTGETTCAP`/`OSC 60` via
    conditional probing and `CSI 2J` cleanup (`termio.cpp#L314-L337`).
  - Windows `ConPTY` intercepts/translates certain VT queries rather
    than passing everything verbatim from the host terminal, so probing
    must tolerate missing `XTGETTCAP` replies on Windows.

#### Static Fallback Profiles

- **Mechanism**: Built-in lookup table keyed by OS console probes
  (`ENABLE_VIRTUAL_TERMINAL_PROCESSING`, `isWine()`, `TIOCLINUX` Linux
  VT) plus `$TERM`, `$COLORTERM`, `$TERM_PROGRAM`, and `$WT_SESSION`.
- **Role**: Supplies an immediate, zero-RTT safe baseline when stdin/stdout
  is non-probing, probing is disabled, or a query times out, and covers
  quirks not exposed by VT queries (e.g., Linux VT bold/blink-is-bright
  and missing italic/underline).

---

## 4. Synthesis and Architectural Takeaways

1. **Unicode Graphemes & Cell Width**:
   - **Recommended primary path**: Either **(a) `utf8proc`** (dynamically
     linked on Linux distros via `libutf8proc-dev`/`utf8proc-devel`/
     `libutf8proc`, statically compiled via CMake on Windows/macOS/Python
     wheels, `MIT` + Unicode license) paired with a small project-owned
     cluster-width state machine for `VS15`/`VS16`/ZWJ/regional
     indicators, **or (b) generated UCD tables** (`Unicode-3.0` data +
     `MPL-2.0` codegen) if zero third-party C dependencies and exact
     cross-platform Unicode version pinning are preferred.
   - **Reject `ICU`** (20-30+ MB static data bloat for wheels/Windows)
     and avoid **`libgrapheme` / `uni-algo`** as primary width
     solutions because neither provides UAX #11 cell width and neither is
     packaged in official Debian/Fedora/Arch repositories.
   - Replace `tvision`'s `wcwidth()`, hardcoded 2007 Linux table, offscreen
     Win32 `WriteConsoleW` probe, and `isZeroWidthJoiner()` drop logic
     with a single unified UAX #29 + cluster-width engine, toggled to
     cluster mode when **Mode 2027** is negotiated.
2. **Terminal Capability Detection**:
   - **Reject `unibilium`** (`LGPL-3.0-or-later`) and **drop `ncurses` /
     `libtinfo` as a hard dependency** (especially for Windows/ConPTY and
     standalone Python wheels).
   - **Recommended architecture**: Use **Static Fallback Profiles**
     (derived from OS console APIs and `$TERM`/`$COLORTERM`/
     `$TERM_PROGRAM`/`$WT_SESSION`) layered under **Bounded Runtime
     Probing** (`DA1`/`DA2` + `DECRQM` for Modes `2026` and `2027`, plus
     guarded `XTGETTCAP` on POSIX). On POSIX only, an optional minimal
     binary terminfo reader (clean-room `MPL-2.0` parser reading
     `/usr/share/terminfo` or `dlopen("libtinfo")`) can be added later if
     exotic legacy hardware terminals require it.

---

## Primary Sources Cited

- `tvision` repository files:
  - `/home/lawrence/项目/orchidee/tvision/source/platform/ttext.cpp`
  - `/home/lawrence/项目/orchidee/tvision/include/tvision/scrncell.h`
  - `/home/lawrence/项目/orchidee/tvision/source/platform/platfchr.cpp`
  - `/home/lawrence/项目/orchidee/tvision/source/platform/winwidth.cpp`
  - `/home/lawrence/项目/orchidee/tvision/source/platform/win32con.cpp`
  - `/home/lawrence/项目/orchidee/tvision/source/platform/ncurdisp.cpp`
  - `/home/lawrence/项目/orchidee/tvision/source/platform/ansiwrit.cpp`
  - `/home/lawrence/项目/orchidee/tvision/source/platform/termio.cpp`
  - `/home/lawrence/项目/orchidee/tvision/source/CMakeLists.txt`
- `orchidee` license: `/home/lawrence/项目/orchidee/LICENSE` (`MPL-2.0`)
- Unicode specs:
  - https://www.unicode.org/reports/tr29/
  - https://www.unicode.org/reports/tr11/
  - https://www.unicode.org/reports/tr51/
- Libraries & packages:
  - https://github.com/JuliaStrings/utf8proc and
    https://juliastrings.github.io/utf8proc/
  - https://libs.suckless.org/libgrapheme/
  - https://github.com/uni-algo/uni-algo
  - https://github.com/unicode-org/icu
  - https://github.com/neovim/unibilium
  - https://invisible-island.net/ncurses/
  - https://pypi.org/project/wcwidth/
- Terminal protocols & ConPTY:
  - https://vt100.net/docs/vt510-rm/DA1.html
  - https://vt100.net/docs/vt510-rm/DA2.html
  - https://vt100.net/docs/vt510-rm/DECRQM.html
  - https://contour-terminal.org/vt-extensions/grapheme-clustering/
  - https://mitchellh.com/writing/grapheme-clusters-in-terminals
  - https://github.com/microsoft/terminal
