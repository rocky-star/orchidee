# FFI, Async Event-Loop, and Packaging Constraints Across Target Languages

This report surveys primary-source FFI, object-lifetime,
native event-loop integration,
and binary packaging constraints for Python, C++, Racket, and .NET,
and synthesizes C ABI design patterns that avoid event-loop ownership
conflicts across all four targets.

## Summary Comparison

| Dimension | Python | C++ | Racket (CS / Chez Scheme) | .NET |
| --- | --- | --- | --- | --- |
| Primary FFI mechanism | `ctypes`, `cffi` (ABI/API), C-API, `nanobind` (C++17) | Direct `extern "C"` / RAII wrapper | `ffi/unsafe` (`_fun`, `_cprocedure`, `ffi-lib`) | `[LibraryImport]` (source-gen), `[DllImport]`, `NativeLibrary` |
| GC / lifetime model | Refcount + cyclic GC; `PyCapsule`, `ffi.gc`, manual `CFUNCTYPE` keepalive | Deterministic RAII (`std::unique_ptr` with custom deleter) | Moving generational GC; `'raw` vs `'atomic-interior`; custodians + finalizers | Compacting GC; `SafeHandle` (`CriticalFinalizerObject`), `GCHandle` |
| Blocking & GIL/VM lock | `CDLL` / `cffi` / `Py_BEGIN_ALLOW_THREADS` / `nb::gil_scoped_release` | OS threads; no runtime lock | `#:blocking? #t` runs call on OS worker thread pool | Cooperative->preemptive GC transition (or `SuppressGCTransition`) |
| Foreign-thread callbacks | `PyGILState_Ensure`, `cffi` `extern "Python"`, `CFUNCTYPE` (must keep alive) | Direct function pointer + `void *ctx`; must not throw | `#:async-apply` thunk or `ffi/unsafe/os-thread` (restricted atomic mode) | `[UnmanagedCallersOnly]` or `GCHandle` + delegate; must catch all exceptions |
| Native async readiness | POSIX `loop.add_reader` (FD); Windows `ProactorEventLoop` lacks `add_reader` | Host-chosen (`epoll`/`kqueue`/IOCP/callbacks) | `sync` on `unsafe-file-descriptor->semaphore` (POSIX FD or Win32 `HANDLE`) | Win32 `RegisterWaitForSingleObject` / IOCP; POSIX pipes/sockets (no arbitrary FD epoll API) |
| Standalone packaging | `cibuildwheel` + `auditwheel` / `delocate` / `delvewheel` (or distro unbundled) | System packages, CMake/vcpkg/Conan, static or versioned DSO | `raco pkg` platform `deps` (`#:platform`), `copy-foreign-libs`, `define-runtime-path` | NuGet `runtimes/{rid}/native/` + `NativeLibrary.SetDllImportResolver` |

---

## 1. Python (Reference Toolkit)

### 1.1 FFI Mechanisms and Tradeoffs

#### `ctypes`

