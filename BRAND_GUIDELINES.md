# Raw Memory · GitHub Visual & Repository Standards

All repositories across the `rawmemory` organization, website (`rawmemory.app`), and community ecosystem share one cohesive **Warm Porcelain / Matte Obsidian** design system grounded in the real `Raw Memory.app` icons and workbench.

## 1. Core Positioning & Thesis

- **English**: `Your full context lives outside chat.`
- **简体中文**: `你的完整上下文，都在聊天框之外。`
- Emphasize both halves of the product: **capturing the fullest local context** (Watch voice, Mac clipboard, browser reads, focus, `.rmplugin` connectors & 11 AI tools) **and** making every agent remember it via local SQLite + user-owned Markdown.

## 2. Naming Convention

- Use lowercase `kebab-case` everywhere:
  - Core & Desktop App: `rawmemory/raw-memory`
  - Companion Apps & Skills: `rawmemory/record-for-agent`, `rawmemory/record-for-agent-skill`, `rawmemory/clip-for-agent`
  - Research Catalog: `rawmemory/awesome-personal-context`
  - Community Plugins (isolated outside core): `<author>/rawmemory-connector-<source>`

## 3. Visual System (Hero Banners, OG Cards & 1280×640 Social Previews)

- **Light Canvas (Warm Porcelain — Default for Website, OG & GitHub Light Mode)**:
  - Ground `#FDFDFB` · Mist `#F5F5F2` · Card `#FFFFFF` · Ink `#18181B` · Hairline `rgba(24,24,27,0.10)`
- **Dark Canvas (Matte Obsidian — GitHub Dark Mode via `<picture>`)**:
  - Ground `#141416` · Mist `#1B1C20` · Card `#1C1D22` · Ink `#F7F7F4` · Hairline `rgba(255,255,255,0.12)`
- **Typography & Craft**:
  - Display serif: `Aleo 300` (ZH: `PingFang SC Light 300`) · UI sans: `Host Grotesk` · Technical metadata: `Azeret Mono`
  - Subtle concentric superellipse optical contours, architectural `+` registration marks, chamfered status badges, and real macOS app icons (`icon-raw-memory.png`, `icon-record.png`, `icon-clip.png`) with soft contact shadows.
- **Role Status Dot** (inside chamfered top-right badge):
  - **Official Core / Org / App**: `#16A34A` (Signal Green)
  - **Official Voice Companion (`record-for-agent-skill`)**: `#E5422B` (Recording Red)
  - **Neutral Open Research (`awesome-personal-context`)**: `#10B981` (Emerald)
  - **Independent Community Plugin**: `#D97706` (Amber — clearly distinguishes unofficial isolated extensions while preserving family geometry)
- **Dimensions**:
  - README Hero Banner: `2400×780` (`1600×520@1.5×`, Light & Dark pair rendered via `<picture>`)
  - GitHub Social Preview: `1280×640` PNG (`< 1 MB`; stored in `assets/social-preview.png` & `rawmemory/.github/assets/social-previews/` and uploaded via Repo Settings → Social preview)
  - Website Open Graph Cards: `1800×945` (`1200×630@1.5×`, exact `1.91:1` OG ratio, Warm Porcelain Light)

## 4. Standard README Skeleton

1. Centered `<picture>` Light/Dark adaptive Hero Banner (`width="100%"`)
2. Centered Title + 1–2 line value proposition
3. Standardized flat badges (CI, License, Release/Entries, Website)
4. Single-line Quick Nav strip (`English · 简体中文 · Website · Releases · ...`)
5. Body content + real `Raw Memory.app` Workbench preview (for org/core) + compact **Raw Memory Ecosystem** footer table

Public repositories maintain `README.md` (English primary) + `README.zh-CN.md` (Chinese mirror).
