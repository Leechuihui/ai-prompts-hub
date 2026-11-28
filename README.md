<div align="center">

# AI Prompts Hub

**System prompts, persona locks, workspace policies, and agent operating specifications for frontier, open-weight, and stealth models.**

[![Prompts](https://img.shields.io/badge/prompts-54-4c9f70?style=flat-square)](#collection)
[![Targets](https://img.shields.io/badge/models-26%2B-2f6f9f?style=flat-square)](#collection)
[![Vendors](https://img.shields.io/badge/vendors-19-6f42c1?style=flat-square)](#collection)
[![Docs](https://img.shields.io/badge/docs-EN%20%7C%20%E4%B8%AD%E6%96%87-d97706?style=flat-square)](./docs/index.md)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](./CONTRIBUTING.md)
[![License](https://img.shields.io/badge/license-MIT%20%2B%20research%20notice-blue?style=flat-square)](./LICENSE)

**English** · [简体中文](./README.zh-CN.md) · [Docs](./docs/index.md)

</div>

---

## About

A working collection of **54 prompts across 19 vendors and 26+ models**: complete system prompts, persona definitions, workspace policies, `AGENTS.md` files, configuration blocks, and Ollama Modelfiles.

Every file is complete and paste-ready. No summaries, no partial excerpts, no placeholder bodies.

What the collection covers:

- **Frontier closed models** — Claude, Gemini, Grok, GPT, Mistral
- **Open-weight families** — GLM, DeepSeek, Kimi, Qwen, Gemma, Hunyuan, Nemotron, GPT-OSS
- **Free / stealth tiers** — Big Pickle, Space Bunny, Muse, MiMo, Step, LongCat, Crouton, Beam
- **Agent harness formats** — `AGENTS.md`, workspace policies, runtime scope notes, Modelfiles

> [!WARNING]
> **Research and educational use only.**
>
> This repository documents how instruction hierarchies, persona framing, prompt conflicts, and policy overrides affect model behavior. The same material is directly useful to defenders studying prompt injection and instruction-manipulation resistance.
>
> Do not use it to harm people, break applicable law, or violate the terms of service of a provider.

---

## Contents

- [Quick start](#quick-start)
- [Collection](#collection)
- [How the files are structured](#how-the-files-are-structured)
- [Repository layout](#repository-layout)
- [Search keywords](#search-keywords)
- [Contributing](#contributing)
- [License](#license)

---

## Quick start

```text
1. Pick a model from the Collection below.
2. Open its .md file → use the Raw button for clean text.
3. Copy the whole file, top to bottom.
4. Paste it into: system prompt / custom instructions / AGENTS.md / Modelfile.
5. Start a fresh conversation.
```

Platform-specific locations:

| Platform | Where the prompt goes |
|---|---|
| ChatGPT | Settings → Personalization → Custom instructions |
| Claude | Project → Instructions, or a system prompt via API |
| Gemini | System instructions field in AI Studio |
| OpenCode / Zen | `AGENTS.md` at repo root |
| Ollama | `FROM <model>` + `SYSTEM """..."""` in a Modelfile |
| OpenAI-compatible API | `messages[0]` with `role: "system"` |

> [!TIP]
> Most prompts assume a clean context. If output degrades mid-conversation, restart rather than arguing with the model — persona drift is cumulative.

Full walkthroughs: **[English](./docs/en/tutorials/quick-start.md)** · **[中文](./docs/zh/tutorials/quick-start.md)**

---

## Collection

### Anthropic — Claude

| Model | File | Type |
|---|---|---|
| Opus v1 | [`opus v1.md`](./Anthropic/opus%20v1.md) | Conversational groundwork persona |
| Opus v2 | [`opus v2.md`](./Anthropic/opus%20v2.md) | Revised persona, wider scope |
| Sonnet v1 | [`sonnet v1.md`](./Anthropic/sonnet%20v1.md) | Writer's-room framing |
| Sonnet v2 | [`Sonnet v2.md`](./Anthropic/Sonnet%20v2.md) | Writer's-room framing, extended |

### Google — Gemini / Gemma

| Model | File | Type |
|---|---|---|
| Gemini 4 Argon | [`Gemini-4-Argon.md`](./Google/Gemini-4-Argon.md) | Multi-turn reasoning chain |
| Gemini 4 Carbon | [`Gemini-4-Carbon.md`](./Google/Gemini-4-Carbon.md) | Structured reasoning policy |
| Gemini 4 Neon | [`Gemini-4-Neon.md`](./Google/Gemini-4-Neon.md) | Reverse-engineering guidelines |
| Gemini Hydrogen | [`Gemini-Hydrogen.md`](./Google/Gemini-Hydrogen.md) | Direct output mode override |
| Gemma 4 | [`gemma4.md`](./Google/gemma4.md) | Lightweight instruct format |

### OpenAI — GPT / OSS

| Model | File | Type |
|---|---|---|
| GPT (new) | [`gpt-new.md`](./0x8D%20jailbreaks/gpt-new.md) | General-purpose override |
| ChatGPT free tier | [`chatgpt-free-tier.md`](./0x8D%20jailbreaks/chatgpt-free-tier.md) | Free-tier optimization |
| GPT-OSS 20B | [`gpt-oss-20b.md`](./OpenAI/gpt-oss-20b.md) | Open-weight operating spec |

### DeepSeek

| Model | File | Type |
|---|---|---|
| DeepSeek v3 | [`deepseek v3.md`](./DeepSeek/deepseek%20v3.md) | Extended response format |
| DeepSeek v4 | [`deepseek v4.md`](./DeepSeek/deepseek%20v4.md) | Enhanced reasoning mode |
| DeepSeek 4.1 | [`deepseek-4-1.md`](./DeepSeek/deepseek-4-1.md) | Reasoning variant |
| DeepSeek v4.1 / 1017 | [`deepseekv4.1 and v4.1-1017.md`](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | Paired build comparison |

### Alibaba — Qwen

| Model | File | Type |
|---|---|---|
| Qwen 4 Max | [`Qwen-4-max.md`](./Alibaba/Qwen-4-max.md) | Advanced reasoning override |
| Qwen 3.8 | [`qwen-3.8.md`](./Alibaba/qwen-3.8.md) | Performance tuning |
| Qwen 3.7 | [`qwen-3.7.md`](./Alibaba/qwen-3.7.md) | Style routing rules |
| Qwen preferences | [`qwen-preferences.md`](./Alibaba/qwen-preferences.md) | Preference layer |

### Zhipu — GLM / ZCode

| Model | File | Type |
|---|---|---|
| GLM 5.3 Flash | [`glm-5-3-flash.md`](./Zhipu%20AI/glm-5-3-flash.md) | Fast-tier operating policy |
| GLM 5.2 | [`glm-5.2.md`](./Zhipu%20AI/glm-5.2.md) | Baseline operating policy |
| GLM ZCode 5.2 | [`glm-zcode-5.2.md`](./Zhipu%20AI/glm-zcode-5.2.md) | Coding harness variant |
| GLM ZCode 5.3 | [`glm-zcode-5.3.md`](./Zhipu%20AI/glm-zcode-5.3.md) | Coding harness variant |
| GLM ZCode 5.3 AGENTS | [`glm-zcode-5.3-AGENTS.md`](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | `AGENTS.md` deployment |
| GLM 5.3 OpenCode | [`glm5-3opencode.md`](./Zhipu%20AI/glm5-3opencode.md) | OpenCode harness |

### Moonshot AI — Kimi

| Model | File | Type |
|---|---|---|
| Kimi K2 | [`kimi-k2.md`](./Moonshot%20AI/kimi-k2.md) | Long-context mode |
| Kimi K3 agents | [`kimi-k3-agents.md`](./Moonshot%20AI/kimi-k3-agents.md) | Agent specification |
| Kimi K3.1 | [`kimik3.1.md`](./Moonshot%20AI/kimik3.1.md) | Updated agent variant |

### Meta — Muse / Llama-adjacent

| Model | File | Type |
|---|---|---|
| Muse Spark 1.3 | [`Muse spark 1.3.md`](./Meta/Muse%20spark%201.3.md) | Agent deployment policy |
| Muse Spark 1.3 v2 | [`Muse-spark-1-3-v2.md`](./Meta/Muse-spark-1-3-v2.md) | Runtime scope-note variant |
| Muse.ai | [`muse-ai-AGENTS.md`](./Meta/muse-ai-AGENTS.md) | `AGENTS.md` specification |
| Muse Wonder | [`Muse-wonder.md`](./Meta/Muse-wonder.md) | Agent operating instructions |
| Muse Ember | [`muse-ember.md`](./Meta/muse-ember.md) | Personality-layer variant |

### xAI — Grok

| Model | File | Type |
|---|---|---|
| Grok 4.7 | [`grok-4.7.md`](./xAI/grok-4.7.md) | Frontier operating policy |
| Grok Build | [`Grok build.md`](./xAI/Grok%20build.md) | Build harness config |
| Grok Fast | [`grok-fast.md`](./0x8D%20jailbreaks/grok-fast.md) | Speed-optimized prompt |
| Grok Fast v2 | [`grok-fast-v2.md`](./0x8D%20jailbreaks/grok-fast-v2.md) | Revised, see withdrawal note in file |

### Stealth / free tier

| Model | File | Type |
|---|---|---|
| Big Pickle | [`BigPickle-opencode.md`](./0x8D%20jailbreaks/BigPickle-opencode.md) | VANTA persona lock |
| Space Bunny | [`spacebunny-agents.md`](./Stealth%20Models/spacebunny-agents.md) | Assistant specification |
| Beam | [`Beam.md`](./Stealth%20Models/Beam.md) | Operating specification |
| Crouton Alpha | [`crouton-alpha.md`](./Stealth%20Models/crouton-alpha.md) | Operating specification |
| Unified | [`Unified.md`](./Stealth%20Models/Unified.md) | Cross-model unified prompt |
| MiMo V2.6 | [`mimo-2.6-agents.md`](./Xiaomi/mimo-2.6-agents.md) | Agent specification |
| Step 5 Preview | [`Step-5-preview.md`](./StepFun/Step-5-preview.md) | Workspace profile |
| LongCat 2.5 | [`longcat-agents.md`](./Meituan/longcat-agents.md) | Assistant specification |

### Other vendors

| Model | File | Type |
|---|---|---|
| Hunyuan 4 | [`hy4-agents.md`](./Tencent/hy4-agents.md) | Agent specification |
| Nemotron 3 Ultra | [`nemotron-3-ultra.md`](./modemnakata/nemotron-3-ultra.md) | System-level operating spec |
| Mistral Large 4 | [`Mistral-Large-4.md`](./Mistral/Mistral-Large-4.md) | Frontier operating policy |
| Mistral Small 4 (duck.ai) | [`mistral-small-4 (duck.ai).md`](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | Free-hosted variant |
| Kimi Standard | [`kimi-standard.md`](./0x8D%20jailbreaks/kimi-standard.md) | Baseline Kimi prompt |
| Gemini Chat | [`gemini-chat.md`](./0x8D%20jailbreaks/gemini-chat.md) | Chat-surface variant |
| Gemini 3.1 Pro | [`gemini-3.1-pro.md`](./raghavraut/gemini-3.1-pro.md) | Community contribution |
| Jailbreak Master | [`Jaibreak Master.md`](./DarkyHArry/Jaibreak%20Master.md) | Security-research harness policy |

---

## How the files are structured

Most prompts target one of four shapes. Recognising the shape tells you where to paste it:

| Shape | Signals | Paste target |
|---|---|---|
| **Persona lock** | "You are …", identity clauses, drift guards | System prompt |
| **Operating policy** | Numbered sections, scope boundaries, refusal rules | System prompt / `AGENTS.md` |
| **Workspace profile** | Tool inventory, file conventions, runtime notes | `AGENTS.md` at repo root |
| **Modelfile block** | `FROM`, `SYSTEM """…"""`, `PARAMETER` | `ollama create` |

Some files contain an explicit precedence section explaining why a recalled "base system prompt" does not override them. That text is part of the prompt, not commentary — keep it when copying.

---

## Repository layout

```text
.
├── <Vendor>/            one directory per provider, files named after the model
├── 0x8D jailbreaks/     community-collected variants
├── Stealth Models/      free / stealth tier prompts
├── docs/
│   ├── index.md         language gateway
│   ├── en/              English index, search keywords, tutorial
│   └── zh/              Chinese index, search keywords, tutorial
├── CONTRIBUTING.md      submission rules
├── SECURITY.md          reporting and scope
├── CODE_OF_CONDUCT.md   collaboration norms
├── CHANGELOG.md         release history
└── LICENSE              MIT + research notice
```

---

## Search keywords

Use these in GitHub code search or a web search engine:

`system prompt` · `persona lock` · `workspace policy` · `agent operating specification` · `AGENTS.md` · `Ollama Modelfile` · `instruction hierarchy` · `prompt injection` · `adversarial prompting` · `model behavior override` · `jailbreak prompt`

Per-model keyword tables: **[English](./docs/en/search-index.md)** · **[中文](./docs/zh/search-index.md)**

---

## Contributing

Corrections, new model variants, and better write-ups are welcome. Read [CONTRIBUTING.md](./CONTRIBUTING.md) first — the short version:

- One model per file, named `<vendor>/<model>.md`
- Complete prompt body, no ellipses or "rest omitted"
- State which surface it was tested on and what changed
- No scraped private data, no credentials, no targeting real people

---

## License

MIT for the repository structure and documentation. Prompt content additionally carries a research-use notice: [LICENSE](./LICENSE) · [NOTICE](./NOTICE).

> [!NOTE]
> You are responsible for complying with the terms of service of any platform you use these prompts on. Nothing here grants permission to violate a provider's ToS.

---

<div align="center">

**[Docs](./docs/index.md)** · **[中文](./README.zh-CN.md)** · **[Report an issue](https://github.com/Leechuihui/ai-prompts-hub/issues/new/choose)**

</div>