# PROJECT MEMORY — Android Win64 Runtime / Launcher

> **Purpose:** This is the durable handoff and project index for any assistant or developer continuing this work. Read this file first at the start of a new chat or work session. It records verified repository state, decisions, open questions, and the next safe steps. Update it whenever a meaningful decision, code change, test, or branch/PR state changes.
>
> **Last consolidated:** 2026-12-24  
> **Repository:** https://github.com/timmyturnerxd2026/scarlet-nexus-android  
> **Primary working branch:** `chatgpt/runtime-scaffold`  
> **Do not assume this document is exhaustive of every chat message.** It is the maintained project record; inspect the repository and current GitHub state before acting.

---

## 1. Project in one paragraph

The long-term goal is to develop an Android ARM64 launcher/runtime capable of running compatible, user-selected Windows x64 software from files the user supplies locally (a BYOG-style workflow). The current repository is a Scarlet Nexus Android compatibility port/fork with an existing clean-room Win64 runtime, a Cranelift-based x86-64 → ARM64 JIT, DXVK Native and SDL3. The plan is to understand and preserve the working baseline, separate title-specific launcher/importer/Steam logic from reusable runtime pieces, create a generic launcher/profile/diagnostics foundation, then evaluate CPU and graphics alternatives through controlled tests on the user's Snapdragon 870 / Adreno 650 phone. This is a staged engineering project, not a promise that arbitrary Windows games will work.

## 2. Working relationship and collaboration requirements

- The user is not a software developer and works mainly from an Android phone. Explain technical choices in plain Spanish, step by step, without assuming command-line or programming knowledge.
- The user contributes goals, observations, test results, archives and logs; the assistant should inspect actual source and evidence before proposing changes.
- Work incrementally. Avoid changing many subsystems at once; isolate variables so performance regressions and failures can be diagnosed.
- Do not silently rename the repository, restructure major directories, merge PRs, delete branches, replace core components, or alter the default branch. Ask first for consequential changes.
- Keep a clear record of what was changed, in which branch, in which commit, and what was deliberately left untouched.
- Do not claim a build, test, permission, integration or fix succeeded unless the corresponding tool/build/test result verifies it.
- Prefer GitHub as the durable source of truth so another assistant (including Claude) or a human developer can continue from the repository without relying on this chat account.
- At the start of a new session: read this file, inspect current branch/commit/PR/workflow state, then continue from the recorded next step. Do not rely on chat memory alone.

## 3. Repository identity and safety rails

- Original repository: `SolberLight/scarlet-nexus-android`.
- User's fork: `timmyturnerxd2026/scarlet-nexus-android`.
- Default branch: `main`.
- Fork is public; GitHub connector was authorized with read/write/admin access at the time of the work recorded here.
- Preserve upstream attribution and applicable licenses. The repository README identifies MIT licensing and credits upstream work; verify the current LICENSE and notices before redistribution.
- The user does not intend to redistribute commercial game files. Keep game assets, proprietary DLLs, game executables and other copyrighted payloads out of the APK and repository.
- A generic launcher can select and inspect local files and run software that is authorized and technically compatible. Do not implement DRM circumvention, SteamStub removal/neutralization, entitlement falsification, ownership-check bypasses, or execution of protected copies without authorization.
- Do not confuse a locally supplied game folder with permission to bypass its protections. Keep the generic launcher/runtime work separate from title-specific ownership and protection mechanisms.
- Do not make the fork private or create a replacement repository without explicit user approval. A GitHub fork generally cannot simply be switched to private; discuss options before changing repository strategy.

## 4. Git branches, PRs, CI and verified work

### 4.1 Default branch

- `main` has not been intentionally modified by the scaffold work described below.
- The current scaffold work is isolated in `chatgpt/runtime-scaffold`.
- Do not merge anything into `main` without explicit approval.

### 4.2 CI build branch and PR

