<p align="center">
  <img src="assets/banner.svg" width="100%" alt="local-first AI: agents, voice, voxels">
</p>

I build AI that runs on the user's side, and agents that check their own work.

<p align="center">
  <img src="https://skillicons.dev/icons?i=rust,ts,svelte,tauri,kotlin,java,py,nodejs,threejs,sqlite,githubactions&perline=11" alt="Rust, TypeScript, Svelte, Tauri, Kotlin, Java, Python, Node.js, three.js, SQLite, GitHub Actions">
</p>

## Main project · [Axon](https://github.com/Evanscery/axon)

<img src="https://img.shields.io/github/last-commit/Evanscery/axon?style=flat-square&color=3a3450&label=last%20commit" alt="last commit"> <img src="https://img.shields.io/badge/Windows%20·%20Android-3a3450?style=flat-square" alt="Windows, Android"> <img src="https://img.shields.io/badge/Rust-~35k%20lines-3a3450?style=flat-square" alt="Rust ~35k lines"> <img src="https://img.shields.io/badge/tests-offline-3a3450?style=flat-square" alt="tests offline">

A personal assistant that decides for itself when something deserves a model's attention, then tells you what it concluded rather than what arrived. There is no backend: mail, calls and conversations move only between the device and the model endpoint the user picks, whether a cloud API, their own server, or llama.cpp running inside the app.

```mermaid
flowchart LR
  E["mail · ended call · event"] --> P["rule prefilter"]
  P --> J{"judge model<br/>p(wake condition)"}
  J -- "≥ immediate" --> R["LLM run"]
  J -- "≥ batch" --> B["batch"] --> R
  J -- "below batch" --> S[("stored · 0 tokens")]
  R --> U["brief to the user"]
  R -. "wake.watch · wake.at" .-> J
```

The model writes its own wake conditions. "Tell me the moment this sender replies" becomes a question the judge asks about every incoming event, so a cheap classifier runs constantly and the LLM runs only when the odds clear a threshold set by the user's attention level and daily token budget.

| Area | Implementation |
|---|---|
| Kernel | Rust + tokio, runs without a UI: an Android foreground service (`specialUse · microphone · phoneCall`) or a Windows tray process. Tauri 2 shell, Svelte 5 UI |
| Plugins | Every feature is one of 20 plugin crates that talk only through JSON bus events and MCP-shaped capability calls. A registry lists 94 capabilities and 28 topics; the kernel refuses to start a plugin that provides or emits anything not registered under its name, and CI rejects plugin-to-plugin dependencies |
| Models | Gateway for OpenAI-compatible, Anthropic and Gemini APIs with per-role fallback and a token ledger. In-process llama.cpp for on-device chat, tool calls, and judging from option probabilities |
| Self-evolution | Bounded user profile, skills in the agentskills format, and wake thresholds tuned arithmetically from the user's reactions. Each change is a logged proposal with its reason and evidence, and can be undone. Config is layered (defaults → preset → learned → user), so explicit settings always win |
| Calls | SIP over UDP with G.711/RTP (rsipstack). Voice is Soniox STT → LLM → Fish TTS, run as a Pipecat sidecar on desktop and as a native Rust engine on Android, routed through core-telecom |
| Mail | IMAP IDLE + SMTP with OAuth (XOAUTH2) |
| Sync | Serverless and end-to-end encrypted (Argon2id + XChaCha20-Poly1305) over a plain folder or WebDAV |
| Extensions | MCP client with OAuth 2.1, JavaScript plugins in QuickJS under memory and time limits, and outside coding agents over ACP |
| Languages | Project Fluent; one message set shared by kernel and UI, written natively in English, 中文 and 日本語 |
| Testing | `cargo test` touches no model, mail server or network. Stand-ins cover scripted models and judges, IMAP/SMTP and OAuth on loopback, a SIP registrar and phone speaking real SIP/RTP, and three kernels syncing through WebDAV. 178 Rust tests, pytest for the voice sidecar, Playwright on the built UI. CI ships a Windows installer and an Android APK |

<p align="center">
  <img src="assets/axon-setup.png" width="460" alt="Axon setup screen">
</p>

## [VoxelCraft](https://github.com/Evanscery/voxelcraft)

<img src="https://img.shields.io/github/last-commit/Evanscery/voxelcraft?style=flat-square&color=3a3450&label=last%20commit" alt="last commit"> <img src="https://img.shields.io/badge/TypeScript-~12k%20lines-3a3450?style=flat-square" alt="TypeScript ~12k lines"> <img src="https://img.shields.io/badge/NeoForge%201.21.1-Java%20mod-3a3450?style=flat-square" alt="NeoForge 1.21.1 Java mod">

Multi-agent voxel modeling driven by a DSL. Buildings are code: an agent writes a JavaScript script against a voxel DSL, looks at the rendered result, takes a critic's review, and revises.

```mermaid
flowchart LR
  B["builder agent<br/>writes DSL script"] --> X["sandbox<br/>run + checks"]
  X --> V["headless three.js<br/>4-view render"]
  V --> C["critic agent"]
  C -- "review" --> B
  V -- "finish" --> F["blueprint"]
  F --> M["in-game mod<br/>preview · build"]
  F --> J["judge agents<br/>bench scoring"]
```

- DSL: polygon footprints and walls, roof profiles, facades, halls on stilts, arches, buttresses, domes, water features, interiors, and siting on terrain scanned in game.
- Sandbox: each script runs in a child process (20 s, 1 GB heap, 400k blocks). Automatic checks flag floating blocks, ungrounded pillars, broken symmetry, unreachable rooms and fluid leaks before any model looks at the result.
- Loop control: the MCP server enforces iteration, failure and wall-clock budgets, and stagnation detection ends runs that stop improving.
- Agents: builder, critic and judges share one runtime interface; a new agent CLI is one file and one registry entry. Judges are fresh sessions that see only the finished renders and score against per-task rubrics.
- In game: a NeoForge 1.21.1 mod scans terrain, queues designs on a local bridge, shows the blueprint as a ghost, and places it with a builder machine that checks materials. Exports to litematic, schem, structure NBT and Structurize.

<table>
  <tr>
    <td><img src="assets/voxelcraft-temple.jpg" alt="Hillside temple on stilts, 168,525 blocks"></td>
    <td><img src="assets/voxelcraft-airship.jpg" alt="Airship moored over a ravine, 116,554 blocks"></td>
  </tr>
</table>

## Also

- [NKNote](https://github.com/Evanscery/NKNote): local-first, end-to-end encrypted diary with serverless sync (Rust + Tauri)
- [NovelAgent](https://github.com/Evanscery/NovelAgent): multi-agent system for creative writing
