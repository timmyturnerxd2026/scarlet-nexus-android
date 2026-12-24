# Android Runtime Foundation

Status: scaffold only. No runtime replacement, third-party source import, or APK build is performed by this document.

## Goal

Prepare a generic Android ARM64 launcher/runtime architecture that can host user-selected, locally supplied Windows software where execution is authorized and technically supported. The initial milestone is a minimal launcher shell and diagnostic path, not a promise of broad Windows game compatibility.

## Layers

1. **Android launcher** — game profiles, document-tree access, executable selection, settings, lifecycle.
2. **Game profile/manifest** — executable path, working directory, arguments, environment, DLL search paths, graphics backend, input/audio configuration.
3. **Win64 runtime** — PE loader, guest address space, threads/TLS, exception handling, Windows API modules and DLL loading.
4. **CPU translation** — current Cranelift-based JIT as baseline; FEXCore and Box64 are research candidates, not drop-in replacements.
5. **Graphics** — DXVK Native currently integrated in the reference project; upstream DXVK 3.2 is a candidate requiring a Native/Android integration and compatibility audit.
6. **Host integration** — Android NDK/Bionic, Vulkan, SDL, audio, input, filesystem and controller support.
7. **Diagnostics** — structured startup log, loaded-module list, missing imports, JIT events, Vulkan device/capabilities, shader/pipeline events, CPU/GPU timings and crash report.

## Initial repository map

- `android/app/`: current Android application shell; contains game-specific launcher code that must be separated.
- `android/native/`: native Android entry and host integration.
- `runtime/src/`: current Win64 compatibility implementation; audit file-by-file before extracting.
- `jit/`: current Cranelift-based x86-64 to AArch64 JIT.
- `gfx/dxvk/`: current DXVK Native integration.
- `third_party/`: inventory and pinned-source policy for candidate external components. Do not place unreviewed binaries here.

## CPU translation decision

Keep the existing JIT as the baseline until a replacement is proven to integrate. Evaluate:
- instruction coverage required by target applications;
- ARM64 host requirements and CPU feature detection;
- Windows guest calling conventions and exception/unwind integration;
- memory model and atomic operations;
- signal/exception handling on Android/Bionic;
- code cache, block linking, invalidation and multithreading;
- build complexity, license and maintenance;
- measured CPU time and frame-time stability on the target phone.

FEXCore is a library/core intended for x86-64 userspace emulation on AArch64; it is not just a JIT backend. Box64 is a broader Linux x86-64 userspace compatibility layer with DynaRec. Neither can be swapped into the current runtime by replacing one source folder.

## Graphics decision

The reference project uses DXVK Native 1.9.2b, integrated as a static library through a custom WSI/platform layer. Upstream DXVK 3.2 is not assumed to be a drop-in replacement. Before adopting it, compare:
- Native vs regular DXVK build model;
- Android surface/WSI integration;
- Vulkan headers/loader and extension requirements;
- project-specific patches and shader generation;
- D3D11/DXGI interface compatibility;
- Adreno driver behavior and measured performance;
- license notices and source provenance.

Do not infer that a newer DXVK release is faster on every device or game. Benchmark identical scenes, resolution, driver, settings and frame pacing.

## First executable milestone

The first APK shell should:
- launch without Steam sign-in or title-specific ownership checks;
- let the user select a permitted local executable/folder;
- save a profile without copying or redistributing game data;
- validate that the selected file is a supported PE architecture;
- initialize the host and runtime in diagnostic/dry-run mode;
- produce a shareable log even when execution fails.

This milestone does not attempt to bypass SteamStub, DRM, entitlement checks or other software protections. A game-specific execution profile must not suppress or falsify those checks.

## Build strategy

Keep third-party sources pinned by immutable tag/commit and record:
- upstream repository and exact revision;
- license and required notices;
- local patches and their purpose;
- Android/ARM64 build options;
- ABI and minimum Android/API requirements;
- known incompatibilities.

Do not download floating `main` branches during release builds. Do not commit prebuilt game files, proprietary game DLLs, or unverified binary archives.

## Work sequence

1. Complete runtime/JIT/API source audit.
2. Complete third-party dependency and license audit.
3. Create a generic app shell and game-profile schema.
4. Add structured logging and PE inspection.
5. Integrate the existing runtime as the first baseline.
6. Establish a repeatable test program that is not protected by a third-party DRM mechanism.
7. Compare alternative CPU translators and DXVK versions independently.
8. Only then create game-specific compatibility profiles for software that can lawfully and technically run in this environment.
