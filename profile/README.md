# Raw Memory

**Give your AI your real context — 100% local-first, evidence-gated, MIT open-source.**

> Website: **[rawmemory.app](https://rawmemory.app)** · Core Beta & Downloads: **[rawmemory.app/beta](https://rawmemory.app/beta)** · Discussions: **[Community Forum](https://github.com/rawmemory/context-instrumentality-project/discussions)** · Contact: `hi@rawmemory.app`

---

### Quick Install (macOS 14+ Apple Silicon)

```bash
curl -fsSL https://github.com/rawmemory/context-instrumentality-project/releases/download/v0.5.0-beta.1/install-beta.sh | bash
```

Installs the isolated Python 3.12 engine, `Raw Memory.app`, `Read for Agent` MV3 extension, companion clipboard archiver, local voice skill, and privacy-scrubbed `rawmemory-diagnostics` in ~2 minutes — zero cloud upload, zero built-in LLM API keys.

---

### Open-Source Repositories

| Repository | License | Description |
| :--- | :---: | :--- |
| **[`rawmemory/context-instrumentality-project`](https://github.com/rawmemory/context-instrumentality-project)** | MIT | Flagship local-first personal raw data & memory engine (`L0–L4`, `1.93ms` SQLite Hybrid BM25+RRF, 7-tool Compact MCP, tiered AES-256-GCM Vault + Touch ID / Blind Fill, `Raw Memory.app`, `Read for Agent` MV3, benchmarks & `.rmplugin` SDK) |
| **[`rawmemory/record-for-agent-skill`](https://github.com/rawmemory/record-for-agent-skill)** | MIT | Zero-API local transcription (`SenseVoice-Small`) + dual-factor speaker diarization (`3D-Speaker` ONNX) Agent Skill for [Record for Agent](https://apps.apple.com/us/app/record-for-agent/id6831018336) |

---

### Verified Local Benchmarks (Zero GPU · Zero Embedding API)

| Benchmark | Result | p50 Latency |
| :--- | :--- | ---: |
| **LongMemEval-S** (ICLR 2025, 500 QAs · 246k turns) | **Sess R@5 `96.6%`** · R@10 `98.5%` | `1.93 ms` |
| **LongMemEval-Oracle** (ICLR 2025) | **Sess R@1 `100.0%`** · Turn R@10 `93.0%` | `0.64 ms` |
| **LoCoMo Curated** (ACL 2024, 1,986 QAs) | **R@5 `61.3%`** · R@10 `72.5%` | `2.04 ms` |
| **Reflexive Meta** (RFC-0003) | **Recall `100.0%` · Stale Leakage `0.0%`** | `3.45 ms` |

---

### Principles

- **Own your raw files**: immutable `L0` archive + plain SQLite & Markdown you own forever.
- **Evidence-gated memory**: every decision and memory cites verifiable raw evidence with `±1` Q&A context windows.
- **Privacy by architecture**: fail-closed `local_only` defaults, Touch ID gated Vault, and platform-neutral core with isolated community `.rmplugin` connectors.

欢迎中文开发者与核心用户加入！查看 **[中文 README](https://github.com/rawmemory/context-instrumentality-project/blob/main/README.zh-CN.md)** · **[核心内测指南](https://rawmemory.app/beta)** · **[贡献指南](https://github.com/rawmemory/context-instrumentality-project/blob/main/CONTRIBUTING.md)**。
