---
name: zig-0-17
description: >-
  Verified API and build deltas for Zig 0.17.x, where @cImport, std.time clocks,
  `**` array repeat, std.fs file I/O and -Doptimize are all gone. Use when
  `zig version` reports 0.17, or when Zig code written for an earlier 0.x fails
  to compile. Each section is an old idiom and its replacement.
version: 1.1.0
license: MIT
tags:
  - zig
  - versioning
  - build
  - c-interop
  - migration
---

# Zig 0.17.x

Verified against 0.17.1 (November 2026). Every item here is something that
compiles on 0.13/0.14 and does not on 0.17 - or worse, compiles and behaves
differently.

## `@cImport` no longer exists

`error: invalid builtin function: '@cImport'`. `@cDefine` and `@cInclude` go into
a real header, which becomes a translate-c module.

```c
// src/win.h
#pragma once
#define WIN32_LEAN_AND_MEAN 1
#define UNICODE 1
#define _UNICODE 1
#define NOMINMAX 1
#include <windows.h>
#include <winhttp.h>
```

```zig
// build.zig
const win_c = b.addTranslateC(.{
    .root_source_file = b.path("src/win.h"),
    .target = target,
    .optimize = optimize,
    .link_libc = true,
});

const exe = b.addExecutable(.{
    .name = "app",
    .root_module = b.createModule(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
        .link_libc = true,
        .imports = &.{ .{ .name = "win", .module = win_c.createModule() } },
    }),
});
```

The generated module is **flat** - declarations sit at top level, with no `c`
namespace, so it is `const c = @import("win");`.

Cost: `windows.h` + `winhttp.h` produce ~72k lines / 5 MB and take ~30 s to
translate, once, then it is cached. A curated header is worth it if build time
matters.

## `main` receives `std.process.Init`

```zig
pub fn main(init: std.process.Init) !void {        // arena, gpa, io, environ_map, preopens
pub fn main(init: std.process.Init.Minimal) !void  // args + environ only
pub fn main() !void                                // still accepted
```

`init.args.toSlice(allocator)` returns `![]const [:0]const u8` (argv[0]
included). `Init.Minimal` is the right choice for a Win32 tool that wants args
without pulling in the Io runtime.

## `std.time` has no clocks

`std.time.zig` is constants only; `timestamp()` and friends are gone. Time comes
through the Io interface:

```zig
const ts = io.now(.real);          // std.Io.Timestamp
```

Without an `Io` instance (for example a GUI app whose main takes no parameter),
use the OS clock: `GetSystemTimeAsFileTime` on Windows, `FILETIME / 10_000_000 -
11_644_473_600` for Unix seconds.

## `std.ArrayList` is the unmanaged list

```zig
var list: std.ArrayList(u8) = .empty;
defer list.deinit(gpa);
try list.append(gpa, byte);
try list.appendSlice(gpa, bytes);
const owned = try list.toOwnedSlice(gpa);
```

The old `append(item)` / `deinit()` shape is `std.array_list.Managed(T)`.

`fromOwnedSlice` takes only the slice (the allocator is per call), and
`unusedCapacitySlice()` exposes spare capacity for a C fill:

```zig
var list = std.ArrayList([]const u8).fromOwnedSlice(slice);
try list.append(gpa, item);

try wide.ensureTotalCapacity(gpa, needed);
const n = std.unicode.utf8ToUtf16Le(wide.unusedCapacitySlice(), text) catch 0;
wide.items.len += n;
```

## Array repeat is `@splat`, not `**`

`[_]u32{0} ** 3` no longer parses, and neither does any spacing of it:

```
error: binary operator '*' has whitespace on one side, but not the other
```

Give the result type and repeat with `@splat`:

```zig
var zeroes: [9]u32 = @splat(0);
var matrix: [3][3]f32 = @splat(@splat(0));
```

`std.mem.zeroes([N]T)` still works for zeroed arrays.

## `std.fs` is a thin shell; file I/O needs `std.Io`

`std.fs` now re-exports `path` (plus deprecated aliases) and nothing else:
`std.fs.File` / `std.fs.Dir` are gone. The real types are `std.Io.File` /
`std.Io.Dir`, and every call wants an `std.Io` instance from `std.process.Init`
or a threaded loop.

