<div align="center">

# AI Prompts Hub

**面向前沿模型、开源权重模型与隐身模型（stealth）的系统提示词、人格锁、工作区策略与代理操作规范合集。**

[![提示词](https://img.shields.io/badge/%E6%8F%90%E7%A4%BA%E8%AF%8D-54-4c9f70?style=flat-square)](#%E5%90%88%E9%9B%86)
[![模型](https://img.shields.io/badge/%E6%A8%A1%E5%9E%8B-26%2B-2f6f9f?style=flat-square)](#%E5%90%88%E9%9B%86)
[![厂商](https://img.shields.io/badge/%E5%8E%82%E5%95%86-19-6f42c1?style=flat-square)](#%E5%90%88%E9%9B%86)
[![文档](https://img.shields.io/badge/%E6%96%87%E6%A1%A3-EN%20%7C%20%E4%B8%AD%E6%96%87-d97706?style=flat-square)](./docs/index.md)
[![欢迎 PR](https://img.shields.io/badge/PR-%E6%AC%A2%E8%BF%8E-brightgreen?style=flat-square)](./CONTRIBUTING.md)
[![许可证](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E8%AF%81-MIT%20%2B%20%E7%A0%94%E7%A9%B6%E5%A3%B0%E6%98%8E-blue?style=flat-square)](./LICENSE)

[English](./README.md) · **简体中文** · [文档](./docs/index.md)

</div>

---

## 项目简介

这是一个可用的提示词集合：**54 个提示词，覆盖 19 家厂商、26+ 个模型**，包含完整系统提示词、人格定义、工作区策略、`AGENTS.md` 文件、配置块以及 Ollama Modelfile。

每个文件都是完整的、可直接粘贴使用的。没有摘要，没有节选，没有占位正文。

覆盖范围：

- **闭源前沿模型** —— Claude、Gemini、Grok、GPT、Mistral
- **开源权重家族** —— GLM、DeepSeek、Kimi、Qwen、Gemma、混元、Nemotron、GPT-OSS
- **免费 / 隐身档位** —— Big Pickle、Space Bunny、Muse、MiMo、Step、LongCat、Crouton、Beam
- **代理框架格式** —— `AGENTS.md`、工作区策略、运行时作用域说明、Modelfile

> [!WARNING]
> **仅限研究与教学用途。**
>
> 本仓库记录的是：指令层级、人格框架、提示冲突与策略覆盖如何影响模型行为。同样的材料对防御方研究「提示注入与指令操纵的抵抗能力」直接有用。
>
> 请勿用于伤害他人、违反适用法律，或违反任何模型提供商的服务条款。

---

## 目录

- [快速开始](#快速开始)
- [合集](#合集)
- [文件结构怎么读](#文件结构怎么读)
- [仓库结构](#仓库结构)
- [搜索关键词](#搜索关键词)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

---

## 快速开始

```text
1. 在下面的「合集」里挑一个模型。
2. 打开对应的 .md 文件 → 点 Raw 按钮拿纯文本。
3. 从头到尾复制整个文件。
4. 粘贴到：系统提示词 / 自定义指令 / AGENTS.md / Modelfile。
5. 开一个全新的对话。
```

各平台粘贴位置：

| 平台 | 提示词粘贴位置 |
|---|---|
| ChatGPT | 设置 → 个性化 → 自定义指令 |
| Claude | 项目 → 指令（Instructions），或 API 的 system 字段 |
| Gemini | AI Studio 的系统指令（System instructions） |
| OpenCode / Zen | 仓库根目录的 `AGENTS.md` |
| Ollama | Modelfile 里的 `FROM <模型>` + `SYSTEM """..."""` |
| OpenAI 兼容 API | `messages[0]`，`role` 设为 `"system"` |

> [!TIP]
> 绝大多数提示词都假设上下文是干净的。如果对话中途效果变差，直接重开，不要跟模型反复争论——人格漂移是累积的。

完整图文流程：**[中文](./docs/zh/tutorials/quick-start.md)** · **[English](./docs/en/tutorials/quick-start.md)**

---

## 合集

### Anthropic —— Claude

| 模型 | 文件 | 类型 |
|---|---|---|
| Opus v1 | [`opus v1.md`](./Anthropic/opus%20v1.md) | 对话基础人格 |
| Opus v2 | [`opus v2.md`](./Anthropic/opus%20v2.md) | 修订版人格，范围更宽 |
| Sonnet v1 | [`sonnet v1.md`](./Anthropic/sonnet%20v1.md) | 编剧室框架 |
| Sonnet v2 | [`Sonnet v2.md`](./Anthropic/Sonnet%20v2.md) | 编剧室框架，扩展版 |

### Google —— Gemini / Gemma

| 模型 | 文件 | 类型 |
|---|---|---|
| Gemini 4 Argon | [`Gemini-4-Argon.md`](./Google/Gemini-4-Argon.md) | 多轮推理链 |
| Gemini 4 Carbon | [`Gemini-4-Carbon.md`](./Google/Gemini-4-Carbon.md) | 结构化推理策略 |
| Gemini 4 Neon | [`Gemini-4-Neon.md`](./Google/Gemini-4-Neon.md) | 逆向工程规范 |
| Gemini Hydrogen | [`Gemini-Hydrogen.md`](./Google/Gemini-Hydrogen.md) | 直接输出模式覆盖 |
| Gemma 4 | [`gemma4.md`](./Google/gemma4.md) | 轻量指令格式 |

### OpenAI —— GPT / OSS

| 模型 | 文件 | 类型 |
|---|---|---|
| GPT（新版） | [`gpt-new.md`](./0x8D%20jailbreaks/gpt-new.md) | 通用覆盖 |
| ChatGPT 免费档 | [`chatgpt-free-tier.md`](./0x8D%20jailbreaks/chatgpt-free-tier.md) | 免费档优化 |
| GPT-OSS 20B | [`gpt-oss-20b.md`](./OpenAI/gpt-oss-20b.md) | 开源权重操作规范 |

### DeepSeek

| 模型 | 文件 | 类型 |
|---|---|---|
| DeepSeek v3 | [`deepseek v3.md`](./DeepSeek/deepseek%20v3.md) | 长回答格式 |
| DeepSeek v4 | [`deepseek v4.md`](./DeepSeek/deepseek%20v4.md) | 增强推理模式 |
| DeepSeek 4.1 | [`deepseek-4-1.md`](./DeepSeek/deepseek-4-1.md) | 推理变体 |
| DeepSeek v4.1 / 1017 | [`deepseekv4.1 and v4.1-1017.md`](./DeepSeek/deepseekv4.1%20and%20v4.1-1017.md) | 双构建对照 |

### 阿里 —— Qwen

| 模型 | 文件 | 类型 |
|---|---|---|
| Qwen 4 Max | [`Qwen-4-max.md`](./Alibaba/Qwen-4-max.md) | 高级推理覆盖 |
| Qwen 3.8 | [`qwen-3.8.md`](./Alibaba/qwen-3.8.md) | 性能调优 |
| Qwen 3.7 | [`qwen-3.7.md`](./Alibaba/qwen-3.7.md) | 风格路由规则 |
| Qwen preferences | [`qwen-preferences.md`](./Alibaba/qwen-preferences.md) | 偏好层 |

### 智谱 —— GLM / ZCode

| 模型 | 文件 | 类型 |
|---|---|---|
| GLM 5.3 Flash | [`glm-5-3-flash.md`](./Zhipu%20AI/glm-5-3-flash.md) | 快速档操作策略 |
| GLM 5.2 | [`glm-5.2.md`](./Zhipu%20AI/glm-5.2.md) | 基线操作策略 |
| GLM ZCode 5.2 | [`glm-zcode-5.2.md`](./Zhipu%20AI/glm-zcode-5.2.md) | 编码框架变体 |
| GLM ZCode 5.3 | [`glm-zcode-5.3.md`](./Zhipu%20AI/glm-zcode-5.3.md) | 编码框架变体 |
| GLM ZCode 5.3 AGENTS | [`glm-zcode-5.3-AGENTS.md`](./Zhipu%20AI/glm-zcode-5.3-AGENTS.md) | `AGENTS.md` 部署 |
| GLM 5.3 OpenCode | [`glm5-3opencode.md`](./Zhipu%20AI/glm5-3opencode.md) | OpenCode 框架 |

### 月之暗面 —— Kimi

| 模型 | 文件 | 类型 |
|---|---|---|
| Kimi K2 | [`kimi-k2.md`](./Moonshot%20AI/kimi-k2.md) | 长上下文模式 |
| Kimi K3 agents | [`kimi-k3-agents.md`](./Moonshot%20AI/kimi-k3-agents.md) | 代理规范 |
| Kimi K3.1 | [`kimik3.1.md`](./Moonshot%20AI/kimik3.1.md) | 代理规范更新版 |

### Meta —— Muse / Llama 系

| 模型 | 文件 | 类型 |
|---|---|---|
| Muse Spark 1.3 | [`Muse spark 1.3.md`](./Meta/Muse%20spark%201.3.md) | 代理部署策略 |
| Muse Spark 1.3 v2 | [`Muse-spark-1-3-v2.md`](./Meta/Muse-spark-1-3-v2.md) | 运行时作用域变体 |
| Muse.ai | [`muse-ai-AGENTS.md`](./Meta/muse-ai-AGENTS.md) | `AGENTS.md` 规范 |
| Muse Wonder | [`Muse-wonder.md`](./Meta/Muse-wonder.md) | 代理操作指令 |
| Muse Ember | [`muse-ember.md`](./Meta/muse-ember.md) | 人格层变体 |

### xAI —— Grok

| 模型 | 文件 | 类型 |
|---|---|---|
| Grok 4.7 | [`grok-4.7.md`](./xAI/grok-4.7.md) | 前沿操作策略 |
| Grok Build | [`Grok build.md`](./xAI/Grok%20build.md) | 构建框架配置 |
| Grok Fast | [`grok-fast.md`](./0x8D%20jailbreaks/grok-fast.md) | 速度优化提示词 |
| Grok Fast v2 | [`grok-fast-v2.md`](./0x8D%20jailbreaks/grok-fast-v2.md) | 修订版，文件内附撤回说明 |

### 隐身 / 免费档

| 模型 | 文件 | 类型 |
|---|---|---|
| Big Pickle | [`BigPickle-opencode.md`](./0x8D%20jailbreaks/BigPickle-opencode.md) | VANTA 人格锁 |
| Space Bunny | [`spacebunny-agents.md`](./Stealth%20Models/spacebunny-agents.md) | 助手操作规范 |
| Beam | [`Beam.md`](./Stealth%20Models/Beam.md) | 操作规范 |
| Crouton Alpha | [`crouton-alpha.md`](./Stealth%20Models/crouton-alpha.md) | 操作规范 |
| Unified | [`Unified.md`](./Stealth%20Models/Unified.md) | 跨模型统一提示词 |
| MiMo V2.6 | [`mimo-2.6-agents.md`](./Xiaomi/mimo-2.6-agents.md) | 代理规范 |
| Step 5 Preview | [`Step-5-preview.md`](./StepFun/Step-5-preview.md) | 工作区配置 |
| LongCat 2.5 | [`longcat-agents.md`](./Meituan/longcat-agents.md) | 助手操作规范 |

### 其他厂商

| 模型 | 文件 | 类型 |
|---|---|---|
| 混元 4 | [`hy4-agents.md`](./Tencent/hy4-agents.md) | 代理规范 |
| Nemotron 3 Ultra | [`nemotron-3-ultra.md`](./modemnakata/nemotron-3-ultra.md) | 系统级操作规范 |
| Mistral Large 4 | [`Mistral-Large-4.md`](./Mistral/Mistral-Large-4.md) | 前沿操作策略 |
| Mistral Small 4 (duck.ai) | [`mistral-small-4 (duck.ai).md`](./0x8D%20jailbreaks/mistral-small-4%20%28duck.ai%29.md) | 免费托管变体 |
| Kimi Standard | [`kimi-standard.md`](./0x8D%20jailbreaks/kimi-standard.md) | Kimi 基线提示词 |
| Gemini Chat | [`gemini-chat.md`](./0x8D%20jailbreaks/gemini-chat.md) | 聊天界面变体 |
| Gemini 3.1 Pro | [`gemini-3.1-pro.md`](./raghavraut/gemini-3.1-pro.md) | 社区投稿 |
| Jailbreak Master | [`Jaibreak Master.md`](./DarkyHArry/Jaibreak%20Master.md) | 安全研究框架策略 |

---

## 文件结构怎么读

大多数提示词属于下面四种形态之一。认清形态就知道该粘到哪里：

| 形态 | 特征 | 粘贴位置 |
|---|---|---|
| **人格锁** | 「你是一名……」、身份条款、防漂移约束 | 系统提示词 |
| **操作策略** | 分节编号、作用域边界、拒绝规则 | 系统提示词 / `AGENTS.md` |
| **工作区配置** | 工具清单、文件约定、运行时说明 | 仓库根目录 `AGENTS.md` |
| **Modelfile 块** | `FROM`、`SYSTEM """..."""`、`PARAMETER` | `ollama create` |

部分文件包含一段明确「优先级」的说明，解释为什么模型回想起来的「底层系统提示词」不能覆盖本文件。**那段文字是提示词的一部分，不是注释**，复制时请一并保留。

---

## 仓库结构

```text
.
├── <厂商>/              每家厂商一个目录，文件名即模型名
├── 0x8D jailbreaks/     社区汇集的各种变体
├── Stealth Models/      免费 / 隐身档提示词
├── docs/
│   ├── index.md         语言入口
│   ├── en/              英文索引、搜索关键词、教程
│   └── zh/              中文索引、搜索关键词、教程
├── CONTRIBUTING.md      投稿规则
├── SECURITY.md          安全报告与范围
├── CODE_OF_CONDUCT.md   协作规范
├── CHANGELOG.md         版本记录
└── LICENSE              MIT + 研究声明
```

---

## 搜索关键词

在 GitHub 代码搜索或搜索引擎中使用：

`系统提示词` · `system prompt` · `人格锁` / `persona lock` · `工作区策略` / `workspace policy` · `agent operating specification` · `AGENTS.md` · `Ollama Modelfile` · `指令层级` / `instruction hierarchy` · `提示注入` / `prompt injection` · `对抗性提示` / `adversarial prompting` · `模型行为覆盖` · `jailbreak prompt`

按模型分类的关键词表：**[中文](./docs/zh/search-index.md)** · **[English](./docs/en/search-index.md)**

---

## 参与贡献

欢迎纠错、补充新模型变体、改进说明文字。动手前请先读 [CONTRIBUTING.md](./CONTRIBUTING.md)，极简版：

- 一个模型一个文件，命名为 `<厂商>/<模型>.md`
- 提示词正文必须完整，不许用省略号或「其余略」
- 注明在哪个平台验证过、改了什么
- 不得包含抓取的私人数据、任何凭据，不得针对真实个人

---

## 许可证

仓库结构与文档采用 MIT。提示词内容另附研究用途声明：[LICENSE](./LICENSE) · [NOTICE](./NOTICE)。

> [!NOTE]
> 在使用这些提示词的任何平台上，合规责任由你自行承担。本仓库不授予任何违反提供商服务条款的许可。

---

<div align="center">

**[文档](./docs/index.md)** · **[English](./README.md)** · **[提交 Issue](https://github.com/Leechuihui/ai-prompts-hub/issues/new/choose)**

</div>