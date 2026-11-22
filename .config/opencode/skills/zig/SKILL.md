---
name: zig
description: >-
  Working knowledge for Zig: how to structure and verify it, allocator and
  error-handling conventions, C/Win32 interop traps, diagnosing release-only
  crashes, and when Zig is the right tool. Use when writing, reviewing,
  debugging, or building Zig code, or when deciding whether Zig fits a task.
  Load zig-0-17 as well when the project targets Zig 0.17.x.
version: 1.1.0
license: MIT
tags:
  - zig
  - systems
  - c-interop
  - windows
  - build
---

# Working in Zig

Zig's standard library changes shape between minor versions, so the compiler and
the shipped std source are the spec - not memory, not older tutorials. This
skill is the durable part (how to think and verify); `zig-0-17` holds the
signatures that version actually accepts.

## Verify against the toolchain, not memory

- `zig env` prints `.lib_dir`. Read `std/*.zig` there. `grep "^pub fn" std/foo.zig`
  answers most API questions in seconds and cannot be out of date.
- `zig init` in a scratch directory prints the current canonical `build.zig` and
  `main.zig`. Copy the shape, delete what you do not use.
- Build in small increments. Zig errors are precise and point at the real
  mistake; a mismatch is almost never a compiler bug.

## Entry point

`pub fn main() !void`, `() void`, or one context parameter (`std.process.Init`,
or its `Minimal` for args and environ only). Take the smallest one that covers
the need - a Win32 tool that never touches std I/O takes none.

## Allocators are explicit, and that shapes the design

- Pass an allocator per call. Never hide one in a global.
- Arena for parse-then-copy: parse into an arena, copy the fields you keep into
  fixed arrays, drop the arena. The result has no lifetime to reason about.
- `std.heap.page_allocator` is fine for a short-lived tool;
  `std.testing.allocator` catches leaks in tests.
- When the maximum is a small constant, prefer a fixed array plus a length over
  a slice. Fewer failure paths, no cleanup, no dangling.

## Errors

- `try` at the boundary; `catch |err|` where you can say something useful.
- `errdefer` for partial cleanup: close what you opened before the failure point.
- No `catch unreachable` outside tests. If a C call cannot fail, assert its
  status and log it.
- A Windows GUI app has no stderr, so an error escaping `main` is invisible.
  Log it to a file and keep exit codes meaningful.

## Casts and C ABI types

- `@intCast`, `@floatFromInt`, `@ptrCast`, `@alignCast`, `@bitCast`. There are no
  implicit numeric conversions.
- C types: `extern struct`, `opaque {}` for handles, `callconv(.c)` for callbacks.
  On x86_64 Windows `.c` and `.winapi` are the same ABI, so they interoperate.
- C strings are sentinel pointers: `[*:0]const u16`, `[:0]const u8`.
  `utf8ToUtf16Le(buf, s)` returns the length; writing the terminator is yours.

## C interop

- Generate bindings with translate-c rather than hand-writing them. Hand-written
  bindings are a silent-corruption surface.
- If you do hand-declare, copy the parameter list verbatim, including trailing
  out-parameters. C has no overloading, so a missing argument is not a compile
  error: the callee reads garbage from a register or stack slot and writes
  through it. This manifested as a fault inside a system DLL, only in
  `-Drelease`, with no Zig-level diagnostic.
- Respect the return convention. Some APIs return an `HRESULT`-like `c_int`
  status where `0` is success (GDI+), others a `BOOL` where non-zero is success
  (Win32). Mixing them silently inverts every check.
- Split translation units when headers collide. Two headers that each translate
  cleanly can fail together: `d2d1.h` + `mfplay.h` in one unit produced 374
  errors by dragging in `strmif.h`/`ddraw.h`, while two modules compiled fine.
  Give an offending header its own `.h` and `addTranslateC`. `commdlg.h` does
  not translate at all under mingw (`prsht.h` implicit int); with
  `WIN32_LEAN_AND_MEAN` prefer the COM dialog (`IFileOpenDialog`).
- Use one typed helper for COM instead of repeating vtable paths:

```zig
inline fn vt(comptime T: type, p: anytype) *const T {
    return @ptrCast(@alignCast(p));
}
// vt(c.ID2D1FactoryVtbl, factory.lpVtbl).CreateHwndRenderTarget.?(...)
```

  Because a derived vtable starts with the base vtable, the same cast lets a
  base interface method run on a derived object:
  `vt(c.IWICBitmapSourceVtbl, frame.lpVtbl).GetSize.?(@ptrCast(frame), &w, &h)`.
  Slots are optional pointers, hence the `.?.`.
- Names come from the generated header, not the docs (`SetFontFamilyName`, not
  `SetFontFamily`). Check the translated `Vtbl` struct before writing calls: it
  also tells you whether the parent interface is nested (`Base`) or flattened.
- Anonymous C unions become `unnamed_N` fields; `D2D1_MATRIX_3X2_F` is
  `.unnamed_0 = .{ .m = .{ ... } }`. `LARGE_INTEGER` needs `.QuadPart`.
  `DEFINE_GUID` constants are safer copied into a `c.GUID` literal.
- `link_libc` on the translate-c step is about finding headers; it does not
  force libc into an exe whose module keeps `link_libc = false`.

## Release-only crash means undefined behaviour

Debug passes, `-Drelease` faults: assume UB - an out-of-range `@intCast`, an
index without safety, a read of `undefined`, an invalid float-to-int. The
fastest diagnostic is to switch the preferred optimize mode to `ReleaseSafe` and
rebuild: safety checks convert the UB into a panic with `file:line`. Do that
before reading any code.