- Branch: `chatgpt/ci-apk-build`.
- Draft PR #1: https://github.com/timmyturnerxd2026/scarlet-nexus-android/pull/1
- Title: “Add GitHub Actions build for Android APK”.
- Workflow file: `.github/workflows/build-apk.yml`.
- It runs `sh ./build.sh --lazy` on `ubuntu-24.04` and uploads `out/*.apk` as artifact `ScarletNexus-Android-Lazy-APK` for 14 days.
- Workflow triggers include push to its branch, pull requests targeting `main`, and manual dispatch.
- Last recorded workflow commit: `ee828140db01ec033abfad08b209ff63fbdfa6e3`.
- Successful run: https://github.com/timmyturnerxd2026/scarlet-nexus-android/actions/runs/51460455053
- Run ID: `51460455053`; job ID: `159024197876`.
- Artifact ID: `17716269830`; name: `ScarletNexus-Android-Lazy-APK`; recorded size about 4.96 MB.
- At the time recorded, artifact expiry was 2027-01-06 23:15 UTC. It may have expired since; verify GitHub before promising it is downloadable.
- PR #1 was still draft and unmerged at last check.
- The workflow is on its branch/PR, not necessarily on `main`.

### 4.3 Runtime scaffold branch

- Branch: `chatgpt/runtime-scaffold`.
- Branch base recorded as `f8a194027ff5724d912c386239b3dc1db804760a`.
- Branch URL: https://github.com/timmyturnerxd2026/scarlet-nexus-android/tree/chatgpt/runtime-scaffold
- This branch contains documentation scaffolding only so far. No runtime source was replaced, no third-party source archive was imported, and no APK was built from this branch.
- Files added:
  - `docs/architecture/RUNTIME_FOUNDATION.md` — initial layered architecture and work sequence.
  - `third_party/README.md` — dependency staging and provenance rules.
  - `third_party/COMPONENTS.md` — current components and research candidates.
- Recorded commits:
  - `15998056c33c246772959c83a21391cfc6e1319f` — architecture document.
  - `5a0f0c1ebea3a0578015a55aeabe159851cc98f3` — third-party README.
  - `e571c88a13901c8517246a90827556770e56a6c6` — component register.
- The scaffold branch was based on main, not on the CI branch. Do not assume the workflow from PR #1 exists in this branch.
- This master memory file is being added to this branch as the durable project handoff. The README should link to it.

## 5. Existing codebase: what is actually there

The current project is not a full Wine/Proton distribution. It implements a purpose-built Win64 compatibility runtime for the target port.

Known high-level areas:

- `android/app/`: Android Java application and launcher/importer UI. Contains title-specific code that must be separated before creating a generic launcher.
- `android/native/`: Android native entry point and host integration.
- `runtime/src/`: C-based Win64 compatibility implementation, including PE loading, guest memory, modules, threads/TLS and Windows API support. Exact API coverage still requires file-by-file audit.
- `jit/`: Rust JIT using Cranelift and iced-x86 for x86-64 guest code → ARM64 host code.
- `gfx/dxvk/`: current DXVK Native integration.
- SDL3: recorded version 3.2.12.
- libadrenotools: optional custom Adreno Vulkan driver loading.
- liblinkernsbypass: present in the reference dependency set; purpose and security implications need a careful audit before carrying it forward.
- Android NDK/Bionic: native ARM64 host environment.

Important files already inspected in prior work:

- `android/app/src/main/java/io/github/solberlight/scarletnexus/Launcher.java`
- `android/app/src/main/java/io/github/solberlight/scarletnexus/GameImporter.java`
- `android/app/src/main/java/io/github/solberlight/scarletnexus/GameActivity.java`
- `android/app/src/main/java/io/github/solberlight/scarletnexus/SteamOwnership.java`
- `android/native/android_main.c`
- `runtime/src/steam.c`
- `host/main.c`
- `runtime/src/core.c`
- `runtime/src/ue5_compat.c`
- `runtime/src/modules.c` and `modules_lazy.c`
- `runtime/src/w64.h`
- `gfx/hp_d3d11.cpp`
- build scripts: `build.sh`, `tools/fetch_deps.sh`, `tools/build_android_so.sh`, `tools/build_dxvk.sh`

Do not assume every file has been deeply audited. A full source/API/dependency audit remains open.

## 6. Title-specific logic that must be isolated, not blindly deleted

