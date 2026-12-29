# Raricy 2.0 规划协作流程

本流程用于开发前的双人规划阶段（暂缓写代码，等待目标模型投入开发）。由于双方近期精力有限，信息整理、方案起草和漏洞检查主要交给 Gemini 与 ChatGPT，两人负责判断方向与做关键决定。

---

## 一、工具配置与同步

1. **GitHub 仓库（`Raricy-dev/Raricy-2.0`）**
   - `main` 分支统一存放定稿文档，规划期不建开发分支。
   - 用 Issues 承载各阶段的讨论和结论，方便随时回看。
2. **双边 AI 工作区（可选，但推荐）**
   - **Gemini**：建一个 `Raricy 2.0` 笔记本存放仓库里的定稿文档；附 1 的日常指令可以写进笔记本，或存成 Skill。
   - **ChatGPT**：建一个 `Raricy 2.0` Project，放入相同的定稿文档和日常指令。
   - 每次仓库新增或修改定稿后，两边顺手更新对应文档即可。如果不建工作区，直接复制各 Issue 里的指令（已附带文档公开直链）发给 AI 也能直接读取。
3. **移动端使用方式**
   - 日常查看和回复可以直接用 GitHub App 配合各自的 AI 客户端。
   - 手机上保存定稿文档时，可以用浏览器打开 `docs/` 目录，点右上角 `+` → `Create new file` 粘贴保存；也可以先贴在对应 Issue 末尾，回电脑后再统一归档。

---

## 二、推进步骤

### 阶段 1：方向发散与核心形态讨论（[Issue #1](https://github.com/Raricy-dev/Raricy-2.0/issues/1)）

在决定技术方案和数据表之前，先重新审视 `01-raricy2-brief.md` 里的初始设想，避免思路被 1.0 的旧结构或常见社区模板限制。

1. 双方分别复制 Issue #1（或附 2）中的指令发给 Gemini 和 ChatGPT，把结果发到 Issue #1 评论区。
2. 两人从中挑选 1～2 个值得投入的核心功能或方向，其余舍弃。
3. 评估所选方向在一期的实现成本（或二期需要提前留什么位置），补充进 `docs/01-raricy2-brief.md`。

### 阶段 2～4：确定三份核心设计文档

按顺序依次推进，节奏以双方精力为准。每个 Issue 中均已备好可直接复制的开场指令与文档链接：

| Issue | 定稿文件 | 主要内容 |
| --- | --- | --- |
| [Issue #2](https://github.com/Raricy-dev/Raricy-2.0/issues/2) | `docs/03-stack-and-schema.md` | 技术选型、核心数据表设计，以及二期功能与新方向的提前预留 |
| [Issue #3](https://github.com/Raricy-dev/Raricy-2.0/issues/3) | `docs/04-sandbox-and-security.md` | HTML 独立域沙箱安全、账号与匿名隐私边界、部署与备份方案 |
| [Issue #4](https://github.com/Raricy-dev/Raricy-2.0/issues/4) | `docs/05-pages-and-build-rules.md` | 全站页面与路由清单、与 `DESIGN.md` 的对应方式、后续开发规范 |

**每份文档的推进方式**：
1. 先由一方复制对应 Issue 里的指令发给 AI，让它基于现有文档给出推荐方案和需要两人决定的关键问题，贴进对应 Issue。
2. 两人不用凑同一时间在线，各自有空时在评论区回复即可（没有异议的部分按 AI 推荐方案执行，只针对意见不同的地方讨论）。
3. 由一方让 AI 整理出清晰的定稿 Markdown，再发给另一家 AI 检查有没有会导致大返工、前后矛盾或安全风险的硬伤；确认无误后存入 `docs/`，同步到双方工作区并关闭对应 Issue。

### 完成后

`DESIGN.md` 和 `docs/01`～`05` 全部完成后，统一核对一遍前后是否一致，在仓库打上 `spec-v1.0` 标签，等目标模型就位后直接按文档开始开发。

---

## 附 1：日常规划指令（建 Gemini 笔记本/Skill、ChatGPT Project 时贴进去）

```text
我们是 2 人团队，目前处于 Raricy 2.0 的前期规划阶段（暂不写代码，后续交由新模型实现）。近期决策精力有限，请协助承担主要的分析与整理工作：
- 优化目标：在 2 人团队长期可维护的前提下，降低后续维护与修改成本，并为二期功能（高级故事、代部署、双货币、站内 AI）提前留好结构位置；避免过度设计，也避免为图一时省事埋下返工隐患。
- 沟通方式：有明确工程共识的细节直接给出推荐方案，只把真正影响整体方向的关键问题提出来讨论，并标注默认推荐项，表述保持简洁清晰。
- 定稿要求：确定方案后，输出结构清晰、无歧义、可直接作为开发依据的 Markdown 文档。
- 检查模式：当要求审查另一份方案时，只指出会导致大返工、前后文档矛盾或安全风险的实质性问题；如果没有硬伤就直接说明通过，不必硬凑修改意见。

项目公开仓库：https://github.com/Raricy-dev/Raricy-2.0
核心文档直链（若当前工作区已导入对应文件则直接阅读，未导入或需最新内容时请通过以下链接读取）：
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/DESIGN.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/01-raricy2-brief.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/02-raricy1-reusable-assets.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/03-stack-and-schema.md（阶段 2 定稿后生效）
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/04-sandbox-and-security.md（阶段 3 定稿后生效）
```

---

## 附 2：阶段 1 方向发散指令（同 Issue #1）

```text
请先阅读以下 3 份项目文档（若当前工作区已导入对应文件则直接阅读，否则请通过链接获取最新内容）：
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/DESIGN.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/01-raricy2-brief.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/02-raricy1-reusable-assets.md

在进入技术选型和数据建模前，我们希望重新审视 01 简报中的初始设想，避免被 1.0 的既有结构或常见社区模板局限。请直接指出当前方案中容易流于常规的假设，并结合「邀请制小规模社区、DESIGN.md 的视觉气质、单文件 HTML / Reactive MD / 故事 / 实时讨论」这些特点，提出若干更具辨识度、且 2 人团队长期可维护的核心产品机制或形态建议。内容保持精炼，便于我们筛选出 1～2 个重点方向。
```