## Build script

- One `addExecutable`, one module, and an explicit `linkSystemLibrary` per import
  library.
- Expose knobs as build options (`b.option(bool, "gui", ...)`) instead of editing
  the script between builds.
- translate-c output is cached: a 5 MB translated SDK header costs about half a
  minute once, then seconds per build.

## Verifying GUI work without eyes on the screen

- Give the app a headless render mode that runs the real layout and paint into a
  WIC bitmap (`--export-png` in a viewer). Same code path, no window, output you
  can open and compare. It is the only regression test a GPU/D2D UI usually gets.
- For live checks, `PrintWindow(hwnd, hdc, PW_RENDERFULLCONTENT)` captures D2D
  content even when the window is covered. Do not compute client-to-image
  offsets from the caption height; derive them by clicking a known element and
  looking at what changed.
- Drive input by posting `WM_LBUTTONDOWN` / `WM_MOUSEMOVE` / `WM_KEYDOWN` to the
  hwnd. `GetKeyState` does not see modifiers sent that way, so modifier-only
  shortcuts cannot be tested. Read the modifier from the message when the API
  carries it (`MK_CONTROL` in `WM_MOUSEWHEEL`) and add one modifier-free binding
  (e.g. `F6` for "next theme") that a test can send instead.
- Keep a timing log from entry to first frame, and measure cold start externally
  (process spawn to window visible). The internal marks miss process creation;
  the external timing misses layout breakdown.
- Kill every instance you start. A running GUI app holds its exe open and the
  next build install fails with `AccessDenied`.

## Windows traps (ignore if not targeting Win32)

- GUI subsystem means no console: `std.debug.print` goes nowhere. Write a
  timestamped log file; at boot it is the only post-mortem there is.
- A windows-subsystem exe without libc is just `pub fn main() void`; Zig exports
  `wWinMainCRTStartup` itself. `zig-0-17` has the build details.
- Install a panic handler in a GUI app:

```zig
pub const panic = std.debug.FullPanic(myPanic);
fn myPanic(msg: []const u8, addr: ?usize) noreturn {
    log.writef("PANIC: {s} {?x}", .{ msg, addr });
    _ = MessageBoxW(null, wide(msg), title, MB_ICONERROR);
    ExitProcess(3);
}
```

  Without it a Debug panic is silent: no stderr, no window.
- `WNDCLASSEXW.hCursor` must be a real `HCURSOR` from `LoadCursorW`; passing the
  `MAKEINTRESOURCE` id (`@ptrFromInt(32512)`) makes `RegisterClassExW` fail with
  ERROR_INVALID_PARAMETER (87).
- Measure render-target creation before choosing hardware. A hardware
  `CreateHwndRenderTarget` took ~120 ms on one machine while the software target
  took ~10 ms with identical text output. Startup-sensitive tools should default
  to software and offer a GPU opt-in.
- Keep `WS_VSCROLL` permanently visible with `SIF_DISABLENOSCROLL`; a scrollbar
  that appears and disappears changes the client width and can loop layout.
- Any drag interaction needs `SetCapture`, and `WM_CAPTURECHANGED` must reset the
  drag state; otherwise a release outside the window or an alt-tab leaves the
  app in a latched mode.
- A child HWND (video, embedded control) is clipped by the parent's client area,
  not by your content viewport, so it paints over toolbars. Give the child host
  a window region (`CreateRectRgn` + `SetWindowRgn`) equal to the visible
  intersection instead of resizing the child.
- Call `SetProcessDpiAwarenessContext(PER_MONITOR_AWARE_V2)` before reading any
  metric or creating any window, or you get silently virtualized coordinates
  and resampled bitmaps.
- `UpdateLayeredWindow` requires strictly premultiplied ARGB: every channel less
  than or equal to alpha. Composite translucent layers yourself, or clamp
  (`rgb = min(rgb, a)`) before blitting, or real desktops show bright fringes.
- `WM_TIMER` is ~15.6 ms granular and coalesced for unfocused processes (~30 ms
  observed). Never derive an animation duration from tick counts: read
  `GetTickCount64` and compute progress from elapsed time.
- Single instance is a named mutex plus `GetLastError() == ERROR_ALREADY_EXISTS`.
- A click-through overlay (`WS_EX_LAYERED | WS_EX_TRANSPARENT`) never receives
  the click, so "dismiss on any click" needs a `WH_MOUSE_LL` hook that always
  calls `CallNextHookEx` so the click still reaches the app underneath.

## When Zig is the right call

Good: single-window native tools, CLIs, anything where one dependency-free exe
matters, C-ABI-heavy Windows work (Win32, GDI+, WinHTTP, Direct2D), replacing a
C build with something that has bounds checking in development. A full markdown
viewer on Direct2D/DirectWrite/WIC/MF came out at ~7k lines and a ~640 KB exe
starting in ~40 ms; the cost is concentrated in device creation and font setup,
so measure those before optimizing anything else.

Bad: rich GUI frameworks, teams that cannot pin a compiler, projects that need a
mature async or HTTP ecosystem today.

Pin what you target: `minimum_zig_version` in `build.zig.zon`, the same number in
the README, and an explicit note in the code where a std API is newer than the
rest.

## Style

Mirror std: camelCase functions, snake_case for values, fields and enum members,
TitleCase types, four spaces, trailing commas, `std.mem.zeroes` for C structs.
Run `zig fmt`; it is not optional.

