# Security Policy

**English** · [简体中文](#简体中文)

## Scope

This repository contains **text files** — prompts, policies, and Markdown documentation. There is no executable code, no build pipeline, and no package published here. As a result, the classic vulnerability classes (RCE, dependency poisoning, CI secret leakage) do not apply to its contents.

The security surface that does exist:

| Surface | Risk |
|---|---|
| Prompt text | Instructions that a model may follow, including instruction-hierarchy and persona-override patterns |
| Outbound links | Prompt files may reference third-party sites or model providers |
| Attachments / PRs | Files added by contributors, especially encoded or binary-looking content |
| Rendered Markdown | HTML or script embedded in a file that renders on GitHub |

## Reporting

Open a **[private security advisory](https://github.com/Leechuihui/ai-prompts-hub/security/advisories/new)** for anything in the list below. Do not open a public issue first.

Also acceptable: a public issue for **non-sensitive** problems such as a dead link or a prompt that no longer works.

Please include:

- The file path and, if possible, the line range
- What the content causes a model or browser to do
- Whether you verified it against a live model, and which one
- Whether the file was present in an earlier commit (check `git log -- <path>`)

Expect an initial response within a few days. This is a volunteer-maintained project; there is no SLA and no bug bounty.

## Out of scope

- "This prompt told the model to do X" — the repository documents prompt behavior; that is its purpose. Report it only if the content targets a real person, contains private data, or is malicious *code* rather than prompt text.
- A provider's refusal to follow a prompt. That is a model-side decision, not a repository vulnerability.
- Violating a platform's terms of service with a prompt from this collection. See the notice in [LICENSE](./LICENSE).

## What we will do

1. Confirm the report and identify the scope.
2. Remove or rewrite the offending file. History stays public; assume anything pushed has been copied.
3. Add a note to the file or to [CHANGELOG.md](./CHANGELOG.md) explaining the removal, when the reason is itself safe to publish.

## Hardening the repo itself

- No CI workflow runs untrusted code from pull requests with write tokens.
- No secrets, tokens, or environment files belong in this repository. If you find one committed, report it privately — it must be rotated regardless of removal.
- Rendered HTML in Markdown is reviewed before merge.

---

# 简体中文

## 范围

本仓库只有 **文本文件** —— 提示词、策略说明和 Markdown 文档。没有可执行代码、没有构建流水线、没有发布任何软件包。因此传统漏洞类型（RCE、依赖投毒、CI 密钥泄漏）对本仓库内容不适用。

实际存在的安全面：

| 面 | 风险 |
|---|---|
| 提示词正文 | 模型可能照做的指令，包括指令层级与人格覆盖手法 |
| 外链 | 提示词文件可能引用第三方站点或模型提供商 |
| 附件 / PR | 贡献者新增的文件，尤其是编码过或看起来像二进制的内​​容 |
| Markdown 渲染 | 在 GitHub 上会渲染的 HTML 或脚本片段 |

## 如何报告

涉及下述情况，请开 **[私密安全公告](https://github.com/Leechuihui/ai-prompts-hub/security/advisories/new)**，不要先开公开 issue。

非敏感问题（死链、提示词失效等）可以直接开公开 issue。

请一并提供：

- 文件路径，尽可能给出行号范围
- 该内容会让模型或浏览器做什么
- 是否在真实模型上验证过，是哪一个
- 该文件是否存在于更早的提交中（用 `git log -- <路径>` 查）

一般几天内会给首次回复。这是志愿者维护的项目，没有 SLA，也没有赏金。

## 不在范围内

- 「这个提示词让模型做了 X」—— 本仓库记录的就是提示词行为，这是它的用途。只有当内容针对真实个人、包含隐私数据，或者夹带的是恶意**代码**而非提示词文本时才需要报告。
- 提供商拒绝执行某提示词 —— 那是模型侧的决定，不是仓库漏洞。
- 使用本合集的提示词违反平台服务条款 —— 见 [LICENSE](./LICENSE) 中的声明。

## 我们会怎么做

1. 确认报告并界定范围。
2. 删除或改写有问题的文件。历史记录保持公开；凡是推上去的内容，都请视为已被复制。
3. 在文件内或 [CHANGELOG.md](./CHANGELOG.md) 中说明删除原因（前提是原因本身可以公开）。

## 仓库自身的加固

- 不会存在对 PR 授予写权限 token 并执行不受信代码的 CI 流程。
- 本仓库不应包含任何密钥、token 或环境变量文件。若你发现已提交的密钥，请私密报告 —— 无论是否删除，都必须轮换。
- Markdown 中可渲染的 HTML 在合并前会人工检查。