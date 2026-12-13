# Raw Memory · GitHub Visual & Repository Standards

All repositories across the `rawmemory` organization and community ecosystem follow one cohesive design and documentation system.

## 1. Naming Convention

- Use lowercase `kebab-case` everywhere:
  - Core & Desktop App: `rawmemory/raw-memory`
  - Companion Apps & Skills: `rawmemory/record-for-agent`, `rawmemory/record-for-agent-skill`, `rawmemory/clip-for-agent`
  - Research Catalog: `rawmemory/awesome-personal-context`
  - Community Plugins (isolated outside core): `<author>/rawmemory-connector-<source>`

## 2. Visual System (Hero Banners & 1280×640 Social Previews)

- **Canvas**: `#0A0B0D` with subtle 24px dot grid (`rgba(255,255,255,0.055)`)
- **Surface Cards**: `#12141A` with hairline border `rgba(255,255,255,0.085)`
- **Role Accent Strip** (top 3px bar + status pill):
  - **Official Core / App / Skill**: `#60A5FA` (Tech Blue)
  - **Neutral Open Research (`awesome-personal-context`)**: `#34D399` (Emerald)
  - **Independent Community Plugin**: `#F59E0B` (Amber — clearly distinguishes unofficial isolated extensions while preserving family geometry)
- **Dimensions**:
  - README Hero Banner: `2560×920` (2× Retina PNG)
  - GitHub Social Preview: `1280×640` PNG (under 1 MB; stored in `assets/social-previews/` and uploaded via repo Settings → Social preview)

## 3. Standard README Skeleton

1. Centered Hero Banner (`width="100%"`)
2. Centered Title + 1–2 line value proposition
3. Standardized flat badges (CI, License, Release/Entries, Website)
4. Single-line Quick Nav strip (`English · 简体中文 · Website · Releases · ...`)
5. Body content + compact **Raw Memory Ecosystem** footer table linking sibling repositories

Public repositories maintain `README.md` (English primary) + `README.zh-CN.md` (Chinese mirror).
