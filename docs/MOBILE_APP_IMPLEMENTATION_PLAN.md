# Bonsai Mobile — Implementation Plan

**A fully local, sovereign AI chat app for Android & iOS (Flutter), running Bonsai / Ternary-Bonsai on-device via llama.cpp.**

> Audience: senior developer taking ownership of the build.
> Status: plan, no code yet. Product decisions marked **[DECIDE]** need a call from product/engineering before the phase that references them.
>
> Product goals (from project owner):
> 100% sovereignty — model runs locally, no internet access required at runtime; chat history; projects (akin to GPTs/Gems); image input; beautiful custom UI.

---

## 0. Context: what we are running, and the one hard constraint

### The models

The Bonsai family (this repo) ships GGUF weights in two low-bit families
(see `scripts/common.sh` for how the demo selects them):

| Family | Quant (GGUF file pattern) | Sizes | Vision | Notes |
|---|---|---|---|---|
| Bonsai (1-bit) | `*-Q1_0.gguf` | 27B / 8B / 4B / 1.7B | 27B only (mmproj ~0.9 GB) | ~1.125 bpw. 27B weights = 3.53 GiB |
| Ternary-Bonsai | `*-Q2_0.gguf` (group-128, **fork-only**) / `*-Q2_0_g64.gguf` (**mainline**) | 27B / 8B / 4B / 1.7B | 27B only | ~1.7 bpw; higher quality than 1-bit |

