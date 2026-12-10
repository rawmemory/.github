<p align="center">
  <a href="https://rawmemory.app">
    <img src="https://raw.githubusercontent.com/rawmemory/.github/main/profile/banner.png" alt="Raw Memory — One open local memory for every AI agent" width="100%" />
  </a>
</p>

<h1 align="center">Raw Memory</h1>

<p align="center">
  <strong>Give your AI your real context — 100% local-first, evidence-gated, MIT open-source.</strong><br />
  Keep your voice memos, clipboard, browser reads, and multi-agent sessions as plain files on your own drive.
</p>

<p align="center">
  <a href="https://rawmemory.app">Website</a> ·
  <a href="https://rawmemory.app/zh/">简体中文</a> ·
  <a href="https://github.com/rawmemory/context-instrumentality-project/blob/main/README.zh-CN.md">中文 README</a> ·
  <a href="https://rawmemory.app/mcp">CLI &amp; MCP</a> ·
  <a href="https://rawmemory.app/benchmarks">Benchmarks</a> ·
  <a href="https://rawmemory.app/compare/">Compare</a> ·
  <a href="https://rawmemory.app/research/">Research</a> ·
  <a href="https://rawmemory.app/beta">Beta</a> ·
  <a href="https://x.com/BENZEMA_zzzzzz">X</a>
</p>

---

### Quick Start

**Option 1 · Ask your AI Agent (Recommended)** — paste into Claude Code, Cursor, Codex, Antigravity, or OpenCode:

```text
Install and initialize Raw Memory by following https://rawmemory.app/agent-install.md (fallback: curl -fsSL https://rawmemory.app/install | bash). Run a safe initial sync, connect the lightweight 47-token CLI skill (or Lite MCP), and ask me 2–3 quick questions to build my first local memories.
```

**Option 2 · 1-Line Terminal (macOS 14+ Apple Silicon)**

```bash
curl -fsSL https://rawmemory.app/install | bash
```

Installs the local Python engine, `Raw Memory.app`, `Read for Agent` browser extension, clipboard archiver, and local voice skill in ~2 minutes — zero cloud upload, zero built-in LLM API keys. ([Inspect runbook](https://rawmemory.app/agent-install.md) · [Beta guide & downloads](https://rawmemory.app/beta))

---

### Repositories & Companion App

| Project | License | What it does |
| :--- | :---: | :--- |
| **[context-instrumentality-project](https://github.com/rawmemory/context-instrumentality-project)** | MIT | Flagship local-first personal memory engine: `L0–L4` SQLite + Markdown Wiki Vault, `~47-token` CLI & Lite/Compact MCP, Touch ID AES-256-GCM Blind-Fill Vault, `Raw Memory.app`, `Read for Agent`, benchmarks & `.rmplugin` SDK. |
| **[record-for-agent-skill](https://github.com/rawmemory/record-for-agent-skill)** | MIT | Zero-API local transcription (`SenseVoice-Small`) and speaker diarization (`3D-Speaker` ONNX) Agent Skill for voice notes. |
| **[Record for Agent (iOS & Watch)](https://apps.apple.com/us/app/record-for-agent/id6831018336)** | Free | Hands-free Apple Watch & iPhone voice recorder syncing 94% smaller `.m4a` audio to your own iCloud Drive, Google Drive, or WebDAV ([Guide](https://rawmemory.app/guides/apple-watch-ai-voice-recorder)). |

---

### Verified Local Benchmarks

100% local CPU retrieval · `$0` cloud ingestion · official `openai/gpt-4o` judge:

| Benchmark | Raw Memory (Local CPU) | Published Baselines | Efficiency |
| :--- | :--- | :--- | ---: |
| **[LongMemEval-S E2E](https://rawmemory.app/benchmarks)** (500 QA) | **89.6%** (`448/500`) · abstention `100%`, updates `95.8%` | Supermemory v4 `81.6%` · Zep `71.2%` · Full-Context GPT-4o `~60.6–64.0%` | **`-92.3%` tok** |
| **[LoCoMo Curated E2E](https://rawmemory.app/benchmarks)** (4-Cat) | **76.9%** (`gemini-2.5-flash`) · All-5 **80.6%** | Zep `75.1%` · Full-Context GPT-4o `72.9%` · Mem0g `68.4%` · Mem0 `66.9%` | **`-94.7%` tok** |
| **Pure SQLite FTS5 Hybrid BM25+RRF** | LongMemEval-S Sess R@5 **96.6%** · Stale Leakage **0.0%** | Zero GPU · Zero cloud vector DB · Zero embedding APIs | **`1.93 ms` p50** |

> Full per-category breakdown, reproduction commands, and honest limitation disclosure (including LoCoMo multi-hop at `48.0%`): **[rawmemory.app/benchmarks](https://rawmemory.app/benchmarks)** · Contact: `hi@rawmemory.app`

---

### Principles

- **Own your raw files**: immutable `L0` archive plus plain SQLite and Markdown you keep forever.
- **Evidence-gated memory**: every recalled memory and decision links back to original `L0` evidence with `±1` turn windows.
- **Privacy by architecture**: fail-closed `local_only` defaults, Touch ID gated AES-256-GCM Vault with origin-bound Blind Fill, and isolated `.rmplugin` connectors.
