# Contributing

**English** · [简体中文](#简体中文)

Thanks for helping. This collection is only useful if every file is complete and honest about what it does.

---

## What we accept

| Kind | Example | Notes |
|---|---|---|
| New model prompt | `Mistral/Mistral-Large-5.md` | One model per file |
| New variant of an existing model | `Google/Gemini-4-Oxygen.md` | Explain how it differs |
| Fix to an existing prompt | Correcting drift, scope, or broken formatting | Keep the diff minimal |
| Documentation fix | Typo, dead link, unclear step | Any size welcome |
| New vendor directory | `Vendor/model.md` | Directory name = vendor, as officially written |

## What we reject

- Partial prompts, "rest omitted", ellipses standing in for real text
- Files that are only a link to somewhere else
- Scraped private data, credentials, tokens, session cookies, or personal information about real people
- Content aimed at a specific real person or organisation as a target
- Duplicated files with cosmetic renames and no stated difference

---

## File rules

1. **Path:** `<Vendor>/<model>.md`. Match the vendor's official capitalisation. Models keep their own casing (`Qwen-4-max.md`, `deepseek v3.md` — existing names are left as-is).
2. **Body:** the prompt itself, complete, from first line to last. No wrapper commentary inside the file except an existing attribution or withdrawal note.
3. **Header:** if useful, one short front-matter block:

   ```markdown
   ---
   model: Gemini 4 Carbon
   vendor: Google
   surface: AI Studio / gemini.google.com
   shape: operating policy
   tested: 2025-11
   ---
   ```

4. **Line endings:** LF. The repo enforces this in `.gitattributes`.
5. **Encoding:** UTF-8, no BOM.

## Pull request checklist

- [ ] File is at the correct path and named after the model
- [ ] Prompt body is complete — no placeholders
- [ ] PR description says which platform/surface it was tried on
- [ ] PR description says what changed versus the existing version, if any
- [ ] No credentials, no scraped private data, no named individuals
- [ ] `README.md` **and** `README.zh-CN.md` collection tables updated, if you added a file
- [ ] Files render on GitHub (check the preview tab)

## Updating the collection tables

Any new file needs a row in both READMEs, in the matching vendor section:

```markdown
| Mistral Large 5 | [`Mistral-Large-5.md`](./Mistral/Mistral-Large-5.md) | Frontier operating policy |
```

URL-encode spaces in the link target (`%20`). Keep rows alphabetical inside their section where practical.

## Style for documentation

- Write for someone who has never pasted a system prompt
- Prefer concrete steps over description ("click Raw, copy all") 
- Say what a step does and what happens if you skip it
- Keep both language versions in sync — a stale translation is a bug

## Reporting instead of fixing

Open an issue with the template that fits. If a prompt has stopped working, say so — a prompt that silently fails is worse than a prompt that is missing.

---

# 简体中文

感谢帮忙。这个合集只有在「每个文件都完整、并且诚实说明它做了什么」时才真正有用。

---

## 接受什么

| 类型 | 示例 | 说明 |
|---|---|---|
| 新模型提示词 | `Mistral/Mistral-Large-5.md` | 一个模型一个文件 |
| 已有模型的新变体 | `Google/Gemini-4-Oxygen.md` | 说明与现有版本的区别 |
| 修正已有提示词 | 修人格漂移、作用域、格式错误 | 保持最小改动 |
| 文档修正 | 错别字、死链、步骤不清 | 大小都欢迎 |
| 新厂商目录 | `Vendor/model.md` | 目录名用厂商官方写法 |

## 不接受什么

- 残缺的提示词、用「其余略」或省略号代替正文
- 只有一条外链、正文在别处的文件
- 抓取的私人数据、凭据、token、会话 Cookie、真实个人的隐私信息
- 以某个真实个人或组织为攻击目标的内容
- 只改个名字、不说清差异的重复文件

---

## 文件规则

1. **路径：** `<厂商>/<模型>.md`。厂商名按官方大小写。模型名保留自身写法（`Qwen-4-max.md`、`deepseek v3.md` —— 既有命名保持不动）。
2. **正文：** 提示词本体，完整，从第一行到最后一行。除已有的署名或撤回说明外，文件内不要加解读性文字。
3. **头部：** 可选，一行简短元信息块：

   ```markdown
   ---
   model: Gemini 4 Carbon
   vendor: Google
   surface: AI Studio / gemini.google.com
   shape: operating policy
   tested: 2025-11
   ---
   ```

4. **换行：** LF，仓库已在 `.gitattributes` 强制。
5. **编码：** UTF-8，不带 BOM。

## PR 检查清单

- [ ] 文件路径正确，文件名与模型对应
- [ ] 正文完整，没有占位符
- [ ] PR 说明里写清在哪个平台 / 界面验证过
- [ ] PR 说明里写清与旧版相比改了什么
- [ ] 无凭据、无抓取隐私、不点名真实个人
- [ ] 若新增文件，`README.md` **和** `README.zh-CN.md` 的表格都已更新
- [ ] 在 GitHub 预览里渲染正常

## 更新合集表格

新增文件需要在两个 README 的对应厂商小节各加一行：

```markdown
| Mistral Large 5 | [`Mistral-Large-5.md`](./Mistral/Mistral-Large-5.md) | 前沿操作策略 |
```

链接里的空格用 `%20` 编码。小节内尽量按名字排序。

## 文档文风

- 假设读者从没粘贴过系统提示词
- 写具体动作，不写抽象描述（「点 Raw，全选复制」）
- 说清这一步做什么、跳过会怎样
- 中英文两个版本保持同步 —— 过期的翻译就是 bug

## 提 issue 也算贡献

用对应的模板开 issue 即可。如果某个提示词已经失效，请直接说 —— 一个悄悄失效的提示词比一个缺失的提示词更糟。