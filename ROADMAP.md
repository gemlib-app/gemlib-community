# Gemlib Public Roadmap

This roadmap reflects planned areas of focus after the v1.0.0 release on macOS and Windows. Priorities adapt based on user feedback in GitHub Issues and Discussions.

## Shipped in v1.0.0

- Signed & notarized macOS universal app (~46 MB DMG) and code-signed Windows x64 / arm64 installers (Wails v3 + Go core)
- 20+ built-in resource types plus versioned Custom Resource Types
- Dual storage modes: Managed `.gblibrary` and in-place Linked Folders (NAS / external drives / existing folders)
- Cross-mode Collection Trees & multi-window drag-and-drop
- Byte-for-byte Obsidian vault import/export & Eagle `.library` importer
- Built-in stdio MCP server (`211` tools, zero open network ports), `gemlib` CLI, and Agent Skill (`SKILL.md`)
- Plugin System core (v1 Beta API) & portable `.gbpack` packages
- Web Clipper for Chrome
- 9-language desktop UI, user manual, and tutorial videos

## Next (1–3 Months)

- **Firefox Web Clipper** (AMO release)
- **Claude Desktop `.mcpb` one-click extension** & Official MCP Registry / Agent Skill directory integrations
- **Curated free `.gbpack` starter packs gallery** (CC0 icons, fonts, prompts, Agent Skills, `DESIGN.md` collections)
- **Agent activity log, dry-run preview & one-click undo** for local MCP operations
- **Additional importers** (Pinterest, Raindrop.io)
- **Plugin API v1 stabilization** (freezing the stable surface after real-world plugin feedback)

## Mid-Term (3–6 Months)

- **Safari Web Clipper** for macOS
- **Cross-resource bidirectional relation view** (inspect which notes reference an image, font, or code snippet)
- **On-device semantic search, visual similarity, OCR & auto-tagging** using native OS capabilities (zero external cloud API required)
- **Bring-your-own-key / Ollama local AI enrichment settings** (opt-in)
- **Cloud-drive safe sync helpers** for iCloud Drive / Dropbox placeholder handling

## Exploring (6–12 Months)

- Raycast extension for macOS
- Companion mobile read-only viewer evaluation (iOS / iPadOS)
- Community pack & custom resource type ecosystem

Have a workflow you want prioritized? Open a feature request in [Issues](https://github.com/gemlib-app/gemlib-community/issues) or upvote existing proposals.
