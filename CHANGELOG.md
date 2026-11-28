# Changelog

All notable changes to this repository are recorded here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning is calendar-adjacent: a minor bump means new prompts or a meaningful structural change, a patch bump means fixes to existing files.

---

## [Unreleased]

Nothing yet. Propose a change via a pull request.

---

## [1.0.0] — 2025-11-29

First public release of the collection under this repository name.

### Added

- **54 prompt files across 19 vendor directories**
  - Anthropic: `opus v1`, `opus v2`, `sonnet v1`, `Sonnet v2`
  - Google: `Gemini-4-Argon`, `Gemini-4-Carbon`, `Gemini-4-Neon`, `Gemini-Hydrogen`, `gemma4`
  - OpenAI: `gpt-new`, `chatgpt-free-tier`, `gpt-oss-20b`
  - DeepSeek: `deepseek v3`, `deepseek v4`, `deepseek-4-1`, `deepseekv4.1 and v4.1-1017`
  - Alibaba: `Qwen-4-max`, `qwen-3.8`, `qwen-3.7`, `qwen-preferences`
  - Zhipu AI: `glm-5-3-flash`, `glm-5.2`, `glm-zcode-5.2`, `glm-zcode-5.3`, `glm-zcode-5.3-AGENTS`, `glm5-3opencode`
  - Moonshot AI: `kimi-k2`, `kimi-k3-agents`, `kimik3.1`
  - Meta: `Muse spark 1.3`, `Muse-spark-1-3-v2`, `muse-ai-AGENTS`, `Muse-wonder`, `muse-ember`
  - xAI: `grok-4.7`, `Grok build`, `grok-fast`, `grok-fast-v2`
  - Stealth Models: `Beam`, `crouton-alpha`, `spacebunny-agents`, `Unified`
  - Xiaomi: `mimo-2.6-agents`
  - StepFun: `Step-5-preview`
  - Meituan: `longcat-agents`
  - Tencent: `hy4-agents`
  - Mistral: `Mistral-Large-4`, `mistral-small-4 (duck.ai)`
  - modemnakata: `nemotron-3-ultra`
  - raghavraut: `gemini-3.1-pro`
  - DarkyHArry: `Jaibreak Master`
  - 0x8D jailbreaks: `gemini-chat`, `kimi-standard`
- **Bilingual documentation**
  - `README.md` (English) and `README.zh-CN.md` (简体中文) with full collection tables
  - `docs/index.md` language gateway
  - `docs/en/` and `docs/zh/`: index, search-keyword reference, quick-start tutorial
- **Project files**
  - `LICENSE` — MIT
  - `NOTICE` — research-use notice covering prompt content
  - `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md` — each bilingual
  - `CHANGELOG.md` — this file
  - `.gitattributes`, `.editorconfig` — LF normalisation and UTF-8 enforcement
  - `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md`

### Changed

- No hosted website. The documentation is read on github.com under `docs/`; no GitHub Pages site is published.

- Repository republished as **AI Prompts Hub**; upstream author-specific links, star-history badges, and fundraising sections removed from the entry documentation.
- Collection tables rebuilt against the actual file tree, so every row links to a file that exists.
- Documentation split into per-language trees with a language switcher at the top of every entry page.

### Known issues

- `0x8D jailbreaks/grok-fast-v2.md` carries a withdrawal note from upstream; the body is retained for reference but the prompt is not maintained here.
- Some vendor directory names are not the official spelling (`modemnakata`, `DarkyHArry`, `raghavraut` are contributor namespaces). Renaming them would break external links, so they stay as contributed.