# Raw Memory

**Give your AI your real context — 100% local-first, evidence-gated, MIT open-source.**

> Website: **[rawmemory.app](https://rawmemory.app)** ([中文](https://rawmemory.app/zh/)) · MCP Server: **[rawmemory.app/mcp](https://rawmemory.app/mcp)** · Benchmarks: **[rawmemory.app/benchmarks](https://rawmemory.app/benchmarks)** · Compare: **[rawmemory.app/compare/](https://rawmemory.app/compare/)** · Core Beta: **[rawmemory.app/beta](https://rawmemory.app/beta)** · Contact: `hi@rawmemory.app`

---

### Quick Install (macOS 14+ Apple Silicon)

```bash
curl -fsSL https://rawmemory.app/install | bash
```

Installs the isolated Python 3.12 engine, `Raw Memory.app`, `Read for Agent` MV3 extension, companion clipboard archiver, local voice skill, and privacy-scrubbed `rawmemory-diagnostics` in ~2 minutes — zero cloud upload, zero built-in LLM API keys.

---

### Verified Local Benchmarks (100% Local CPU · Official `openai/gpt-4o` Judge · `$0` Ingestion)

| Benchmark | **Raw Memory (Local CPU · `$0` Cloud)** | Published Baselines | Latency / Tokens |
| :--- | :--- | :--- | ---: |
| **[LongMemEval-S E2E](https://rawmemory.app/benchmarks)** (ICLR 2025 · 500 QA) | **`89.6%` (`448/500`)** (`abstention` `100%`, `knowledge-update` `95.8%`) | Supermemory v4 `81.6%` · Zep/Graphiti `71.2%` · Full-Context GPT-4o `~60.6–64.0%` | **`-92.3%` tokens** |
| **[LoCoMo Curated E2E](https://rawmemory.app/benchmarks)** (ACL 2024 · 4-Cat) | **`76.9%`** (`gemini-2.5-flash`) / **`76.0%`** (`gpt-4o-mini`) · All-5 **`80.6%`** | Zep `75.1%` · Full-Context GPT-4o `72.9%` · Mem0g `68.4%` · Mem0 `66.9%` | **`-94.7%` tokens** |
| **Pure SQLite FTS5 Hybrid BM25+RRF** | **LongMemEval-S Sess R@5 `96.6%`** · R@10 `98.5%` | Zero GPU · Zero cloud vector DB · Zero embedding APIs | **`1.93 ms` p50** |
| **Reflexive Meta (RFC-0003)** | **Recall `100.0%` · Stale Leakage `0.0%`** · 5-Gen Anti-Echo PASS | Explicit L3 bi-temporal supersession chains | **`3.45 ms` p50** |

---

### Open-Source Repositories & Companion App

| Repository / App | License | Description |
| :--- | :---: | :--- |
| **[`rawmemory/context-instrumentality-project`](https://github.com/rawmemory/context-instrumentality-project)** | MIT | Flagship local-first personal raw data & memory engine (`L0–L4`, `1.93ms` SQLite Hybrid BM25+RRF, 7-tool Compact MCP, tiered AES-256-GCM Vault + Touch ID / Blind Fill, `Raw Memory.app`, `Read for Agent` MV3, benchmarks & `.rmplugin` SDK) |
| **[`rawmemory/record-for-agent-skill`](https://github.com/rawmemory/record-for-agent-skill)** | MIT | Zero-API local transcription (`SenseVoice-Small`) + dual-factor speaker diarization (`3D-Speaker` ONNX) Agent Skill for [Record for Agent](https://apps.apple.com/us/app/record-for-agent/id6831018336) |
| **[Record for Agent (App Store · Free · v1.1.3)](https://apps.apple.com/us/app/record-for-agent/id6831018336)** | Free App | Hands-free Apple Watch & iPhone voice recorder with native iCloud Drive / Google Drive / WebDAV sync & Watch-side AAC compression ([Guide](https://rawmemory.app/guides/apple-watch-ai-voice-recorder)) |

---

### Principles

- **Own your raw files**: immutable `L0` archive + plain SQLite & Markdown you own forever.
- **Evidence-gated memory**: every decision and memory cites verifiable raw evidence with `±1` Q&A context windows.
- **Privacy by architecture**: fail-closed `local_only` defaults, Touch ID gated AES-256-GCM Vault with origin-bound Blind Fill, and platform-neutral core with isolated community `.rmplugin` connectors.

欢迎中文开发者与核心用户加入！查看 **[中文官网](https://rawmemory.app/zh/)** · **[中文 README](https://github.com/rawmemory/context-instrumentality-project/blob/main/README.zh-CN.md)** · **[核心内测指南](https://rawmemory.app/beta)** · **[贡献指南](https://github.com/rawmemory/context-instrumentality-project/blob/main/CONTRIBUTING.md)**。
