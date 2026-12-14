<p align="center">
  <a href="https://rawmemory.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rawmemory/.github/main/profile/banner-dark.png" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/rawmemory/.github/main/profile/banner-light.png" />
      <img src="https://raw.githubusercontent.com/rawmemory/.github/main/profile/banner.png" alt="Raw Memory — Your full context lives outside chat." width="100%" />
    </picture>
  </a>
</p>

<h1 align="center">Raw Memory</h1>

<p align="center">
  <strong>Your full context lives outside chat.</strong><br />
  Capture Watch voice, Mac clipboard, browser reads, focus, plugins &amp; 11 AI tools into local SQLite and Markdown — remembered by every agent.
</p>

<p align="center">
  <a href="https://rawmemory.app">Website</a> ·
  <a href="https://rawmemory.app/zh/">简体中文</a> ·
  <a href="https://github.com/rawmemory/raw-memory/blob/main/README.zh-CN.md">中文 README</a> ·
  <a href="https://github.com/rawmemory/raw-memory/releases">macOS App (.dmg)</a> ·
  <a href="https://rawmemory.app/mcp">CLI &amp; MCP</a> ·
  <a href="https://rawmemory.app/benchmarks">Benchmarks</a> ·
  <a href="https://github.com/rawmemory/awesome-personal-context">Awesome Catalog</a> ·
  <a href="https://x.com/BENZEMA_zzzzzz">X</a>
</p>

---

### Quick Start

**Option 1 · Ask your AI Agent (Recommended)** — paste into Claude Code, Cursor, Codex, Antigravity, or OpenCode:

```text
Install and initialize Raw Memory by following https://rawmemory.app/agent-install.md
(fallback: curl -fsSL https://rawmemory.app/install | bash). Run a safe initial sync,
connect the lightweight 47-token CLI skill (or Lite MCP), and ask me 2–3 quick
questions to build my first local memories.
```

**Option 2 · 1-Line Terminal (macOS 14+ Apple Silicon)**

```bash
curl -fsSL https://rawmemory.app/install | bash
```

Installs the local Python engine, **`Raw Memory.app`**, **`Read for Agent`** browser extension, **`Clip for Agent`** clipboard archiver, and local voice skill in ~2 minutes — zero cloud upload, zero built-in LLM API keys. ([Inspect runbook](https://rawmemory.app/agent-install.md) · [Beta guide &amp; downloads](https://rawmemory.app/beta))

---

### Raw Memory.app — Local Context Workbench

<p align="center">
  <a href="https://rawmemory.app/#workbench">
    <img src="https://raw.githubusercontent.com/rawmemory/.github/main/profile/workbench-preview.png" alt="Raw Memory.app — Local Context Workbench across Watch Voice, Mac Clipboard, Browser Read, Focus, Plugins &amp; 9+2 AI Chats" width="100%" />
  </a>
</p>

---

### Official Repositories &amp; Product Family

| Project | Role | License | What it does |
| :--- | :---: | :---: | :--- |
| **[rawmemory/raw-memory](https://github.com/rawmemory/raw-memory)** | Core + Desktop App | MIT | Flagship local-first personal memory engine (`L0–L4` SQLite FTS5 + Markdown Wiki Vault, `~47-token` CLI &amp; 7-Tool MCP, Touch ID Blind-Fill Vault), native **`Raw Memory.app`** (`native/RawMemoryApp`), **`Read for Agent`** MV3 extension, benchmarks &amp; `.rmplugin` SDK. |
| **[rawmemory/awesome-personal-context](https://github.com/rawmemory/awesome-personal-context)** | Open Research | CC0-1.0 | Strictly curated, human-reviewed catalog of 73+ pure Personal Context systems across the 4-stage closed loop (`Collect → Distill → Consume → Update`), with empirical consumption evidence, failure modes &amp; machine-readable JSON. |
| **[rawmemory/record-for-agent-skill](https://github.com/rawmemory/record-for-agent-skill)** | Official Skill | MIT | Zero-API offline transcription (`SenseVoice-Small`) and dual-factor speaker diarization (`3D-Speaker` ONNX + LLM context) Agent Skill for voice notes. |
| **[Record for Agent (iOS &amp; Watch)](https://apps.apple.com/us/app/record-for-agent/id6831018336)** | Companion App | Free | Hands-free Apple Watch &amp; iPhone voice recorder syncing compact `.m4a` audio to your own iCloud Drive, Google Drive, or WebDAV ([Guide](https://rawmemory.app/guides/apple-watch-ai-voice-recorder)). |
| **Clip for Agent (macOS)** | Companion App | Packaged | Lossless macOS clipboard archiver with PNG compaction &amp; Chromium source-URL anchors — bundled in [Raw Memory Releases](https://github.com/rawmemory/raw-memory/releases). |

> **Independent Community Connector Ecosystem** *(physically isolated to keep Raw Memory core 100% neutral)*:
> Browse community-maintained `.rmplugin` data connectors in [BENZEMA216/rawmemory-connectors](https://github.com/BENZEMA216/rawmemory-connectors) or subscribe via [BENZEMA216/rawmemory-connectors-registry](https://github.com/BENZEMA216/rawmemory-connectors-registry).

---

### Verified Local Benchmarks

100% local CPU retrieval · `$0` cloud ingestion · official `openai/gpt-4o` judge:

| Benchmark | Raw Memory (Local CPU) | Published Baselines | Delta / p50 |
| :--- | :--- | :--- | ---: |
| **[LongMemEval-S E2E](https://rawmemory.app/benchmarks)** (500 QA) | **89.6%** (`448/500`) · abstention `100%`, updates `95.8%` | Supermemory v4 `81.6%` · Zep `71.2%` · Full-Context GPT-4o `~60.6–64.0%` | **`-92.3%`** |
| **[LoCoMo Curated E2E](https://rawmemory.app/benchmarks)** (4-Cat) | **76.9%** (`gemini-2.5-flash`) · All-5 **80.6%** | Zep `75.1%` · Full-Context GPT-4o `72.9%` · Mem0g `68.4%` · Mem0 `66.9%` | **`-94.7%`** |
| **Pure SQLite FTS5 Hybrid BM25+RRF** | LongMemEval-S Sess R@5 **96.6%** · Stale Leakage **0.0%** | Zero GPU · Zero cloud vector DB · Zero embedding APIs | **`1.93ms`** |

> Full per-category breakdown, reproduction commands, and honest limitation disclosure (including LoCoMo multi-hop at `48.0%`): **[rawmemory.app/benchmarks](https://rawmemory.app/benchmarks)** · Contact: `hi@rawmemory.app`

---

### Principles

- **Own your raw files**: immutable `L0` archive plus plain SQLite and Markdown you keep forever.
- **Evidence-gated memory**: every recalled memory and decision links back to original `L0` evidence with `±1` turn windows.
- **Privacy by architecture**: fail-closed `local_only` defaults, Touch ID gated AES-256-GCM Vault with origin-bound Blind Fill, and isolated `.rmplugin` connectors.