Model repos: [Bonsai 27B HF collection](https://huggingface.co/collections/prism-ml/bonsai-27b) ·
[Bonsai (1-bit)](https://huggingface.co/collections/prism-ml/bonsai) ·
[Ternary-Bonsai](https://huggingface.co/collections/prism-ml/ternary-bonsai)

Peak memory (from README, text-only, FP16 KV):

| Model | Weights | 4K ctx | 10K ctx |
|---|---|---|---|
| Bonsai-27B Q1_0 | 3.53 GiB | 4.8 GiB | 5.2 GiB |
| Ternary-Bonsai-27B Q2_0 | 6.66 GiB | 7.8 GiB | 8.1 GiB |
| Bonsai-8B | — | ~2.5 GB @ 8K | — |
| Bonsai-4B / 1.7B | well under 1 GiB | | |

The 27B models additionally support 262,144-token context, native OpenAI-style
tool calling, and separately-streamed thinking (`reasoning_content`) with a
budget knob — all relevant to the app's UX (see Phase 4/5).

### The hard constraint that drives every library choice

**Bonsai's quant formats only exist in very recent mainline
[`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) (or the
[`PrismML-Eng/llama.cpp`](https://github.com/PrismML-Eng/llama.cpp) fork, branch `prism`).**

Upstream merge status (README, kept current there — re-verify at kickoff):

| Format | Backend | Status | Reference |
|---|---|---|---|
| Q1_0 (1-bit) | CPU (incl. ARM NEON), Metal, CUDA, Vulkan | ✅ merged mainline | README "Upstream Status for Binary" |
| Q2_0_g64 (ternary) | CPU (ARM NEON + scalar) | ✅ merged | [ggml-org/llama.cpp#24448](https://github.com/ggml-org/llama.cpp/pull/24448) |
| Q2_0_g64 (ternary) | Metal | ✅ merged | [#25419](https://github.com/ggml-org/llama.cpp/pull/25419) |
| Q2_0_g64 (ternary) | Vulkan | ✅ merged | [#25430](https://github.com/ggml-org/llama.cpp/pull/25430) |
| Q2_0_g64 (ternary) | CUDA | 🔄 in review (irrelevant for mobile) | [#25707](https://github.com/ggml-org/llama.cpp/pull/25707) |
| Q2_0 group-128 (this demo's default files) | all | fork-only — **do not use on mobile** | README "Upstream Status for Ternary" |

Consequences:

1. **Use mainline llama.cpp, pinned to a commit we control.** No fork needed
   for mobile if we use `*-Q1_0.gguf` and `*-Q2_0_g64.gguf` files.
2. **Every SDK with its own inference engine is disqualified** (Cactus v1
   proprietary kernels, MLC, MediaPipe LLM Inference, ExecuTorch): they will
   never load Q1_0/Q2_0. Only real llama.cpp works.
3. Any Flutter binding we adopt **must let us bump its vendored llama.cpp**
   ⇒ we fork the binding (Phase 2).

---

## 1. Architecture overview

```
┌─────────────────────────────────────────────────────────┐
│ Flutter app (Dart)                                      │
│  UI: chat, projects, model manager, settings            │
│  State: riverpod        Persistence: drift (SQLite)     │
├─────────────────────────────────────────────────────────┤
│ bonsai_llama (our fork of fllama) — dart:ffi binding    │
│  chat API, token stream, chat template, GBNF, mtmd      │
│  runs inference on a native thread / background isolate │
├─────────────────────────────────────────────────────────┤
│ libllama + libmtmd (pinned mainline llama.cpp commit)   │
│  Android: CPU arm64-v8a (+dotprod +i8mm), opt. Vulkan   │
│  iOS: Metal (XCFramework)                               │
├─────────────────────────────────────────────────────────┤
│ GGUF models in app documents dir                        │
│  downloaded once (background_downloader) or             │
│  user-imported (file_picker) for hardline offline mode  │
└─────────────────────────────────────────────────────────┘
```

Repo layout (monorepo):

```
bonsai-mobile/
├── app/                    # Flutter application
├── packages/bonsai_llama/  # forked binding (fllama base), llama.cpp as git submodule
├── native/                 # build scripts: NDK cross-compile, XCFramework
└── docs/
```

---

## 2. Phase plan

Phases 1–3 are strictly sequential. 4/5/6 can partly parallelize across two
devs. Each phase has an explicit **exit criterion** — do not start the next
phase's risky work before the previous exit criterion is demonstrably met on
physical devices.

---

### Phase 0 — Decisions, targets, and ground truth (≈ 2–3 days)

Goal: eliminate the unknowns that would otherwise surface in Phase 6.

Tasks:

1. **Device matrix [DECIDE].** Proposal:
   - Tier A (broad): ≥4 GB RAM Android (arm64-v8a only, `minSdk 28`),
     iPhone XR/11 and up → ships **Bonsai-1.7B / 4B**, text-only.
   - Tier B (mid): ≥8 GB RAM → adds **8B** (text) and **Ternary-4B**.
   - Tier C (flagship): ≥12 GB Android / 8 GB iPhone (15 Pro+) →
     adds **Bonsai-27B Q1_0 + mmproj** (vision + thinking).
   - No x86_64, no 32-bit, no Android <28.
2. **Model/tier matrix [DECIDE].** Which family per tier (1-bit = faster,
   ternary = better quality — AGENTS.md "Behavior notes"). Recommend 1-bit as
   default on phones, ternary g64 as a per-device opt-in.
3. **Pin the llama.cpp commit.** Choose latest `ggml-org/llama.cpp` master
   that (a) contains Q1_0 + Q2_0_g64 ARM/Metal/Vulkan kernels, (b) passes the
   Phase 1 device smoke tests. Record the SHA in `native/LLAMA_CPP_COMMIT`.
   All native builds everywhere use exactly this SHA.
4. **Verify model access.** 27B HF repos are private until launch → in-app
   download of 27B needs either public repos or a bundled read-token strategy
   (unacceptable for prod). Confirm the public-launch timeline with PrismML;
   until then develop against 1.7B/4B/8B (public). See `download_models.sh`
   for exact repo ids and `allow_patterns`.
5. **Licensing review.** llama.cpp is MIT. fllama: verify license before
   forking (pub.dev / repo). Model weights: check each HF repo's license for
   redistribution rights — this decides whether we may **bundle** a model in
   the store binary vs. download-from-HF-only (Phase 3).
6. **Sovereignty posture [DECIDE].** Two Android build flavors:
   - `standard`: INTERNET permission, in-app downloader (network used only
     for model download; enforce with a repo-wide lint that no other code
     touches the network).
   - `airgap`: **no INTERNET permission at all** (OS-provable offline);
     models arrive via file import only. iOS has no manifest equivalent —
     document the network policy and keep all networking in one auditable
     module.

Exit criterion: signed-off device matrix, model matrix, pinned SHA,
licensing answers.

---

### Phase 1 — Native inference spike, no Flutter (≈ 1 week)

Goal: prove the pinned llama.cpp runs Bonsai on physical target devices, and
capture baseline performance numbers. **This de-risks everything else; do it
before writing any Dart.**

#### 1a. Android build

```bash
cmake -B build-android \
  -DCMAKE_TOOLCHAIN_FILE=$ANDROID_NDK/build/cmake/android.toolchain.cmake \
  -DANDROID_ABI=arm64-v8a \
  -DANDROID_PLATFORM=android-28 \
  -DCMAKE_BUILD_TYPE=Release \
  -DGGML_OPENMP=OFF -DLLAMA_CURL=OFF \
  -DCMAKE_C_FLAGS="-march=armv8.4a+dotprod+i8mm" \
  -DCMAKE_CXX_FLAGS="-march=armv8.4a+dotprod+i8mm"
cmake --build build-android -j
```

- `dotprod`/`i8mm` are what make low-bit matmuls fast on Snapdragon/Tensor/
  Exynos big cores. For pre-8.4a SoCs in Tier A, either build a second
  `armv8.2a+dotprod` variant or use llama.cpp's
  `GGML_CPU_ALL_VARIANTS`/runtime-dispatch option — evaluate both, pick one.
- Reference: llama.cpp Android docs (`docs/android.md`) and
  `examples/llama.android` in the llama.cpp tree.
- Smoke test without an app: push `llama-cli` + a 1.7B GGUF via adb to
  `/data/local/tmp`, run with 4 threads.

#### 1b. iOS build

- Use llama.cpp's `build-xcframework.sh` → one XCFramework (device +
  simulator), Metal enabled. Reference app: `examples/llama.swiftui`.
- Smoke test in a throwaway SwiftUI shell on iPhone 11 (Tier A floor) and an
  8 GB device (Tier C).

#### 1c. Benchmark & record

For every (device tier × model) cell, record into `docs/benchmarks-mobile.md`:
prefill t/s, decode t/s, peak RSS, load time (cold/warm mmap), battery/thermal
after 10 min sustained decode. llama.cpp's `llama-bench` tool works on-device
via adb. Mirror the format of this repo's `community-benchmarks/`.

Settings to use (rationale in AGENTS.md / `scripts/common.sh`):
threads = big-core count (4–6); `-c 2048–4096` explicit (never `-c 0`
auto-fit on mobile); mmap on (default), no mlock; CPU-only (`-ngl 0`) for the
baseline. Optionally run a Vulkan build variant on 2–3 Androids to size up
Phase 6's GPU option — expect driver flakiness on Adreno/Mali; treat results
as informational.

Exit criterion: Bonsai-4B Q1_0 streams tokens on the Tier A floor devices
(both OSes) at usable speed (target ≥8 t/s decode on a Pixel 6a-class device),
with numbers recorded. If this fails, stop and renegotiate the device/model
matrix — nothing downstream fixes physics.

---

### Phase 2 — `bonsai_llama`: the Flutter binding (fork of fllama) (≈ 1–2 weeks)

Goal: a reusable Flutter plugin exposing a clean async API over the pinned
llama.cpp, with the native builds from Phase 1 wired into Gradle/Xcode.

Base: fork [Telosnex/fllama](https://github.com/Telosnex/fllama)
([pub.dev](https://pub.dev/packages/fllama)) — chosen because it already has:
dart:ffi (not platform channels), vendored llama.cpp we can bump, OpenAI-style
chat API, tool calling, GBNF grammar support, and all-platform support incl.
web/WASM. Fallback if the fork fights us:
[llama_cpp_dart](https://pub.dev/packages/llama_cpp_dart) (lower level), or a
from-scratch ffigen binding over `llama.h` (most work, most control).

Tasks:

1. Fork → `packages/bonsai_llama`; replace vendored llama.cpp with a **git
   submodule pinned to the Phase 0 SHA**; port our Phase 1 CMake flags into
   the plugin's Android `externalNativeBuild` and iOS podspec/XCFramework.
2. **API surface** (keep small, app-driven):
   - `loadModel(path, {ctx, threads, ngl})` / `unloadModel()` — one model in
     memory at a time; loading a second implicitly frees the first.
   - `chat(messages, {params}) → Stream<Token>` where `Token` distinguishes
     `content` vs `reasoning` (Bonsai 27B streams thinking separately —
     llama.cpp's chat-template/reasoning handling does the split; verify the
     template from the GGUF metadata renders correctly via
     `llama_chat_apply_template`, compare against `llama-server` output from
     this repo as reference behavior).
   - `thinkingBudget` param (maps to the same mechanism as `--reasoning-budget`;
     surface Off/512/2048/8192/∞ like this repo's web UI).
   - `cancel()` — must abort decode within one batch; test hammering it.
   - `tokenCount(text)`, `embeddings(text)` (for Phase 7 RAG).
   - Grammar-constrained generation passthrough (GBNF) — used later for
     structured outputs in projects.
3. **Threading model:** inference on a dedicated native thread; stream tokens
   to Dart via `NativeCallable.listener` (or fllama's existing isolate
   mechanism if sound). UI isolate must never block; verify with DevTools
   frame timings while decoding.
4. **KV-cache/session reuse:** keep the context alive across turns in a
   conversation (llama.cpp reuses the KV prefix — this is what makes
   multi-turn fast; see AGENTS.md note about MLX lacking this). Expose
   `resetSession()`.
5. **Error surface:** OOM during load, corrupt/truncated GGUF, wrong-quant
   file (e.g. user imports a fork-only group-128 `Q2_0`) must produce typed
   Dart exceptions with actionable messages — this is a top support issue in
   every local-LLM app.
6. **Plugin CI:** GitHub Actions building Android AAR + iOS XCFramework at
   the pinned SHA, running the Dart unit tests, plus one on-device Firebase
   Test Lab / device-farm smoke job that loads 1.7B and generates 32 tokens.

Exit criterion: demo Flutter page (throwaway UI) streaming Bonsai-4B
chat on both OSes, with cancel, session reuse, and the reasoning/content
split working.

---

### Phase 3 — App skeleton: chat, history, model manager (≈ 2–3 weeks)

Goal: a usable, ugly-but-correct app. Beauty is Phase 8; correctness and
data model are here.

#### 3a. Persistence (drift)

[drift](https://pub.dev/packages/drift) (SQLite, reactive, typed). Schema v1:

```
projects(id, name, icon, system_prompt, default_model_id,
         thinking_budget, temperature, top_p, created_at, archived)
conversations(id, project_id?, title, model_id, created_at, updated_at)
messages(id, conversation_id, role, content, reasoning_content?,   -- separate!
         images?,          -- list of attachment ids (Phase 5)
         token_count, gen_stats?, created_at)
models(id, family, size, quant, file_path, bytes, sha256,
       source{downloaded|imported|bundled}, added_at)
settings(key, value)
attachments(id, message_id, kind{image|file}, path, thumb_path, bytes)
```

Rules: everything local; no analytics, no crash reporting that exfiltrates
content [DECIDE: even fully-local crash logs?]. Write a migration test from
day one (drift's schema test tooling).

#### 3b. Model manager

- **Download path** (`standard` flavor):
  [background_downloader](https://pub.dev/packages/background_downloader) —
  resumable, survives process death, background URL sessions on iOS. Download
  the exact files this repo's `download_models.sh` selects
  (`allow_patterns`): `*-Q1_0.gguf` / `*-Q2_0_g64.gguf` (+ `*mmproj*.gguf`
  for 27B). Verify SHA256 (from HF metadata) before marking usable.
- **Import path** (both flavors, only path in `airgap`):
  [file_picker](https://pub.dev/packages/file_picker) → copy/move into app
  storage; validate by reading the GGUF header + attempting a load; reject
  fork-only quants with a clear message.
- Storage: `getApplicationSupportDirectory()`; **iOS: mark model files
  excluded from iCloud backup** (`NSURLIsExcludedFromBackupKey`) or App Store
  review + user backups will hurt; Android: `filesDir`, and set
  `android:allowBackup` rules to exclude models.
- Device-tier gating: hide models the device can't run (RAM check via
  `ActivityManager.getMemoryInfo` / iOS `os_proc_available_memory`), with an
  "I know what I'm doing" override in settings.
- Free-space preflight before download; delete-model UI with size shown.

#### 3c. Chat screen (functional)

- UI kit [DECIDE, leaning:]
  [flutter_chat_ui v2 (Flyer)](https://github.com/flyerhq/flutter_chat_ui)
  as the message-list engine (high-performance list, composable builders,
  `flyer_chat_text_stream_message` for streaming) — we own all theming.
  Alternative if velocity matters more than control:
  [flutter_gen_ai_chat_ui](https://github.com/hooshyar/flutter_gen_ai_chat_ui)
  (LLM-shaped out of the box: streaming markdown, thinking indicator, LaTeX).
- Message rendering: `gpt_markdown` (tolerates half-finished mid-stream
  markdown; LaTeX) + `flutter_highlight` for code blocks. Do **not** build on
  discontinued `flutter_markdown`.
- Collapsible **thinking block** fed from the `reasoning` token stream, with
  the per-chat reasoning-effort picker (mirrors this repo's web UI:
  Off/Low 512/Med 2048/High 8192/Max).
- Conversation lifecycle: auto-title (ask the model, 8-word cap, after first
  exchange), regenerate, edit-and-resend, copy, share as text (share_plus),
  delete. Stop button always visible while decoding.
- State: [riverpod](https://pub.dev/packages/riverpod).

Exit criterion: install → download/import 4B → multi-turn chat with
history surviving restart, streaming at Phase 1 speeds, on both OSes.

---

### Phase 4 — Projects (GPTs/Gems) (≈ 1–1.5 weeks)

Goal: the differentiating organizational feature. Purely app-layer.

- Project = named preset: system prompt, model, thinking budget, sampling
  params, custom icon/color; conversations optionally live inside a project.
- **Prompt-cache warm start:** a project's system prompt is a stable prefix —
  llama.cpp's KV prefix reuse means it prefills once per session, then every
  new chat in that project starts hot (same mechanism AGENTS.md describes for
  MCP tool schemas being a "stable prompt prefix"). Implement: when the user
  enters a project, optionally pre-prefill the system prompt in the
  background so the first message feels instant.
- Starter templates (Writer, Coder, Translator…), project duplication/export
  (JSON, local file — no cloud).
- Attached documents on a project: **store now** (attachments table), inject
  small ones (< N tokens) directly into the system prompt; full RAG deferred
  to Phase 7.

Exit criterion: create/edit projects; chats inherit project config;
system-prompt warm start measurably reduces first-token latency in-project.

---

### Phase 5 — Vision / image input (≈ 1–2 weeks, Tier C first)

Goal: image input on 27B models via llama.cpp's multimodal `mtmd` library.

- Only the 27B models have vision (both families; mmproj ~0.9 GB — see
  AGENTS.md "The models"). UI must gray out image input for text-only models
  with an explanatory tooltip.
- Binding work in `bonsai_llama`: wrap `mtmd.h` (mtmd context from mmproj
  file; image → embeddings → decode). This is the newest llama.cpp API
  surface — expect churn; budget review of the API at our pinned SHA.
- **Image pipeline:** image_picker/camera → EXIF-rotate → downscale to a
  token cap (~1024 vision tokens ≈ 1 token per 32×32 px — copy the rationale
  and default from this repo's `bonsai_image_max_tokens` in
  `scripts/common.sh`; expose a "full detail (slower, better OCR)" toggle =
  the `BONSAI_IMAGE_MAX_TOKENS=0` equivalent).
- Cache the encoded image within a conversation (first-turn cost only —
  matches this repo's observed behavior: "prompt cache makes follow-up
  questions about the same image near-instant").
- Store attachment + generated thumbnail locally; render in bubbles.

Exit criterion: photo → question → correct answer on a Tier C Android and
an 8 GB iPhone; follow-up question about the same image is near-instant;
no OOM with 27B + mmproj loaded.

---

### Phase 6 — Memory, performance, stability hardening (≈ 2 weeks, overlaps 4–5)

Goal: survive real devices. This phase is measurements and guardrails, not
features.

- **iOS Jetsam:** apps get ~50–60 % of device RAM before the OS kills them.
  Add the `com.apple.developer.kernel.increased-memory-limit` entitlement;
  check `os_proc_available_memory()` before load; keep mmap on so weights are
  file-backed (evictable, Jetsam-friendlier than anonymous pages). Test
  backgrounding mid-generation, incoming calls, camera use while 27B loaded.
- **Android LMK:** `onTrimMemory` → proactively free KV/context when
  backgrounded [DECIDE: unload policy — immediately vs. after N minutes];
  foreground service with notification during long generations so the OS
  doesn't kill mid-answer; test on aggressive OEMs (Samsung, Xiaomi).
- **Context policy:** default `-c 4096` (27B KV = 64 KiB/token ⇒ 0.25 GiB at
  4K — README "Context Size"); when a conversation exceeds it, sliding-window
  + summarize-oldest [DECIDE: strategy]. Do not chase the 262k headline
  context on phones in v1.
- **Thermals/battery:** sustained-decode test (30 min) per tier; consider
  dropping thread count when `thermal_status` escalates (Android Thermal API /
  iOS `ProcessInfo.thermalState`).
- **Speed levers,** in order: smaller model > lower thinking budget > fewer
  ctx tokens. (Per AGENTS.md: on slow hardware, thinking tokens dominate
  perceived latency — default Tier A/B to a capped budget, not unlimited.)
- **Vulkan (Android) as an experiment flag** only: Q1_0/Q2_0_g64 Vulkan
  kernels are merged upstream, but Adreno/Mali driver quality varies wildly;
  ship CPU as default, collect opt-in local-only stats. Note the fork also
  has an OpenCL/Adreno path upstream — likely lacks Bonsai quants; ignore
  unless Phase 1 data says otherwise.
- Crash/ANR audit, cold-start time budget (< 2 s to UI; model loads lazily).

Exit criterion: 1-hour mixed-use soak on the floor device of each tier
without OOM-kill, ANR, or thermal shutdown; documented per-tier defaults.

---### Phase 7 — RAG for projects + voice (optional scope) (≈ 2 weeks) [DECIDE: v1 or v1.1]

- **Embeddings:** small GGUF embedding model through the same runtime
  (`bonsai_llama.embeddings`); chunking (~512 tokens, overlap) on document
  import.
- **Vector store:** [objectbox](https://pub.dev/packages/objectbox) (built-in
  HNSW vector search, pure local) — or sqlite-vec inside the existing drift
  DB to avoid a second store. Prototype both with 1k chunks; pick by speed
  and dependency weight.
- Retrieval: top-k into the prompt with source attribution in the UI.
- **Voice input:** whisper.cpp (same GGML family, offline) — e.g.
  `whisper_ggml` package or bind into our plugin; system TTS
  (`flutter_tts`) for read-aloud.

### Phase 8 — Beautiful UI & sovereignty polish (≈ 2–3 weeks, designer in loop from Phase 3)

- Full theming pass (Flyer v2 gives us total control), light/dark, dynamic
  type, haptics, hero transitions, empty states, onboarding that explains
  the sovereignty story ("your words never leave this device") and picks a
  model by detected device tier.
- **App lock:** [local_auth](https://pub.dev/packages/local_auth) biometric
  gate; optional SQLCipher for drift DB [DECIDE: encryption at rest vs.
  keep-it-simple with OS file-based encryption].
- Data controls: export-all (JSON/Markdown zip, local share sheet), wipe-all.
- Android `airgap` flavor final audit: `INTERNET` absent from merged
  manifest (CI check), all network code compiled out.
- Accessibility (TalkBack/VoiceOver on streaming messages — announce on
  completion, not per-token), i18n scaffolding.

### Phase 9 — Release engineering (≈ 1–2 weeks)

- **CI/CD:** GitHub Actions → Android AAB + iOS build (Fastlane); native
  libs built from the pinned SHA; store artifacts reproducibly.
- **Store packaging:**
  - Do **not** bundle multi-GB models. Play: base module ≤ 200 MB, asset
    packs cap at 4 GB install-time — the 27B (3.53 GiB) technically fits but
    first-launch download is the industry-standard pattern and keeps the
    binary a few MB. If we bundle a small default (1.7B, if license allows):
    Android → install-time asset pack, stored uncompressed
    (`androidResources { noCompress += "gguf" }`), copy once to filesDir
    (llama.cpp needs a real mmap-able path); iOS → bundle resource or
    On-Demand Resources.
  - App Store review notes: explain large downloads + fully-offline
    operation; test the increased-memory entitlement passes review.
- **Model update channel [DECIDE]:** how users get new/updated GGUFs
  post-launch (in-app catalog JSON fetched from HF vs. app-update-gated
  catalog). `airgap` flavor: import-only, no channel.
- Beta (Play internal track / TestFlight) across the full device matrix;
  goldens for the chat rendering; version the drift schema + GGUF
  compatibility in release checklists (a llama.cpp bump can change template
  behavior — keep a per-release model-regression prompt set and diff outputs).

---

## 3. Risk register (top 6)

| # | Risk | Likelihood | Mitigation |
|---|---|---|---|
| 1 | Phase 1 perf on Tier A floor devices is unusable | Med | It's Phase 1 for exactly this reason; renegotiate matrix (drop Tier A to 1.7B-only, raise minimums) before any app code exists |
| 2 | fllama fork fights us (build system, API drift) | Med | Timeboxed: 3 days into Phase 2, fall back to llama_cpp_dart or raw ffigen over `llama.h` — API surface in 2.2 is deliberately small |
| 3 | mtmd (vision) API churn at our pinned SHA | Med | Vision is its own phase; pin SHA per-release; the SwiftUI/Android examples + this repo's llama-server behavior are the reference implementations |
| 4 | iOS Jetsam kills with 27B | High on 6 GB devices | 27B is Tier C-only + entitlement + preflight `os_proc_available_memory` + mmap; 8B fallback offered automatically |
| 5 | 27B HF repos still private at our launch | Med | Confirm timeline in Phase 0; ship Tier A/B sizes first, 27B via app update |
| 6 | Fork-only `Q2_0` (group-128) files circulating confuse users (import fails) | High | Typed loader error naming the exact fix ("use the `_g64` file"); mirrors README's compatibility table |

## 4. Reference index

**This repo (ground truth for model behavior/tuning):**
`README.md` (model tables, memory tables, upstream-status tables, context-size
section) · `AGENTS.md` (hardware tuning, thinking-budget guidance, image-token
cap, behavior notes) · `scripts/common.sh` (quant patterns, ngl/image-token
heuristics) · `scripts/download_models.sh` (HF repo ids + `allow_patterns`) ·
`community-benchmarks/` (benchmark format to mirror) · whitepapers (3× PDF,
repo root).

**llama.cpp:** [ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp) —
`docs/android.md`, `examples/llama.android`, `examples/llama.swiftui`,
`build-xcframework.sh`, `tools/llama-bench`, `include/llama.h`,
`tools/mtmd/mtmd.h`. Ternary merge PRs:
[#24448 (CPU)](https://github.com/ggml-org/llama.cpp/pull/24448) ·
[#25419 (Metal)](https://github.com/ggml-org/llama.cpp/pull/25419) ·
[#25430 (Vulkan)](https://github.com/ggml-org/llama.cpp/pull/25430) ·
[#25707 (CUDA, in review)](https://github.com/ggml-org/llama.cpp/pull/25707).
Fork (not needed for mobile, reference only):
[PrismML-Eng/llama.cpp](https://github.com/PrismML-Eng/llama.cpp), branch
`prism`, release `prism-b9596-9fcaed7`.

**Models:** [Bonsai 27B collection](https://huggingface.co/collections/prism-ml/bonsai-27b) ·
[Bonsai (1-bit)](https://huggingface.co/collections/prism-ml/bonsai) ·
[Ternary-Bonsai](https://huggingface.co/collections/prism-ml/ternary-bonsai)
— per-size GGUF repos listed in README §Models.

**Flutter packages:**
[fllama](https://github.com/Telosnex/fllama) ([pub](https://pub.dev/packages/fllama)) ·
[llama_cpp_dart](https://pub.dev/packages/llama_cpp_dart) ·
[flutter_chat_ui v2](https://github.com/flyerhq/flutter_chat_ui) ·
[flutter_gen_ai_chat_ui](https://github.com/hooshyar/flutter_gen_ai_chat_ui) ·
[drift](https://pub.dev/packages/drift) ·
[background_downloader](https://pub.dev/packages/background_downloader) ·
[riverpod](https://pub.dev/packages/riverpod) ·
[file_picker](https://pub.dev/packages/file_picker) ·
[objectbox](https://pub.dev/packages/objectbox) ·
[local_auth](https://pub.dev/packages/local_auth) ·
gpt_markdown, flutter_highlight, share_plus, image_picker.

**Reference apps (study, don't fork):**
[Maid](https://github.com/Mobile-Artificial-Intelligence/maid) (MIT; UX for
local model management; note: current main is React Native/llama.rn, Flutter
code in history/forks) · PocketPal AI, ChatterUI (RN) ·
[Cactus](https://cactuscompute.com/docs/v1.7) (proprietary engine — watchlist
only; no Bonsai quant support).

## 5. Indicative timeline (1 senior + 1 mid dev, designer part-time from Phase 3)

| Phase | Duration | Cumulative |
|---|---|---|
| 0 Decisions | 2–3 d | w1 |
| 1 Native spike | 1 w | w2 |
| 2 Binding | 1–2 w | w4 |
| 3 App skeleton | 2–3 w | w7 |
| 4 Projects | 1–1.5 w | w8 |
| 5 Vision | 1–2 w | w9–10 (overlaps 6) |
| 6 Hardening | 2 w | w10 |
| 7 RAG/voice (optional) | 2 w | w12 |
| 8 UI polish | 2–3 w | w12–13 (designer parallel) |
| 9 Release | 1–2 w | **w13–14 to beta** |

Roughly: **~3 months to a public beta** with Phases 0–6 + 8 + 9; RAG/voice
as fast-follow.