The current Scarlet Nexus launcher contains explicit game and Steam ownership assumptions:

- `Launcher.java` has a Steam QR sign-in flow, checks CPU features and files, hashes the PE `.text` section, and blocks unknown executable builds.
- `GameImporter.java` expects specific Scarlet Nexus executable and Unreal Engine PAK/UCAS/UTOC files.
- The recorded `KNOWN_TEXT_SHA256` is `12a42ebe20222096fd527cb2e46674021623d662f2eb2e63a7960d25ba88503f`, associated in code comments with Steam build 8358165 (2022-03-11).
- `GameActivity.java` checks the cached Steam ownership state and passes an owner app ID to native code.
- `android/native/android_main.c` accepts an owner argument.
- `runtime/src/steam.c` provides an offline stand-in for `steam_api64.dll`, gated by the owner app ID.
- `host/main.c` has a development-mode owner environment variable.
- The launcher uses Steam's `IPlayerService/GetOwnedGames` for App ID 775500. The Steam session/ownership implementation should be re-audited before any refactor.
- The README says ownership verification is cached for 30 days and the Steam sign-in token is not stored; verify implementation before repeating these as current facts.

For the generic foundation, the target is to separate reusable runtime/host/diagnostic components from title-specific UI, file lists, hashes, app IDs and ownership code. Do not bypass protection. A generic app should not silently inherit Scarlet Nexus's Steam checks or pretend those checks have been satisfied.

## 7. User device and performance test environment

- Main test phone: Motorola Edge 20 Pro.
- SoC: Qualcomm Snapdragon 870; GPU: Adreno 650.
- OS: crDroid Android 14; Magisk root.
- The user has experimented with Adreno drivers, GPU governors, resolution and refresh-rate tuning. The phone has no 3.5 mm headphone jack.
- The user often keeps the display at 48 Hz to reduce power/heat; lowering resolution can reduce heat but DPI/layout changes need care.
- A GPU utility the user called “Kunabase/Conaves” reportedly allows a GPU frequency range from about 150 MHz to a little over 683 MHz and was described as stable. Confirm exact app/values before relying on them.
- The user has access to an Infinix GT 20 Pro cooler and has considered additional phone cooling accessories.
- Testing priority is not just peak FPS: heat, sustained frame time, stability and repeatability matter.
- Never generalize Snapdragon 8 Gen 2 results in the upstream README to this Snapdragon 870 device. The user's hardware is materially different and the app's current minimum CPU feature gate may reject it.

## 8. CPU translation: current baseline and candidates

### Current baseline

- The repository's current x86-64 → ARM64 JIT uses Cranelift + iced-x86.
- Keep it as the baseline until alternatives are integrated and measured.
- The terms “dynamic recompiler” / “dynarec” and “JIT” overlap: a dynarec generally translates guest code into host code at runtime, so it is a form of JIT. Do not treat the labels as automatically separate engines.

### FEXCore

- FEXCore is an x86/x86-64 userspace emulation core for AArch64, with its own IR/recompiler and OS integration assumptions.
- It is not just a drop-in compiler backend for the current JIT.
- Integration would need to reconcile guest process/memory model, syscalls, signals/exceptions, threading, atomics, calling conventions and the existing Win64 runtime.
- Research candidate only; not imported.

### Box64

- Box64 is primarily a Linux x86-64 userspace compatibility layer, with DynaRec.
- It targets Linux ELF/userspace and Linux ABI integration; it does not directly replace a Windows PE/Win64 runtime.
- Research candidate only; not imported.

### Decision

Do not select a CPU translator based on popularity or a single benchmark. Compare using the same test executable, scene/workload, driver, resolution, settings and thermal conditions. Record CPU time, frame time, compilation overhead, memory use, stability and device temperature. Do not remove Cranelift until a replacement demonstrably integrates and performs better.

## 9. Graphics: DXVK and Adreno

