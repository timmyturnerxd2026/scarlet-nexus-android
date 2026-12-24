# Candidate component register

Status values: **Current** = already integrated in the reference tree; **Evaluate** = research candidate only; **Not selected** = no source import or build integration approved.

| Component | Current/reference state | Candidate decision | Notes |
|---|---|---|---|
| Cranelift + iced-x86 | Current JIT under `jit/` | Baseline; retain for first prototype | Existing x86-64 to AArch64 path. Measure before replacing. |
| FEXCore | Not integrated | Evaluate | AArch64 x86-64 userspace emulation core; integration would require adapting runtime/OS interfaces, not swapping a JIT library. |
| Box64 DynaRec | Not integrated | Evaluate | Linux x86-64 userspace compatibility runtime with dynamic recompiler; its Linux ABI assumptions differ from this Win64 runtime. |
| DXVK Native 1.9.2b | Current under `gfx/dxvk/` | Baseline graphics path | Static-library integration and custom WSI are already present. |
| Upstream DXVK 3.2 | Not integrated | Evaluate | Must verify Native/Android build path, patches, Vulkan/WSI and D3D11 integration. A normal DXVK ZIP may contain binaries rather than source. |
| SDL3 3.2.12 | Current dependency | Retain provisionally | Android window, input and audio integration. |
| libadrenotools | Current dependency | Retain provisionally | Optional user-supplied Vulkan driver loading on supported Adreno devices. |
| liblinkernsbypass | Current dependency | Audit | Inspect exact purpose, platform constraints and security implications before carrying forward. |
| Android NDK/Bionic | Current platform | Required host platform | Native ARM64 build and Android system interfaces. |

## Selection rules

- Do not choose a CPU translator based on a single benchmark or popularity.
- Do not assume a Windows executable can run directly under Box64; Box64 primarily targets Linux ELF userspace and Linux ABI integration.
- FEXCore is a plausible CPU-emulation core candidate, but its host syscall, memory, signal and threading assumptions must be reconciled with Android and the Win64 runtime.
- Do not replace DXVK Native 1.9.2b with upstream DXVK 3.2 until the Android Native integration and patch set are understood.
- An Adreno-patched ZIP is useful as a reference only after its contents, provenance, license and source/binary status are identified.
- Pin all adopted dependencies to immutable revisions and preserve required license notices.

## Inputs to request later

1. Source archive or exact repository/tag for the user's DXVK 3.2 build, plus its README, patches and license files.
2. Winlator/Banerator diagnostic logs from a reproducible test, with personal paths/usernames redacted.
3. A permitted, unprotected test executable for the initial runtime smoke test.
4. Device CPU feature report and Vulkan capability report.
