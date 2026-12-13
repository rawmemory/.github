# Contributing to Raw Memory

Thank you for helping build local-first, evidence-gated personal memory for AI agents!

## Repository Map

- **[rawmemory/raw-memory](https://github.com/rawmemory/raw-memory)** — Core Python engine, native `Raw Memory.app` (SwiftUI), Web Workbench, `Read for Agent` browser extension, benchmarks, and `.rmplugin` SDK.
- **[rawmemory/awesome-personal-context](https://github.com/rawmemory/awesome-personal-context)** — Human-reviewed catalog of pure Personal Context systems (`data/catalog.json` + automated README/SVG generator).
- **[rawmemory/record-for-agent-skill](https://github.com/rawmemory/record-for-agent-skill)** — Offline transcription & speaker diarization Agent Skill.

## Core Principles for Contributions

1. **Local-First & Zero Cloud Lock-In**: Never introduce mandatory cloud relay services, telemetry, or hardcoded LLM API keys.
2. **Privacy & Neutrality**: Never commit real personal data, private file paths, credentials, or third-party messaging app integrations into core repositories. Platform-specific connectors belong in independent `.rmplugin` repositories.
3. **Verifiable Evidence**: Include tests and exact verification commands in every pull request.

## Pull Request Workflow

1. Fork the target repository and create a focused branch (`feat/...`, `fix/...`, `docs/...`).
2. Run the repository's local test & lint suite before opening a PR.
3. Keep diffs tightly scoped and update both `README.md` and `README.zh-CN.md` when changing user-facing docs.

## Security

Please report vulnerabilities privately — see [SECURITY.md](SECURITY.md).