A Windows GUI app whose `main` takes no parameter has no `Io`. Use the Win32
calls already linked (`CreateFileW`, `GetFileSizeEx`, `ReadFile`, `WriteFile`,
`GetFullPathNameW`, `GetTempPathW`) and keep `std.fs.path.join` /
`std.fs.path.isAbsolute`, which still exist.

## `std.fmt` has no `Z` variants

`std.fmt.bufPrintZ` and `std.fmt.allocPrintZ` are gone; `bufPrint` and
`allocPrint` remain. Write the terminator yourself:

```zig
const n = std.unicode.utf8ToUtf16Le(buf[0 .. buf.len - 1], text) catch 0;
buf[n] = 0;
```

## Trim helpers were renamed

`std.mem.trimLeft` -> `std.mem.trimStart`, `std.mem.trimRight` ->
`std.mem.trimEnd`. `std.mem.trim` is unchanged.

## Deflate, and hash APIs

`std.compress.flate.Compress` writes through an `std.Io.Writer`:

```zig
var aw = try std.Io.Writer.Allocating.initCapacity(gpa, capacity); // not init()
defer aw.deinit();
var window: [std.compress.flate.max_window_len]u8 = undefined;
var comp = try std.compress.flate.Compress.init(&aw.writer, &window, .zlib, .level_1);
try comp.writer.writeAll(bytes);
try comp.finish();
const compressed = aw.written();
```

`Allocating.init(alloc)` starts with a zero-length buffer, and `Compress.init`
asserts `output.buffer.len > 8`; in Debug that assert is `unreachable` and shows
up as a bare panic. Always `initCapacity`.

`std.hash.Adler32` is a one-field struct (`adler: u32 = 1`) with
`hash(bytes)` and `update(&state, bytes)`; it has no `init`/`final` pair like
`std.hash.Crc32`, which keeps `init`/`update`/`final`.

## Build options

`standardOptimizeOption(.{ .preferred_optimize_mode = .ReleaseSmall })` now
exposes a **boolean** `-Drelease`, not `-Doptimize`:

```powershell
zig build -Drelease -Dgui
```

`-Doptimize=ReleaseSmall` fails with `invalid option: "optimize"` and lists the
real options (`target`, `cpu`, `ofmt`, `dynamic-linker`, `release`, plus your
own). Without a preferred mode, `-Doptimize` still exists.

Subsystem members are lowercase: `exe.subsystem = .windows;` (`console`,
`windows`, `posix`, `native`, `efi_*`).

`Build` has no `b.args`: a run step cannot forward command-line arguments.
Hardcode the few it needs or expose them with `b.option`.

## Windows GUI subsystem without libc

With `exe.subsystem = .windows` and **`link_libc = false`**, Zig's own start code
exports `wWinMainCRTStartup` and calls `main`, so this is the whole entry point:

```zig
pub fn main() void { ... }   // no console, no CRT
```

Linking libc hands the process to the mingw CRT entry, which calls `WinMain`.
That path fights Zig's own start logic: `pub fn WinMain` is not exported, and
even exporting `WinMain` alongside `wWinMain` pulls in a `callMain` path that
demands a `main` symbol. Avoid the area entirely: keep the exe libc-free, use
`pub fn main() void`, and let Zig own the entry. `export fn` is required for any
other symbol the linker must see (`fn` alone is not exported).

The translate-c *step* still needs `.link_libc = true` to find `windows.h`; that
flag does not pull libc into the executable as long as the exe module keeps
`link_libc = false`. `b.addInstallDirectory` copies assets next to the exe.

A test module cannot import outside its own root: `@import("../welcome.zig")`
fails with "import of file outside module path". Add the file as an anonymous
import:

```zig
test_mod.addAnonymousImport("welcome", .{ .root_source_file = b.path("src/welcome.zig") });
```

## Keywords and diagnostics that bite

- `align` is a keyword, so `fn makeFormat(align: c_int)` fails with
  `expected type expression`. Name it `alignment`.
