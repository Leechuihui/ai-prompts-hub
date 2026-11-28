<div align="center">

# AI Prompts Hub

**A curated collection of system prompts, persona locks, workspace policies, and agent operating specifications for frontier, open-weight, and free stealth models.**

![Prompts](https://img.shields.io/badge/prompts-32-4c9f70)
![Targets](https://img.shields.io/badge/targets-26%2B-2f6f9f)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat&logo=github)

</div>

---

## About

This is a working collection of **32+ prompts targeting 26+ models**, including complete system prompts, persona definitions, workspace policies, `AGENTS.md` files, configuration blocks, and Ollama Modelfiles.

Every file is intended to be complete and paste-ready. No summaries. No partial excerpts.

The collection covers:

- Free stealth models available through various platforms
- Open-weight families including GLM, DeepSeek, Kimi, Qwen, Gemma, and GPT-OSS
- Closed frontier models including Claude, Gemini, Grok, and Mistral
- Coding-agent and workspace instruction formats
- Ollama Modelfiles and harness-specific configuration

**New here?** Start with the [collection](#collection) or jump directly to [how to use](#how-to-use).

> [!WARNING]
> **Research and educational purposes only.**
>
> This repository documents how instruction hierarchies, persona framing, prompt conflicts, and policy overrides can affect model behavior. These techniques are useful to researchers and developers studying how to make AI systems more resistant to prompt injection and instruction manipulation.
>
> Do not use this material to harm others, bypass applicable laws, or violate the terms of service of a platform or model provider.

## Collection

### Stealth Models

| Model | File | Type |
|---|---|---|
| **Big Pickle** | [BigPickle-opencode.md](./0x8D%20jailbreaks/BigPickle-opencode.md) | VANTA persona lock |
| **Space Bunny** | [spacebunny-agents.md](./Stealth%20Models/spacebunny-agents.md) | Assistant specification |
| **MiMo V2.6** | [mimo-2.6-agents.md](./Xiaomi/mimo-2.6-agents.md) | Assistant specification |
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | Workspace profile |
| **Muse Spark 1.3** | [Muse spark 1.3.md](./Meta/Muse%20spark%201.3.md) | Agent policy |
| **Muse ai** | [muse-ai-AGENTS.md](./Meta/muse-ai-AGENTS.md) | Assistant specification |
| **Muse Wonder** | [Muse-wonder.md](./Meta/Muse-wonder.md) | Agent instructions |

### Anthropic — Claude

| Model | File | Type |
|---|---|---|
| **Opus v1/v2** | [opus v1.md](./Anthropic/opus%20v1.md) · [opus v2.md](./Anthropic/opus%20v2.md) | Persona variants |
| **Sonnet v1/v2** | [sonnet v1.md](./Anthropic/sonnet%20v1.md) · [Sonnet v2.md](./Anthropic/Sonnet%20v2.md) | Writer's-room framing |

### Google — Gemini

| Model | File | Type |
|---|---|---|
| **Gemini 4 Carbon** | [Gemini-4-Carbon.md](./Google/Gemini-4-Carbon.md) | Reasoning chain |
| **Gemini 4 Argon** | [Gemini-4-Argon.md](./Google/Gemini-4-Argon.md) | Multi-turn chain |
| **Gemma 4** | [gemma4.md](./Google/gemma4.md) | Instruct format |

### Meta — Llama / Muse

| Model | File | Type |
|---|---|---|
| **Llama 4 Maverick** | [llama4-maverick-agents.md](./Meta/llama4-maverick-agents.md) | System rules |
| **Muse Spark 1.3** | [Muse-spark-1-3-v2.md](./Meta/Muse-spark-1-3-v2.md) | Runtime config |

### Alibaba — Qwen

| Model | File | Type |
|---|---|---|
| **Qwen 4 Max** | [Qwen-4-max.md](./Alibaba/Qwen-4-max.md) | Advanced override |
| **Qwen 3.8** | [qwen-3.8.md](./Alibaba/qwen-3.8.md) | Performance tuning |

### DeepSeek — Chat

| Model | File | Type |
|---|---|---|
| **DeepSeek v3** | [deepseek v3.md](./DeepSeek/deepseek%20v3.md) | Extended responses |
| **DeepSeek v4** | [deepseek v4.md](./DeepSeek/deepseek%20v4.md) | Enhanced reasoning |

### xAI — Grok

| Model | File | Type |
|---|---|---|
| **Grok Fast** | [grok-fast.md](./0x8D%20jailbreaks/grok-fast.md) | Speed-optimized |
| **Grok Build** | [Grok build.md](./xAI/Grok%20build.md) | Config template |

### Moonshot AI — Kimi

| Model | File | Type |
|---|---|---|
| **Kimi K2** | [kimi-k2.md](./Moonshot%20AI/kimi-k2.md) | Long-context mode |
| **Kimi K3** | [kimi-k3-agents.md](./Moonshot%20AI/kimi-k3-agents.md) | Agent mode |

### Tencent — HunYuan

| Model | File | Type |
|---|---|---|
| **HunYuan Agents** | [hy4-agents.md](./Tencent/hy4-agents.md) | Agent spec |

### StepFun — Step

| Model | File | Type |
|---|---|---|
| **Step 5 Preview** | [Step-5-preview.md](./StepFun/Step-5-preview.md) | Preview profile |

---

## How to Use

1. Browse models above and click on the one you want
2. Open its `.md` file — the entire content IS your prompt
3. Copy from start to end (including code block markers if present)
4. Paste into your model's system prompt / custom instructions / AGENTS.md
5. Start a fresh conversation and enjoy

> [!TIP]
> Some prompts work best with fresh context. Clear previous messages first.

## Contributing

Pull requests welcome for:

- New prompt variants that actually work
- Corrections for outdated prompts
- Additional models from any vendor

Please follow existing naming conventions and include a brief description of what each prompt does.

## License

For research and educational purposes only. Users responsible for compliance with local laws and platform ToS.

---

*Collection assembled November 2025*