`ctypes` loads shared libraries dynamically via `CDLL` / `WinDLL`
using `libffi` at runtime,
requiring no C compiler at install time.
See [ctypes documentation](https://docs.python.org/3/library/ctypes.html).

- **GIL handling**: `CDLL` releases the GIL around foreign C calls,
  whereas `PyDLL` keeps the GIL held for calling Python C-API symbols
  directly.
  See [ctypes documentation](https://docs.python.org/3/library/ctypes.html).
- **Callback lifetime trap**: `CFUNCTYPE()` returns a C-callable
  trampoline,
  but `ctypes` does **not** retain a strong reference to the callback
  object.
  If Python garbage-collects the `CFUNCTYPE` instance while C retains
  the function pointer,
  invoking the callback causes memory corruption or a segfault.
  Callers must store strong references for the full C-side lifetime.
  See [ctypes documentation](https://docs.python.org/3/library/ctypes.html).
- **Maintenance and performance**: `ctypes` duplicates C declarations
  manually in Python without compiler type-checking,
  incurs per-call `libffi` marshaling overhead,
  and cannot expose C preprocessor macros or inline functions.

#### `cffi`

`cffi` separates **ABI vs. API** mode and **in-line vs. out-of-line**
preparation.
See [CFFI Overview](https://cffi.readthedocs.io/en/latest/overview.html)
and [CFFI Reference](https://cffi.readthedocs.io/en/latest/ref.html).

- **ABI vs. API mode**: ABI mode (`ffi.dlopen()`) loads a precompiled
  shared library via `libffi` without a C compiler,
  sharing `ctypes`'s layout-mismatch risks.
  API mode (`ffibuilder.set_source()`) invokes a C compiler against the
  library's C header to compile a CPython extension module,
  eliminating struct-layout drift and avoiding `libffi` call overhead.
  See [CFFI Overview](https://cffi.readthedocs.io/en/latest/overview.html).
- **Out-of-line production use**: Out-of-line API mode compiles a
  standalone extension module at build time and produces standard
  platform wheels,
  whereas in-line mode compiles or loads at import time.
  See [CFFI Overview](https://cffi.readthedocs.io/en/latest/overview.html).
- **GIL and callbacks**: On GIL-enabled CPython,
  `cffi` releases the GIL before entering C functions and automatically
  acquires the GIL (creating temporary thread state if needed) when C
  invokes `extern "Python"` / `@ffi.def_extern()` static callbacks.
  See [Using the ffi/lib objects](https://cffi.readthedocs.io/en/latest/using.html)
  and [CFFI Reference](https://cffi.readthedocs.io/en/latest/ref.html).
- **Lifetimes**: `ffi.gc(cdata, destructor)` attaches a destructor run
  when the returned `cdata` wrapper is collected,
  though CFFI warns against relying on GC alone for scarce resources like
  file descriptors (especially on PyPy) and recommends deterministic
  cleanup (`try`/`finally` or context managers).
  See [CFFI Reference](https://cffi.readthedocs.io/en/latest/ref.html).

#### Python C-API and Stable ABI (`abi3`)

Hand-written CPython C extensions give direct control over object
lifetimes, zero-copy buffers, and GIL transitions.

- **GIL macros**: Extensions wrap blocking or CPU-heavy C calls in
  `Py_BEGIN_ALLOW_THREADS` / `Py_END_ALLOW_THREADS`,
  and foreign OS threads entering Python use `PyGILState_Ensure()` /
  `PyGILState_Release()`.
  See [Initialization, finalization, and threads](https://docs.python.org/3/c-api/init.html).
- **Opaque handles**: `PyCapsule` wraps `void *` pointers with a type
  name and optional `PyCapsule_Destructor` for deterministic or
  GC-backed cleanup across modules.
  See [Capsules](https://docs.python.org/3/c-api/capsule.html).
- **Limited API / Stable ABI**: Defining `Py_LIMITED_API` restricts
  compilation to the Stable ABI so a single `abi3` wheel runs across
  minor CPython releases without recompilation;
  on Windows, extensions link against `python3.dll` instead of
  version-specific `python3X.dll`.
  Stable ABI functions are also exported as real C functions (not
  macros),
  allowing dynamic FFI callers to invoke them.
  See [C API and ABI Stability](https://docs.python.org/3/c-api/stable.html).

#### `nanobind` (Binding C++ vs. Pure C ABI Tradeoffs)

`nanobind` is a **C++17** binding library—not a pure-C binding tool—that
compiles C++ binding definitions against CPython's C API.
See [nanobind documentation](https://nanobind.readthedocs.io/en/latest/)
and [nanobind ABI documentation](https://nanobind.readthedocs.io/en/latest/abi.html).

- **Efficiency and ergonomics**: Compared with `pybind11`,
  `nanobind` stores instance data inline inside `PyObject` (avoiding
  separate holder allocations),
  compiles ~2.7–4.4x faster,
  yields ~3–5x smaller binaries,
  and cuts call overhead ~10x,
  while offering `nb::gil_scoped_release` (including free-threaded PEP
  703 lock release), `nb::capsule`, and zero-copy `nb::ndarray`.
  See [nanobind benchmarks](https://nanobind.readthedocs.io/en/latest/benchmark.html),
  [nanobind ownership](https://nanobind.readthedocs.io/en/latest/ownership.html),
  and [nanobind threading](https://nanobind.readthedocs.io/en/latest/threads.html).
- **Stable ABI (`STABLE_ABI`)**: Direct `STABLE_ABI` requires **Python
  3.12+**,
  while `nanobind`'s **split mode** lowers the floor to **Python 3.10**
  by separating a stable-ABI frontend from a per-version backend.
  See [nanobind ABI documentation](https://nanobind.readthedocs.io/en/latest/abi.html).
- **Tradeoffs—binding C ABI vs. C++ with `nanobind`**:
  - Binding a **C++ API directly** with `nanobind` provides zero-copy
    buffers, RAII ownership policies (`nb::rv_policy`), C++ exception
    translation, and template/overload ergonomics,
    **but** couples the wheel build to a C++17 toolchain,
    requires matching the C++ standard library ABI (`libstdc++` Dual ABI
    or MSVC CRT) when linking against an external prebuilt C++ library,
    and precludes compiler-free runtime loading (`ctypes`/`cffi` ABI
    mode).
  - Binding a **pure C ABI** via `cffi` API mode or a thin CPython
    `abi3` extension (or wrapping the C ABI in a small `nanobind` C++17
    shim built inside the same wheel) isolates callers from C++ ABI
    breakage and keeps Python's minimum C-ABI compatibility broad
    (Python 3.8+ `abi3` vs. `nanobind` 3.12+ or 3.10+ split mode).

### 1.2 `asyncio` Event-Loop Integration (POSIX vs. Windows)

- **POSIX (`SelectorEventLoop`)**: Uses OS `selectors` (`epoll`,
  `kqueue`, `poll`, `select`).
  `loop.add_reader(fd, callback)` and `loop.add_writer(fd, callback)`
  monitor arbitrary pollable file descriptors (pipes, sockets,
  `eventfd`, `signalfd`).
  `loop.call_soon_threadsafe(callback, *args)` wakes the loop from any
  OS thread via its internal wakeup fd.
  See [asyncio Event Loop](https://docs.python.org/3/library/asyncio-eventloop.html).
- **Windows `ProactorEventLoop` (default since Python 3.8)**: Built on
  Windows I/O Completion Ports (IOCP).
  `loop.add_reader()` and `loop.add_writer()` are **not supported** and
  raise `NotImplementedError`.
  `loop.connect_read_pipe()` / `connect_write_pipe()` require handles
  opened for overlapped I/O (`FILE_FLAG_OVERLAPPED`).
  Internal helpers such as `IocpProactor.wait_for_handle` exist in
  CPython's IOCP implementation for Windows waitable `HANDLE`s,
  but `_proactor` is a private implementation detail rather than a
  public `asyncio` contract.
  See [asyncio Platform Support](https://docs.python.org/3/library/asyncio-platforms.html)
  and [asyncio Event Loop](https://docs.python.org/3/library/asyncio-eventloop.html).
- **Windows `SelectorEventLoop`**: Uses Win32 `SelectSelector`
  (`select()`),
  which **only supports Winsock sockets** (not pipes, files, or
  arbitrary Win32 `HANDLE`s),
  caps out at **512 sockets**,
  and does not implement `connect_read_pipe()`, `connect_write_pipe()`,
  or subprocesses.
  See [asyncio Platform Support](https://docs.python.org/3/library/asyncio-platforms.html).
- **Cross-platform implication**: A native library cannot rely on
  `loop.add_reader()` on Windows under the default `ProactorEventLoop`.
  On Windows, either a C-side wakeup calls `loop.call_soon_threadsafe`
  (holding the GIL briefly via `PyGILState_Ensure`),
  or Python uses an overlapped pipe/socketpair or a lightweight
  waiter thread that bridges to `call_soon_threadsafe`.

### 1.3 Packaging: Linux Distro Dynamic Linking vs. Standalone Wheels

- **Standalone PyPI wheels (`cibuildwheel`)**:
  - **Linux (`auditwheel`)**: Inspects ELF `DT_NEEDED` entries against
    the `manylinux` (PEP 600 `manylinux_x_y`, e.g., `manylinux_2_28`) or
    `musllinux` (PEP 656 `musllinux_x_y`) baseline,
    copies non-system `.so` dependencies into the wheel,
    rewrites `SONAME`/`RPATH`, and retags the wheel.
    See [Python Packaging User Guide: Platform Compatibility Tags](https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/)
    and [cibuildwheel options](https://cibuildwheel.pypa.io/en/stable/options/).
  - **macOS (`delocate`)**: Runs `delocate-wheel` to bundle `.dylib`
    dependencies and rewrite Mach-O load commands (`@loader_path`).
    See [cibuildwheel options](https://cibuildwheel.pypa.io/en/stable/options/).
  - **Windows (`delvewheel`)**: Default in `cibuildwheel` v4+;
    bundles dependent DLLs into `<pkg>.libs/` and injects
    `os.add_dll_directory()` (required since Python 3.8 no longer
    searches `PATH` for extension dependencies) and delay-load hooks in
    `__init__.py`.
    See [cibuildwheel options](https://cibuildwheel.pypa.io/en/stable/options/)
    and [delvewheel](https://pypi.org/project/delvewheel/).
  - **`ctypes` / `dlopen` packaging trap**: `auditwheel`, `delocate`,
    and `delvewheel` discover dependencies from **compiled extension
    binary headers** (`DT_NEEDED`, Mach-O load commands, PE imports).
    A pure-Python (`py3-none-any`) wheel using `ctypes.CDLL()` or
    `cffi` ABI mode is ignored by wheel repair tools and cannot receive
    platform-specific `manylinux`/`win_amd64` tags cleanly unless
    shipped with a compiled extension (e.g., `cffi` API mode or C/C++
    extension) or manually bundled and loaded by absolute path.
    See [auditwheel limitations](https://auditwheel.readthedocs.io/en/latest/limitations.html).
- **Linux distro dynamic linking**: Distro packagers (Fedora, Debian)
  enforce **unbundling policies**:
  packaged software must delete vendored third-party libraries and link
  against system `.so` packages tracked by `SONAME` so security fixes
  propagate centrally without rebuilding every downstream wheel.
  Build systems must therefore support a toggle between bundled
  wheel builds and system-library discovery (`pkg-config` / CMake
  `find_package`).
  See [Fedora Packaging Guidelines: Bundled Libraries](https://docs.fedoraproject.org/en-US/packaging-guidelines/#bundling).

---

## 2. C++ (C ABI Wrapper and Native Usage)

### 2.1 C++ ABI Fragility vs. C ABI Stability

C++ Core Guidelines rule **I.26** mandates using a C-style subset
(`extern "C"`) for cross-compiler ABIs.
See [C++ Core Guidelines: I.26](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Ri-abi).

- **Standard-library and compiler ABI mismatches**: C++ name mangling,
  vtable layouts, exception tables, and standard types (`std::string`,
  `std::vector`, `std::function`) break across compilers, compiler
  versions, and standard-library modes—for example GCC `libstdc++`'s
  Dual ABI controlled by `_GLIBCXX_USE_CXX11_ABI` (`0` vs. `1`).
  See [GCC libstdc++ Dual ABI](https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html).
- **Windows CRT boundaries**: Mixing static (`/MT`) vs. dynamic (`/MD`)
  or Debug (`/MDd`) vs. Release (`/MD`) C Runtimes across a DLL boundary
  creates separate heaps and CRT internal tables.
  Passing `FILE*`, `std::locale`, or freeing `malloc`/`new` memory
  across differing CRTs corrupts the heap.
  Every exported C allocator must pair with an exported C deallocator
  inside the same binary,
  and OS handles (`HANDLE` / fd) should cross the boundary instead of
  CRT `FILE*`.
  See [Potential Errors Passing CRT Objects Across DLL Boundaries](https://learn.microsoft.com/en-us/cpp/c-runtime-library/potential-errors-passing-crt-objects-across-dll-boundaries).

### 2.2 Exception Boundaries and RAII Wrappers

- **No exceptions across `extern "C"`**: C callers and non-C++ runtimes
  have no C++ unwinding support;
  propagating a C++ exception out of an `extern "C"` function causes
  undefined behavior or process abort.
  Every `extern "C"` entry point (and C++ callback invoked from C) must
  catch all exceptions (`try { ... } catch (...)`) and translate them
  into explicit C error codes/messages,
  marked `noexcept` where appropriate.
  See [C++ Core Guidelines: E.16 / F.6](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Re-never-fail).
- **Header-only C++ wrapper (`CPL.3`)**: Following C++ Core Guidelines
  rule **CPL.3**,
  C++ consumers can wrap the C ABI in a lightweight header-only C++
  class (`std::unique_ptr<wf_handle, Deleter>`, `std::string_view`,
  `std::span`, and exception-throwing error checks) compiled entirely in
  the consumer's own toolchain and C++ standard library,
  gaining RAII ergonomics with zero cross-boundary ABI risk.
  See [C++ Core Guidelines: CPL.3](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines#Rcpl-c-interfaces).

### 2.3 Event-Loop Ownership and Packaging in C++

- C++ has no built-in runtime event loop or GC;
  consumers embed libraries into Boost.Asio, libuv, Qt, epoll/kqueue,
  or Win32 IOCP loops.
- For packaging, shipping a shared library with a pure C ABI header plus
  an optional header-only C++ wrapper works uniformly with system
  packages (`pkg-config`, CMake `CONFIG` packages), vcpkg, and Conan.

---

## 3. Racket (`ffi/unsafe`)

### 3.1 Foreign Calls, Blocking, and Threading

Racket's FFI (`ffi/unsafe`) defines foreign signatures via `_fun` /
`_cprocedure` and loads libraries via `ffi-lib`.
See [Racket Foreign Interface: Function Types](https://docs.racket-lang.org/foreign/C_Types.html#(part._._Function_Types))
and [Loading Foreign Libraries](https://docs.racket-lang.org/foreign/loading-libs.html).

- **`#:blocking? #t`**: Standard foreign calls block the entire Racket
  place (all green/coroutine threads in that place).
  Marking a call `#:blocking? #t` runs it in an OS worker thread so
  other Racket threads continue scheduling.
  See [Function Types](https://docs.racket-lang.org/foreign/C_Types.html#(part._._Function_Types)).
- **`#:async-apply` for foreign-thread callbacks**: When a C library
  invokes a Racket callback from an external OS thread,
  `#:async-apply` intercepts the invocation and receives a thunk (in
  atomic mode) that must be scheduled onto a Racket coroutine thread,
  blocking the foreign OS thread until the thunk returns.
  Providing a `box` returns that boxed value immediately without
  synchronizing with Racket threads.
  See [Function Types](https://docs.racket-lang.org/foreign/C_Types.html#(part._._Function_Types)).
- **`#:in-original-place? #t`**: Routes calls to non-place-safe C
  libraries through Racket's original place;
  callbacks from non-original places cannot safely access separate
  place allocators or raise exceptions across the callout.
  See [Function Types](https://docs.racket-lang.org/foreign/C_Types.html#(part._._Function_Types)).
- **`ffi/unsafe/os-thread`**: Available on Racket CS (`'chez-scheme`
  VM),
  `call-in-os-thread` runs a thunk in a dedicated OS thread in **atomic
  mode** alongside `make-os-semaphore` / `os-semaphore-post` /
  `os-semaphore-wait`.
  The thunk **must not** touch Racket threads, continuations, `sync`,
  `semaphore-post`, or parameters—making it suitable only as a thin
  bridge between C synchronization and OS semaphores.
  See [Operating System Threads](https://docs.racket-lang.org/foreign/os-threads.html).

### 3.2 Moving GC, Memory Allocation, Finalizers, and Custodians

Racket CS (the default VM since Racket 8.0) uses a copying/moving
generational garbage collector.

- **`malloc` modes**:
  - `'raw` uses the OS `malloc` (invisible to Racket's GC, never moved,
    must be explicitly freed).
  - `'atomic` / `'nonatomic` allocate GC-managed memory that **the GC
    may relocate at any collection**—unsafe to retain across foreign
    calls or async C threads.
  - `'atomic-interior` / `'interior` permit interior pointers and keep
    blocks immobile,
    though foreign code must **not** write into `'interior`
    (pointer-containing) memory from another place due to generational
    write barriers.
    See [Allocation and Finalization](https://docs.racket-lang.org/foreign/allocation.html).
- **Custodians + Finalizers**: `register-finalizer` runs on GC,
  which is non-deterministic,
  whereas `register-custodian-shutdown` (from `ffi/unsafe/custodian`)
  runs in atomic mode deterministically when the enclosing custodian
  shuts down or Racket exits.
  To get "first of GC or custodian shutdown" without double-free,
  Racket's docs prescribe registering a non-weak (`weak?` `#f`)
  custodian shutdown alongside a finalizer that checks an atomic
  already-freed flag and calls `unregister-custodian-shutdown`.
  See [Custodian Shutdown Registration](https://docs.racket-lang.org/foreign/custodians.html).

### 3.3 Event-Loop Integration (`evt`, `sync`, and Readiness Semaphores)

- **`unsafe-file-descriptor->semaphore` and `unsafe-socket->semaphore`**
  (`ffi/unsafe/port`): Return a **one-shot, edge-triggered** Racket
  semaphore that becomes ready for `sync` when the OS descriptor is
  ready for reading/writing (or when removed/closed).
  Crucially, on Windows a "file descriptor" here is a Win32 **`HANDLE`**
  and a socket is a **`SOCKET`**.
  Semaphores **must** be unregistered with `'remove` (or port closure)
  *before* the underlying fd or `HANDLE` is closed.
  See [Racket Foreign Ports](https://docs.racket-lang.org/foreign/ports.html#(def._((lib._ffi/unsafe/port..rkt)._unsafe-file-descriptor-.semaphore))).
- This makes a **pollable FD / Windows `HANDLE` readiness wakeup**
  completely native to Racket's `sync` event loop without needing
  callbacks from foreign OS threads.

### 3.4 Packaging Native Libraries (`raco pkg`)

- **`info.rkt` `copy-foreign-libs` and `install-platform`**: Copies
  native `.so`/`.dylib`/`.dll` artifacts during `raco setup` and fixes
  platform load paths (`@loader_path` / `$ORIGIN`).
  See [Racket Package Metadata (`info.rkt`)](https://docs.racket-lang.org/pkg/metadata.html).
- **Platform-specific binary dependencies**: Packages commonly separate
  pure-Racket wrappers from per-platform binary packages using `deps`
  with `#:platform` (matching `(system-type 'platform)` strings/regexps
  like `"x86_64-linux"`, `"x86_64-macosx"`, `"x86_64-win32"`).
  See [Racket Package Metadata (`info.rkt`)](https://docs.racket-lang.org/pkg/metadata.html).
- **Standalone executables (`raco exe` / `raco distribute`)**: Modules
  reference shared libraries via `define-runtime-path` (supporting the
  `'(so "libname" ...)` form) before passing the resolved path to
  `ffi-lib` so `raco distribute` bundles the native binary.
  See [Filesystem Runtime Paths](https://docs.racket-lang.org/reference/Filesystem.html#(form._((lib._racket/runtime-path..rkt)._define-runtime-path))).

---

## 4. .NET

### 4.1 P/Invoke, `SafeHandle`, and `NativeLibrary`

- **`[LibraryImport]` vs. `[DllImport]`**: Introduced in .NET 7,
  `[LibraryImport]` uses compile-time source generation instead of
  runtime IL marshaling stubs,
  improving startup performance and enabling full Native AOT and IL
  trimming compatibility.
  See [P/Invoke source generation](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke-source-generation)
  and [Native interoperability best practices](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/best-practices).
- **`[SuppressGCTransition]`**: Skips the cooperative-to-preemptive GC
  transition on P/Invoke,
  but is **only** valid for calls guaranteed to finish in under a
  microsecond with **no blocking, no reverse P/Invoke callbacks, no
  exceptions, and no locking**;
  violating those rules causes GC starvation, corruption, or crashes.
  See [SuppressGCTransitionAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.suppressgctransitionattribute).
- **`SafeHandle` lifetime safety**: Inheriting `SafeHandle` (which
  derives from `CriticalFinalizerObject`) ensures `ReleaseHandle()` is
  executed once in a non-interruptible region and **must not throw**.
  Internal reference counting (`DangerousAddRef` / `DangerousRelease`)
  prevents the GC from finalizing and closing a native handle while an
  in-flight P/Invoke or async operation is still using it.
  See [SafeHandle](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.safehandle).
- **`NativeLibrary`**: `NativeLibrary.Load`, `TryLoad`, and
  `SetDllImportResolver` allow programmatic shared-library resolution
  at runtime across OS naming conventions (`libfoo.so`, `libfoo.dylib`,
  `foo.dll`).
  See [Native library loading](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/native-library-loading).

### 4.2 GC Pinning and Callback Constraints

- **Buffer pinning**: .NET's compacting GC relocates managed heap
  objects.
  Native pointers to managed buffers require `fixed` (scoped stack
  pinning) or `GCHandle.Alloc(obj, GCHandleType.Pinned)` (long-lived
  pins should be minimized to avoid Small Object Heap fragmentation).
  Blittable types and `Span<T>` marshaling avoid unnecessary copies.
  See [Native interoperability best practices](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/best-practices).
- **Delegate callbacks vs. `[UnmanagedCallersOnly]`**:
  - `Marshal.GetFunctionPointerForDelegate` emits a stub that tracks GC
    relocation of the delegate object,
    so the delegate does **not** need `GCHandleType.Pinned`—only
    `GCHandleType.Normal` (or a live field) to prevent collection while
    C holds the pointer.
    See [GCHandle](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.gchandle).
  - `[UnmanagedCallersOnly]` (recommended in modern .NET) marks static
    methods callable via unmanaged function pointers (`delegate* unmanaged`)
    with **no GC delegate allocation** and blittable-only arguments.
    Unhandled managed exceptions escaping `[UnmanagedCallersOnly]`
    **fail-fast / crash the process**;
    callbacks must wrap bodies in `try`/`catch`.
    Using `CallConvSuppressGCTransition` on `[UnmanagedCallersOnly]`
    likewise forbids allocations, locks, or GC triggers inside the
    callback.
    See [UnmanagedCallersOnlyAttribute](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.unmanagedcallersonlyattribute).

### 4.3 Async and Event-Loop Integration

- **Windows waitable `HANDLE`s**: Wrap a Win32 Event/Semaphore `HANDLE`
  in `SafeWaitHandle` + `WaitHandle`,
  and integrate with the .NET ThreadPool without dedicating a blocked
  thread via `ThreadPool.RegisterWaitForSingleObject` (canceling via
  `RegisteredWaitHandle.Unregister`).
  See [ThreadPool.RegisterWaitForSingleObject](https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadpool.registerwaitforsingleobject)
  and [SafeWaitHandle](https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles.safewaithandle).
- **Windows overlapped I/O (`IOCP`)**: Bind `SafeHandle`s opened with
  `FILE_FLAG_OVERLAPPED` using `ThreadPoolBoundHandle.BindHandle` and
  `NativeOverlapped`,
  or wrap in `FileStream(..., isAsync: true)` / `PipeStream`.
  See [ThreadPoolBoundHandle](https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadpoolboundhandle)
  and [FileStream.IsAsync](https://learn.microsoft.com/en-us/dotnet/api/system.io.filestream.isasync).
- **POSIX signals and I/O**:
  - `PosixSignalRegistration.Create()` (.NET 6+) handles POSIX signals
    (`SIGINT`, `SIGTERM`, etc.).
    See [PosixSignalRegistration](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.posixsignalregistration).
  - Sockets wrapped in `SafeSocketHandle` / `Socket` use .NET's
    internal `SocketAsyncContext` (`epoll` on Linux, `kqueue` on
    macOS) and `poll()` (`Socket.Select`).
    Pipes and non-blocking `SafeFileHandle`s integrate with `FileStream`
    / `PipeStream` async operations.
    See [SafeSocketHandle](https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.safesockethandle)
    and [FileStream.IsAsync](https://learn.microsoft.com/en-us/dotnet/api/system.io.filestream.isasync).
  - **Key constraint**: .NET exposes **no public API** to register an
    arbitrary non-socket POSIX file descriptor (such as `eventfd`)
    directly onto the ThreadPool's internal `epoll`/`kqueue` reactor.
    POSIX readiness integration in pure managed .NET therefore works
    cleanest over a **`socketpair(AF_UNIX, SOCK_STREAM)`** (via
    `SafeSocketHandle` + `Socket.ReceiveAsync`),
    a **pipe** (`SafeFileHandle` / `AnonymousPipeClientStream`),
    or an `[UnmanagedCallersOnly]` wakeup signal posting to a
    `Channel<T>` / `TaskCompletionSource` / `SemaphoreSlim`.

### 4.4 Packaging: NuGet Native Assets and NativeAOT

- **NuGet `runtimes/{rid}/native/`**: Cross-platform NuGet packages
  bundle native binaries under `runtimes/<rid>/native/` using portable
  Runtime Identifiers (`win-x64`, `linux-x64`, `linux-musl-x64`,
  `osx-arm64`, etc.),
  automatically copying the matching binary to output and working with
  `NativeLibrary.SetDllImportResolver` when custom layout is needed.
  See [Native library loading](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/native-library-loading).
- **NativeAOT**: Default P/Invokes lazy-bind at runtime;
  `<DirectPInvoke>` + `<NativeLibrary>` + `<LinkerArg>` allow static
  linking when building NativeAOT binaries,
  assuming `[LibraryImport]` and blittable signatures are used.
  See [Native code interop with Native AOT](https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/interop).

---

## 5. Cross-Target C ABI Design Patterns

To serve Python, C++, Racket, and .NET from one shared library without
event-loop ownership conflicts, GC hazards, or ABI breakage,
design the C boundary around five rules:

1. **Pure C ABI (`extern "C"`) with versioned struct/ABI checks**:
   Export only C linkage functions and fixed-width POD types (`int32_t`,
   `uint64_t`, `size_t`, `const char *`).
   Catch all C++ exceptions inside the library (`try { ... } catch (...)`
   on every `extern "C"` entry point).
   Pair every C++ consumer with an optional header-only C++ RAII shim
   so C++ users get `unique_ptr`/exception ergonomics without C++ ABI
   coupling.
2. **Opaque handles with explicit destroy functions**:
   Represent stateful objects as incomplete structs (`typedef struct wf_ctx wf_ctx;`)
   with `wf_ctx_create(...)` and `wf_ctx_destroy(wf_ctx *)` (safe on
   `NULL`).
   This maps 1:1 to `PyCapsule`/`nb::capsule`/`ffi.gc`, C++
   `std::unique_ptr`, Racket `register-custodian-shutdown` +
   `register-finalizer`, and .NET `SafeHandle`.
3. **Structured, caller-agnostic error reporting**:
   Return an integer status code (`wf_status_t`) from every fallible
   function and provide either an out-parameter error handle
   (`wf_error **out_err` freed via `wf_error_free`) or a fixed-buffer
   / thread-local diagnostic getter.
   Never propagate exceptions or rely on CRT `errno` across DLL
   boundaries.
4. **Explicit memory and buffer ownership**:
   - Pass inbound strings/bytes as `(const char *ptr, size_t len)` and
     copy/consume synchronously during the call so moving GCs (Racket
     CS, .NET) do not need long-lived pins.
   - For outbound variable-length data, either let the caller supply a
     buffer (`buf, cap, *out_len`, two-call size query) or return a
     library-allocated handle/slice freed **exclusively** by an exported
     `wf_free` / `wf_buffer_release` function in the same shared
     library (preventing Windows CRT heap mismatches).
5. **Pull-queue event delivery + non-blocking readiness wakeup (never
   own the host loop)**:
   - **Never run a blocking `run_loop()` or invoke user data callbacks
     from internal library threads** during normal event delivery.
     Foreign-thread data callbacks force Python `PyGILState_Ensure`
     deadlock risks, Racket `#:async-apply` / atomic OS-thread
     restrictions, and .NET GC-transition / exception-safety hazards.
   - Instead, maintain an internal lock-free or mutex-guarded **event
     queue** drained synchronously on the host's own thread via a
     non-blocking `wf_poll_events(ctx, wf_event *out, size_t cap, size_t *out_n)`
     call (zero-allocation batch drain).
   - Provide **dual edge-triggered wakeup options** so every host can
     integrate cleanly with zero busy-waiting:
     - **OS readiness handle (`wf_get_wakeup_handle` / FD)**:
       Expose a readable Unix pipe / `AF_UNIX` `socketpair` FD on POSIX
       (works natively in Python `SelectorEventLoop.add_reader`,
       Racket `unsafe-file-descriptor->semaphore`, and .NET
       `SafeSocketHandle` / `PipeStream`) and a Win32 manual/auto-reset
       Event `HANDLE` (or loopback socket) on Windows (works natively in
       Racket `unsafe-file-descriptor->semaphore` and .NET
       `ThreadPool.RegisterWaitForSingleObject`).
     - **Lightweight wake-notify hook (`wf_set_wake_callback(void (*fn)(void *), void *ctx)`)**:
       Invoked *only* as an edge-triggered signal (no heap pointers,
       no complex arguments, no re-entrant calls back into the library
       from inside `fn`).
       This cleanly bridges Python's Windows `ProactorEventLoop` (where
       `add_reader` raises `NotImplementedError`, so a tiny C callback
       or `ctypes` bridge triggers `loop.call_soon_threadsafe`) and
       serves as a zero-FD option for .NET `[UnmanagedCallersOnly]`
       posting to a `SemaphoreSlim` / `Channel<T>` or C++ condition
       variables.

---

## Primary Sources Cited

- Python `ctypes`: https://docs.python.org/3/library/ctypes.html
- Python C-API Stability & Limited API: https://docs.python.org/3/c-api/stable.html
- Python C-API Initialization, Finalization, and Threads: https://docs.python.org/3/c-api/init.html
- Python C-API Capsules: https://docs.python.org/3/c-api/capsule.html
- Python `asyncio` Event Loop: https://docs.python.org/3/library/asyncio-eventloop.html
- Python `asyncio` Platform Support: https://docs.python.org/3/library/asyncio-platforms.html
- Python Packaging User Guide (Platform Tags): https://packaging.python.org/en/latest/specifications/platform-compatibility-tags/
- CFFI Overview / Using / Reference: https://cffi.readthedocs.io/en/latest/overview.html , https://cffi.readthedocs.io/en/latest/using.html , https://cffi.readthedocs.io/en/latest/ref.html
- `nanobind` Docs / ABI / Ownership / Threads / Benchmarks: https://nanobind.readthedocs.io/en/latest/ , https://nanobind.readthedocs.io/en/latest/abi.html , https://nanobind.readthedocs.io/en/latest/ownership.html , https://nanobind.readthedocs.io/en/latest/threads.html , https://nanobind.readthedocs.io/en/latest/benchmark.html
- `cibuildwheel` Options: https://cibuildwheel.pypa.io/en/stable/options/
- `auditwheel` Limitations: https://auditwheel.readthedocs.io/en/latest/limitations.html
- `delvewheel`: https://pypi.org/project/delvewheel/
- Fedora Packaging Guidelines (Bundled Libraries): https://docs.fedoraproject.org/en-US/packaging-guidelines/#bundling
- C++ Core Guidelines (`I.26`, `CPL.3`, `E.16`/`F.6`): https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines
- GCC `libstdc++` Dual ABI: https://gcc.gnu.org/onlinedocs/libstdc++/manual/using_dual_abi.html
- Microsoft Learn CRT Across DLL Boundaries: https://learn.microsoft.com/en-us/cpp/c-runtime-library/potential-errors-passing-crt-objects-across-dll-boundaries
- Racket FFI Function Types: https://docs.racket-lang.org/foreign/C_Types.html#(part._._Function_Types)
- Racket FFI Loading Foreign Libraries: https://docs.racket-lang.org/foreign/loading-libs.html
- Racket FFI Allocation & Finalization: https://docs.racket-lang.org/foreign/allocation.html
- Racket FFI Custodian Shutdown Registration: https://docs.racket-lang.org/foreign/custodians.html
- Racket FFI Ports (`unsafe-file-descriptor->semaphore`): https://docs.racket-lang.org/foreign/ports.html#(def._((lib._ffi/unsafe/port..rkt)._unsafe-file-descriptor-.semaphore))
- Racket FFI OS Threads: https://docs.racket-lang.org/foreign/os-threads.html
- Racket Package Metadata (`info.rkt`): https://docs.racket-lang.org/pkg/metadata.html
- Racket `define-runtime-path`: https://docs.racket-lang.org/reference/Filesystem.html#(form._((lib._racket/runtime-path..rkt)._define-runtime-path))
- .NET Native Interoperability Best Practices: https://learn.microsoft.com/en-us/dotnet/standard/native-interop/best-practices
- .NET P/Invoke Source Generation (`[LibraryImport]`): https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke-source-generation
- .NET Native Library Loading: https://learn.microsoft.com/en-us/dotnet/standard/native-interop/native-library-loading
- .NET `SafeHandle`: https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.safehandle
- .NET `GCHandle`: https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.gchandle
- .NET `UnmanagedCallersOnlyAttribute`: https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.unmanagedcallersonlyattribute
- .NET `SuppressGCTransitionAttribute`: https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.suppressgctransitionattribute
- .NET `ThreadPool.RegisterWaitForSingleObject`: https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadpool.registerwaitforsingleobject
- .NET `SafeWaitHandle`: https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.safehandles.safewaithandle
- .NET `ThreadPoolBoundHandle`: https://learn.microsoft.com/en-us/dotnet/api/system.threading.threadpoolboundhandle
- .NET `FileStream.IsAsync`: https://learn.microsoft.com/en-us/dotnet/api/system.io.filestream.isasync
- .NET `SafeSocketHandle`: https://learn.microsoft.com/en-us/dotnet/api/system.net.sockets.safesockethandle
- .NET `PosixSignalRegistration`: https://learn.microsoft.com/en-us/dotnet/api/system.runtime.interopservices.posixsignalregistration
- .NET NativeAOT Interop: https://learn.microsoft.com/en-us/dotnet/core/deploying/native-aot/interop