- `inline` is a keyword too. `const inline = @import(...)` and a struct field
  named `inline` both fail; use `inliner`, `content`, and so on.
- Keywords count as field names: a struct field `align: Align` is the same error
  as a parameter named `align`.
- `_ = param;` plus any real use of that parameter is
  `error: pointless discard of function parameter`.
- `var x: T = undefined;` that is never mutated is `never mutated, consider const`
  - an error, not a warning.

## translate-c naming reality

- Functions keep their real names: `CreateFileW`, `UpdateLayeredWindow`,
  `WinHttpOpen`.
- Structs are `struct_tagMSG` aliased as `MSG`, plus `WNDCLASSEXW`,
  `MONITORINFO`, `BLENDFUNCTION`, `BITMAPINFO`. They carry field defaults, so
  `std.mem.zeroes(c.MSG)` or `.{ .x = 1 }` both work.
- Pointers arrive as `[*c]T`, which is nullable - pass `null` directly.
  `callconv(.c)` on `WNDPROC` / `HOOKPROC` / `TIMERPROC`.
- Some SDK macros translate into `@compileError(...)`: `IDC_ARROW` dies inside
  `MAKEINTRESOURCE`/`__MINGW_NAME_AW`. Skip such handles or hardcode the value.
- Pseudo-handles break the type system: `c.HKEY_CURRENT_USER` is
  `(HKEY)0x80000001`, and the generated cast to `[*c]struct_HKEY__` demands
  alignment, so merely referencing it fails to compile. Declare that handful of
  functions yourself with `usize` handles:

```zig
const HKEY = usize;
const hkey_current_user: HKEY = 0x80000001;
extern "advapi32" fn RegCreateKeyExW(key: HKEY, sub_key: [*:0]const u16, /* ... */) callconv(.c) c_long;
```

The same alignment trap hits `MAKEINTRESOURCE` ids, because `@ptrFromInt(32512)`
must satisfy `HCURSOR`'s alignment. Redeclare the two or three APIs that take
them with a `usize` id (ABI-identical on every supported target):

```zig
extern "user32" fn LoadCursorW(instance: ?*anyopaque, name: usize) callconv(.c) c.HCURSOR;
const idc_arrow: usize = 32512;
```

- COM vtable slots are optional function pointers: `vt.Method.?(...)`.
  `lpVtbl` is `[*c]const T`, so `@ptrCast(@alignCast(ptr))` to `*const T`.
- Derived interfaces usually nest the parent vtable as `Base`, but mingw
  flattens some (DWrite's `IDWriteTextLayoutVtbl` has no `Base`). Read the
  generated struct rather than trusting the documentation's inheritance.
- Method names follow the header: mingw exposes `SetFontFamilyName` where MSDN
  documents `SetFontFamily`.
- Anonymous C unions become `unnamed_N` fields. `D2D1_MATRIX_3X2_F` is set with
  `.unnamed_0 = .{ .m = .{ .{ 1, 0 }, .{ 0, 1 }, .{ dx, dy } } }`, not `m11`.
- `LARGE_INTEGER` is a union: read `size.QuadPart`.
- `DEFINE_GUID` values are not reliably linkable; copy the 128-bit literal into a
  `c.GUID` constant and pass its address.

## Unchanged from earlier versions

`std.json.parseFromSlice(T, alloc, bytes, .{ .ignore_unknown_fields = true })`,
`std.fmt.bufPrint`, `std.mem.zeroes`, `std.unicode.utf8ToUtf16LeStringLiteral`
for compile-time wide literals, `utf8ToUtf16Le(buf, s) -> usize`,
`utf16LeToUtf8Alloc(alloc, slice)` for conversion back,
`wtf16LeToWtf8Alloc` for 16-bit paths and environment values,
`std.hash.Crc32.hash`.

## `zig init` still teaches the shape

It writes `build.zig`, `build.zig.zon` (with `minimum_zig_version` and
`fingerprint`), `src/main.zig` (already using the `Init` signature and the
unmanaged list) and `src/root.zig`. Run it in a scratch directory when unsure
how 0.17 spells something, then delete what the project does not use.
