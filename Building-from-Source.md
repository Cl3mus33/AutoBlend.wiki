# Building from Source

AutoBlend has two shells sharing one patch engine:

- **`src/AutoBlend.Core`** (C#, .NET 9) — all scanning/patching logic, built on
  [Mutagen](https://github.com/Mutagen-Modding/Mutagen) and
  [niflysharp](https://github.com/Aetherinox/niflysharp).
- **`native/`** — the primary, actively-developed wxWidgets shell, calling into
  `AutoBlend.Core` through a [DNNE](https://github.com/dotnet/dnne)-exported
  `src/AutoBlend.NativeExport` assembly.
- **`src/AutoBlend.App`** — a WPF desktop shell, kept for platforms/workflows where the native
  build toolchain isn't convenient.

Both shells read and write the same `%APPDATA%\AutoBlend\settings.json`.

## Native shell (`native/`)

### Requirements

- Windows, Visual Studio 2022 (MSVC toolchain) or the standalone Build Tools
- [vcpkg](https://github.com/microsoft/vcpkg) (manifest mode — dependencies pull automatically)
- .NET 9 SDK (for the Mutagen/niflysharp-based patch backend)
- CMake 3.31+, Ninja

### Build

```bash
git clone https://github.com/Cl3mus33/AutoBlend.git
cd AutoBlend/native
cmake -B buildRelease -S . -G Ninja -DCMAKE_TOOLCHAIN_FILE=<path-to-vcpkg>/scripts/buildsystems/vcpkg.cmake -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build buildRelease
```

`src/AutoBlend.Core` and `src/AutoBlend.NativeExport` are built and published automatically as
part of this same CMake build (via DNNE) — no separate `dotnet build` step is needed. Unlike some
DNNE-based tools, this project passes settings/progress across the native boundary as plain JSON
rather than FlatBuffers: the whole patch pipeline is one coarse-grained call (`start_patch_run`,
polled via `get_progress`), so there's no FlatBuffers schema compiler dependency.

The built executable and its runtime dependencies (`AutoBlend_dotnetlib/`, a self-contained .NET
runtime) end up in `native/buildRelease/bin/`.

**Deploying as an MO2 tool from a dev build**: the executable must be copied into a mod folder MO2
already knows about — a plain, unregistered folder under `mods/` won't participate in MO2's virtual
filesystem merge, which `AutoBlend_dotnetlib` resolution depends on. See
`native/AutoBlend/src/main.cpp`'s `configureDotnetLibDirectory()` for exactly how that resolution
works.

### If you see `CS0579` duplicate-AssemblyInfo build errors

This usually means `src/AutoBlend.Core/obj|bin` and/or `src/AutoBlend.NativeExport/obj|bin` still
have stale build artifacts from a different build context (e.g. a separate test project that
referenced `AutoBlend.Core.csproj` directly). Delete those `obj`/`bin` folders and rebuild.

## WPF shell (`src/`)

```bash
cd src
dotnet build AutoBlend.sln
```

## Project layout

```
AutoBlend/
├─ src/
│  ├─ AutoBlend.Core/          # patch engine — scanning, NIF editing, plugin generation
│  ├─ AutoBlend.NativeExport/  # DNNE-exported bridge for the native shell
│  └─ AutoBlend.App/           # WPF shell
├─ native/
│  ├─ AutoBlend/                # wxWidgets GUI (C++)
│  └─ AutoBlendTexTools/        # small DirectXTex wrapper for in-process texture generation
├─ CHANGELOG.md
└─ README.md
```

## Contributing

Issues and pull requests are welcome at
[github.com/Cl3mus33/AutoBlend](https://github.com/Cl3mus33/AutoBlend). If you're adding a new
detection rule, setting, or shader-flag behavior, please include how you verified it against a real
mod/texture pack — this project leans heavily on empirical verification against real modlists
rather than assumptions, and PRs describing that verification are much easier to review.

## License

GPLv3 — see [LICENSE](https://github.com/Cl3mus33/AutoBlend/blob/master/LICENSE). `native/` is
derived from AutoSeasons, itself derived from PGPatcher, both GPLv3-licensed.
