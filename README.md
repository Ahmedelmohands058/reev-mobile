# REEV

<div align="center">
  <img src="assets/reev-wordmark.png" alt="REEV" width="240" />
</div>

**Status:** Active Development (Experimental / Pre-release) · **Source Availability:** Core repository is private during active development (available to reviewers on request) · **License:** [Apache-2.0](LICENSE) · **Maintainer:** [@Ahmedelmohands058](https://github.com/Ahmedelmohands058)

**REEV is a mobile-first local AI agent harness that runs an autonomous coding and tool-use runtime directly on Android devices—requiring no dedicated backend server while keeping LLM providers pluggable via your own API keys.**

> **Repository Notice:** This public repository hosts the project overview, architecture summary, and verified mobile previews for **REEV**. The full implementation repository (`Ahmedelmohands058/REEV`) remains **private** while active development and on-device benchmarking are underway; research/program reviewers can request read access via [GitHub Issues](../../issues).

---

## Why REEV?

Most mobile AI apps are thin chat clients tethered to remote agent servers. REEV moves the **agent harness**—the execution loop, SQLite session state, context compaction, tool orchestration, permissions, and local Linux runtime—onto the phone itself, while letting you connect any cloud or local model API:

- **Zero Server Hosting Cost:** The agent runtime (`@zcode/server` + `@zcode/cli`) runs locally inside the Android app on `127.0.0.1:3030`, with no remote orchestration backend required.
- **Bring Your Own Model / API Key:** Pluggable provider support for **Kimi (Moonshot)**, **Anthropic**, **OpenAI / OpenAI-compatible**, **Google AI Studio (REST & Live API)**, **DeepSeek**, **OpenRouter**, **Qwen**, **Z.ai / BigModel**, and custom endpoints.
- **Adaptive Provider Compatibility:** Automatically learns and strips unsupported request parameters (e.g., `enable_thinking`, `reasoning_effort`) per `(baseUrl, modelId)` on `400`/`422` rejections so third-party OpenAI-compatible models work reliably (`adaptive-invalid-param-fetch.ts`).
- **On-Device Execution Environment:** Embeds Node.js (`26.12.1` `arm64-v8a` runtime in `jniLibs`), a verified Debian `trixie` arm64 rootfs (`proot`), and a bionic local toolchain (`bash`, `git`, `busybox`) alongside `node:sqlite` persistence.
- **Mobile Memory & Lifecycle Engineering:** Built for constrained mobile RAM using two-pass lazy session hydration (`ZCODE_LAZY_HYDRATION`), idle process reaping, bounded resident session pools, and warm-boot pre-initialization (`ZCODE_MOBILE_WARM_BOOT`).

### Original Contributions vs. Upstream Foundation

- **Built in REEV (`@Ahmedelmohands058`):** The standalone Android/Capacitor shell (`packages/mobile`, `NodeRuntimeSupervisor`, `StorageAccessPlugin`, overlay-back bridge), automated staging of the on-device Node `26.12.1` runtime + bionic `bash`/`git` toolchain + embedded Debian `proot` rootfs (`scripts/build-mobile-runtime.mjs`, `scripts/build-mobile-toolchain.mjs`), mobile memory/startup engineering (two-pass lazy hydration, warm boot, bounded resident pool), Google AI Studio REST/Live adapters, and adaptive OpenAI-compatible parameter learning (`adaptive-invalid-param-fetch.ts`).
- **Inherited Upstream Foundation:** Built atop the open-source **ZCode** workspace (`@zcode/ui`, `@zcode/server`, `@zcode/cli` core runtime, RPC/WebSocket protocol, and plugin/MCP infrastructure), attributed under Apache-2.0 in [LICENSE](LICENSE) and the private repository's `NOTICE.md` / `THIRD-PARTY-NOTICES.md`.

### Architecture Overview

| Layer | Where It Runs | Responsibility |
| --- | --- | --- |
| **UI Shell** | Android WebView (Capacitor 8, `@zcode/mobile`) | Lifecycle management, `127.0.0.1:3030` host, isolated `127.0.0.2` preview origin |
| **Agent Harness & Server** | On-device Node.js (`NodeRuntimeSupervisor`) | HTTP/WebSocket server, `node:sqlite` session store, permissions, MCP, skills |
| **Execution Sandbox** | On-device bionic toolchain + Debian `proot` | Local file operations, shell commands, `git`, and developer tooling |
| **LLM Inference** | External / User-configured API | Pluggable model calls using user-supplied API keys (Kimi, OpenAI, Anthropic, Gemini, etc.) |

### Mobile Preview (430×800 Viewport Verification)

| Chat Workspace | Model Provider Settings | Active Agent Tool Execution |
| --- | --- | --- |
| ![REEV Chat Home](assets/01-chat-home.png) | ![REEV Model Settings](assets/05-settings-model.png) | ![REEV Conversation](assets/06-conversation-430.png) |

---

## Installation

> **Note:** Source builds require access to the private source repository (`Ahmedelmohands058/REEV`), which will be opened after the initial public release is ready. Reviewers can request temporary read access via [GitHub Issues](../../issues).

### Prerequisites

- **Git** and **Host Build Toolchain:** **Node.js `24.14.0`** (`>= 24.0.0`) and **pnpm `10.33.2`** (pinned in `mise.toml` for building the workspace on your host machine; inside the Android APK, REEV packages a separate prebuilt **Node.js `26.12.1`** `arm64-v8a` runtime)
- **Android Build Tools:** Android SDK (compileSdk `36`, minSdk `24`), JDK `17+` / Gradle `8.14.3` (for building the Android APK)
- **Host Utilities (for mobile asset staging):** `tar`, `xz`, and network access to fetch pinned Termux arm64 Node packages and the Debian arm64 rootfs (verified via SHA-256)

### Build & Install Steps (From Source Repository)

```bash
# 1. Clone (requires repository access while private) and bootstrap workspace
git clone https://github.com/Ahmedelmohands058/REEV.git
cd REEV
pnpm bootstrap

# 2. Stage mobile runtime (Node 26.12.1, Debian rootfs, web, server, CLI) and bionic toolchain
node scripts/build-mobile-runtime.mjs
node scripts/build-mobile-toolchain.mjs

# 3. Sync Capacitor and build/install the Android debug APK
pnpm --filter @zcode/mobile run cap:sync
pnpm --filter @zcode/mobile run android:debug
adb install -r packages/mobile/android/app/build/outputs/apk/debug/app-debug.apk
```

---

## Usage

### Running on Android

1. Launch **REEV** on your Android device (`minSdk 24`, `arm64-v8a`). On first launch, `NodeRuntimeSupervisor` boots the embedded Node server on `http://127.0.0.1:3030` and initializes the local Debian/bionic environment.
2. Open **Settings → Model Providers → Add Provider** (no mandatory cloud account login is required for local mobile mode).
3. Select a provider template (for example, **Kimi**, **OpenAI**, **Anthropic**, or **Google AI Studio (REST)**), paste your API key, choose a model ID, and start a session.

### Running Locally for Development (Web / CLI)

From a source checkout, you can also run and test the harness directly on your development machine:

```bash
# Start the local agent server (port 3030) and Web UI (port 5173)
pnpm dev:web

# Or run the Agent CLI directly from source
pnpm --filter @zcode/cli dev --help
```

---

## Evaluation & Benchmarks

REEV is under active engineering development. Inside the source repository, reproducible checks and mobile-specific suites run from the root:

```bash
# Typecheck, lint, and architecture boundary checks
pnpm typecheck
pnpm lint
pnpm run test:architecture

# Unit tests (excluding desktop E2E)
pnpm test

# Mobile-specific suites (toolchain staging, warm boot, adaptive provider params)
node --test scripts/mobile-toolchain-lib.test.mjs
pnpm exec vitest run packages/server/test/mobileWarmBoot.test.ts
pnpm --dir apps/zcode-cli --filter @zcode/adapters exec vitest run tests/adaptive-invalid-param-fetch.test.ts
```

### Documented Baseline & Implementation Status

Rather than reporting unverified benchmarks, current engineering measurements and status are tracked transparently:

- **Pre-local-toolchain SSH Baseline:** Measured on a physical test device (OPPO CPH2219, Android 13, power-saver enabled; `perf-local-exec-baseline.md`) — cold Termux SSH auth historically took ~26–35s and required manual `sshd` startup, motivating the move to the embedded bionic toolchain (`build-mobile-toolchain.mjs`) and embedded Debian rootfs.
- **Session Runtime v2 (Memory & Startup):** Two-pass lazy session hydration (`ZCODE_LAZY_HYDRATION`), mobile warm-boot pre-warming (`ZCODE_MOBILE_WARM_BOOT`), and bounded resident session pools (`target=2`, `highWater=4`, `idleTimeout=120s`) are implemented and covered by unit/integration tests; physical-device RSS and cold-vs-warm frame profiling protocols (`specs/runtime-v2-plan.md`) remain pending full device telemetry.
- **Adaptive Provider Params:** Verified by unit and model-execution integration tests (`specs/adaptive-provider-params.md`); no published academic paper is linked yet while the system is pre-release.

---

## Getting Help & Contributing

- **Reviewer Access, Questions & Bug Reports:** Open an issue on [GitHub Issues](../../issues).
- **Maintainer:** Ahmed El-Mohands ([@Ahmedelmohands058](https://github.com/Ahmedelmohands058)).
- **Contributing:** Once the main repository opens publicly (or after receiving collaborator access), fork from the active development branch (`perf/mobile-round-1`) and run `pnpm typecheck`, `pnpm lint`, and relevant unit tests before submitting a pull request.

---

## License

First-party code in REEV is licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE).

REEV builds upon the open-source ZCode workspace and CLI foundation and bundles third-party open-source packages and runtime components (detailed in `NOTICE.md` and `THIRD-PARTY-NOTICES.md` inside the source repository).