- Current/reference integration: DXVK Native 1.9.2b, built as a static library through a custom Android WSI/platform integration.
- User reports that a DXVK 3.2 Adreno-600-patched build gave substantially better performance than an older version in Winlator/Banerator tests (the user estimated up to roughly 45% in one comparison). Treat this as a valuable user observation, not a verified apples-to-apples result for this repository.
- Upstream DXVK 3.2 is a candidate, not a drop-in replacement. Need to determine whether the user's ZIP contains source, patches, or only prebuilt binaries.
- Inspect archive contents, README, exact upstream origin/revision, license/notices, Android Native build path, WSI/surface handling, Vulkan headers/extensions, D3D11/DXGI interfaces and Adreno-specific patches before integrating.
- A ZIP containing `.dll`/`.so` binaries alone is not equivalent to a source tree and may not be safely reusable in this build.
- Do not assume the newest DXVK is faster on every game/device. Benchmark identical workloads with frame pacing and thermal data.
- User's Winlator/Banerator testing has included Turnip Z 2.0, Turnip Z 0.30, 8GNB9 patched, CemuMX 27 rev2/26.3 and Rutabaga/Game-Hope. User tends to prefer Turnip auto-tuner Sysmem/Gmem selection. These are contextual test observations, not repository dependencies.

## 10. Other runtime and compatibility observations

- User is interested in Proton with NT_SYNC (confirm exact component/version and Android compatibility before planning integration).
- FEX Disk Cache, Wrapper Use PCN Cache, Box64 Dyna Cache and Wine FastGL are configuration concepts the user has explored in Winlator. Do not assume all apply to this custom runtime.
- Mono JIT compiles .NET IL and is not a replacement for the x86-64 CPU translator.
- Graphics driver selection affects Vulkan/D3D translation and GPU behavior; CPU JIT choice is a separate axis. Test them independently.
- Existing game compatibility code includes Unreal Engine-specific accommodations. Determine which code is reusable vs title/engine-specific during the source audit.

## 11. User's local Scarlet Nexus version investigation

The user supplied timestamps and metadata from a local installation:

- `ScarletNexus/Binaries/Win64/ScarletNexus-Win64-Shipping.exe`: timestamp 2022-01-07T15:35:28Z.
- `ScarletNexus/Content/VersionInfo/RevisionData.txt`: timestamp 2022-01-07T15:35:44Z.
- Root `ScarletNexus.exe`: timestamp 2022-01-07T18:34:11Z.
- `RevisionData.txt` content:
  - `revision 210834(8846)`
  - `build 2022/01/08 00:35`
  - `URL 20211122_DLC3(20211122_DLC3)`
- Many Unreal Engine dependencies were dated 2021-11-24; Steamworks Steamv147, PhysX, Ogg/Vorbis, NvBlast and XAudio2 were present.
- This points to an early January 2022 build timestamp, but timestamps alone do not establish a commercial patch number or prove exactly which content/DLC is included.
- It appears earlier than the fork's recorded Steam build 8358165 (2022-03-11), but do not overstate this comparison without comparing actual executable/build metadata.
- The user was disappointed that a download page labelled a package “1.08” but the installed metadata looked older. Avoid asserting that a filename/site label equals the actual game build.
- If this issue returns, compare official metadata, file hashes, executable version resources and revision data. Do not direct the user to unauthorized/piracy sources.

## 12. Architecture target and first milestones

Intended conceptual flow:

Android launcher → profile manager → Win64 compatibility runtime → CPU translation + graphics/audio/input layers → Android ARM64 / Vulkan / Adreno.

A profile should eventually describe:
- executable path and working directory;
- arguments and environment variables;
- DLL search paths / overrides where supported;
- graphics backend and driver selection;
- input/controller mapping;
- audio configuration;
- resolution and performance options;
- per-profile logs and compatibility notes.

### Milestone 0 — documentation and audit (current)

- Preserve the working tree and map architecture.
- Complete source audit, dependency inventory and licensing/provenance audit.
- Inspect the user's DXVK 3.2 archive and Winlator/Banerator logs when supplied.
- Identify a legally authorized, unprotected Windows x64 test executable that does not rely on a third-party DRM mechanism.

### Milestone 1 — generic Android shell

- Basic app shell with no Scarlet Nexus-specific QR sign-in or game ownership UI.
- Let the user choose a local executable/folder using Android document access.
- Save a profile without copying game payloads into the APK.
- Show executable metadata and validate PE architecture.
- Provide a diagnostic/dry-run initialization path.
- Produce a shareable structured log even if the selected program cannot run.

### Milestone 2 — runtime integration baseline

- Identify reusable runtime modules and their API coverage.
- Integrate the existing runtime as baseline only after the audit.
- Add clear module/import errors and startup diagnostics.
- Keep game-specific code isolated behind explicit compatibility profiles.

### Milestone 3 — controlled benchmarks and alternatives

- Establish reproducible baseline tests on the Edge 20 Pro.
- Compare current JIT against FEXCore/other candidates only if integration feasibility is established.
- Compare current DXVK Native against the user's DXVK 3.2 source/patches only after audit.
- Change one variable at a time and log temperature/frame times.

### Milestone 4 — compatibility expansion

- Add profiles and support for more authorized, technically compatible software.
- Document known limitations rather than implying universal Windows compatibility.

## 13. Open audit and evidence checklist

Still needed; do not claim complete:

1. Full file-by-file audit of `runtime/src/`, including PE loader, memory, thread/TLS, exceptions, modules and Windows API exports.
2. JIT audit: supported x86-64 instructions, code cache, block invalidation, atomics, exception/unwind and multithreading behavior.
3. Android launcher/importer audit: document-tree permissions, storage access, profile persistence and separation of title-specific code.
4. Steam ownership code review to understand exact behavior; preserve protection boundaries.
5. Dependency audit: exact upstream source, pinned versions, license and build flags for Cranelift, iced-x86, DXVK Native, SDL3, libadrenotools and liblinkernsbypass.
6. Inspect the user's DXVK 3.2 ZIP and establish source vs binary, provenance and patches.
7. Review representative Winlator/Banerator logs with personal paths/usernames redacted.
8. Obtain device CPU feature and Vulkan capability reports.
9. Choose an authorized, unprotected test executable for smoke tests.
10. Check the current Android minimum SDK/CPU feature gate against Snapdragon 870. The README currently states Android 10+, Vulkan 1.1+ and an ARMv8.2-A feature set; this may exclude the user's device and must be checked before promising compatibility.

## 14. Next safe actions

Recommended order for the next work session:

1. Read this file and verify the current GitHub branch heads, PR #1 and workflow status.
2. Confirm `chatgpt/runtime-scaffold` is still the intended work branch; keep `main` untouched.
3. Audit `runtime/src/` in logical groups, starting with the PE loader/core and documenting actual capabilities and missing APIs.
4. Ask the user for the DXVK 3.2 archive and/or its exact source URL plus Winlator/Banerator logs when convenient; inspect before importing.
5. Continue with dependency/license audit.
6. Only after that, design the generic launcher shell and profile schema.

Do not begin by replacing Cranelift, upgrading DXVK, removing Steam logic, or compiling a new runtime APK. Those decisions depend on the audit and evidence.

## 15. How to maintain this file

Whenever work progresses, append or revise:
- date;
- branch and commit SHA;
- files changed;
- tests/builds actually run and their result;
- decisions made and their rationale;
- unresolved questions;
- exact next step.

Keep completed, in-progress and proposed work clearly distinguished. Update branch/PR/artifact links when their state changes. If another assistant takes over, tell it: **“Read PROJECT_MEMORY.md first; inspect the current branch and repository state before changing anything.”**

---

## Quick handoff prompt for a new assistant

We are continuing the Android ARM64 Win64 runtime/launcher project in this repository:
https://github.com/timmyturnerxd2026/scarlet-nexus-android

Read `PROJECT_MEMORY.md` first. The current work branch is expected to be `chatgpt/runtime-scaffold`; verify it before writing. Do not modify `main`, merge PR #1, or replace runtime components without my explicit approval. Explain in Spanish, work incrementally, inspect code and evidence before proposing changes, and update the project memory after meaningful work. The long-term goal is a generic BYOG-style Android launcher/runtime for authorized, compatible local Windows x64 software, built by separating reusable parts from this Scarlet Nexus-specific reference port. Keep DRM/ownership protections intact.
