# Raricy 2.0 规划协作流程

本流程适用于前期双人规划阶段（开发暂缓，等待目标模型投入代码实现）。考虑双方近期精力有限，规划工作由 Gemini 与 ChatGPT 承担主要的信息整理、方案起草与交叉复核，两人聚焦方向判断与关键决策。

---

## 一、工具配置与同步

1. **GitHub 仓库（`Raricy-dev/Raricy-2.0`）**
   - `main` 分支统一存放定稿文档，规划期不建开发分支。
   - 使用 Issues 承载各阶段的讨论与结论，便于追溯与进度管理。
2. **双边 AI 工作区**
   - **Gemini**：建立 `Raricy 2.0` 笔记本存放仓库定稿文档；附 1 中的日常指令可写入笔记本或保存为 Skill。
   - **ChatGPT**：建立 `Raricy 2.0` Project，导入相同的定稿文档与日常指令。
   - 每当 `main` 新增或修订定稿时，两边同步更新对应文档即可。
3. **移动端操作**
   - 讨论与确认可直接使用 GitHub App 配合各自的 AI 客户端完成。
   - 手机端若需直接导入文档，可在来源中粘贴仓库的公开直链（桌面端已同步的笔记本/Project 会自动云端同步）：
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/DESIGN.md`
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/00-planning-workflow.md`
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/01-raricy2-brief.md`
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/02-raricy1-reusable-assets.md`
   - 归档定稿时，可通过手机浏览器在 `docs/` 目录点击 `+` → `Create new file` 提交，或先贴于对应 Issue 末尾，待回到桌面端统一归档。

---

## 二、阶段安排

### 阶段 1：方向发散与核心形态讨论（[Issue #1](https://github.com/Raricy-dev/Raricy-2.0/issues/1)）

在确定技术与数据结构前，先对 `01-raricy2-brief.md` 中的既有设想做一次复盘，避免受 1.0 惯性或常规社区模板局限。

1. 双方分别使用附 2 指令在 Gemini 与 ChatGPT 中生成建议，汇总至 Issue #1。
2. 两人筛选 1～2 个值得投入的核心机制或产品方向，其余直接舍弃。
3. 评估所选方向在一期的最小实现成本或架构预留点，补充更新至 `docs/01-raricy2-brief.md`。

### 阶段 2～4：收敛三份核心设计文档

按顺序依次推进，节奏以双方精力为准：

| Issue | 定稿文件 | 涵盖范围 |
| --- | --- | --- |
| [Issue #2](https://github.com/Raricy-dev/Raricy-2.0/issues/2) | `docs/03-stack-and-schema.md` | 技术栈选型、核心数据模型、二期能力与新机制的扩展预留 |
| [Issue #3](https://github.com/Raricy-dev/Raricy-2.0/issues/3) | `docs/04-sandbox-and-security.md` | HTML 独立域沙箱、鉴权与匿名脱敏边界、部署与备份策略 |
| [Issue #4](https://github.com/Raricy-dev/Raricy-2.0/issues/4) | `docs/05-pages-and-build-rules.md` | 全站路由与页面结构、与 `DESIGN.md` 的对应关系、后续开发规范 |

**推进步骤**：
1. 由一方使用 AI 基于现有定稿输出推荐方案，并将需要人工拍板的关键分歧整理至对应 Issue。
2. 两人异步回复确认（无异议项按默认推荐执行，仅就分歧点达成一致）。
3. 由一方生成无歧义的定稿 Markdown，交由另一模型复核是否存在重大返工隐患、文档冲突或安全漏洞；无实质性问题即归档至 `docs/`，同步至双方工作区并关闭对应 Issue。

### 收尾

`DESIGN.md` 与 `docs/01`～`05` 全部完成后，做一次跨文档一致性核对并在仓库标记 `spec-v1.0`，待目标模型就位后按文档进入实现。

---

## 附 1：日常规划指令

```text
我们是 2 人团队，目前处于 Raricy 2.0 的前期规划阶段（暂不写代码，后续交由新模型实现）。近期决策精力有限，请协助承担主要的分析与整理工作：
- 优化目标：在 2 人团队可维护的前提下，降低长期维护与迭代成本，并为二期能力（高级故事、代部署、双货币、站内 AI）预留清晰扩展口；避免过度设计，也避免为短期省事留下返工隐患。
- 沟通方式：有明确工程共识的细节直接给出推荐方案，仅将真正影响架构或产品方向的关键分歧提出来讨论，并标注默认选项，表述保持精炼清晰。
- 定稿要求：决策确认后，输出结构清晰、无歧义、可直接作为开发依据的 Markdown 文档。
- 复核模式：当要求审查另一份方案时，仅指出会导致重大返工、跨文档冲突或安全风险的实质性问题；若无硬伤则直接说明通过，不刻意补充琐碎意见。
```

---

## 附 2：阶段 1 方向发散指令

```text
请先阅读仓库中的 DESIGN.md、01-raricy2-brief.md 和 02-raricy1-reusable-assets.md。
在进入技术选型和数据建模前，我们希望重新审视 01 简报中的初始设想，避免被 1.0 的既有结构或常见社区模板局限。请直接指出当前方案中容易流于常规的假设，并结合「邀请制小规模社区、DESIGN.md 的视觉气质、单文件 HTML / Reactive MD / 故事 / 实时讨论」这些特点，提出若干更具辨识度、且 2 人团队长期可维护的核心产品机制或形态建议。内容保持精炼，便于我们筛选出 1～2 个重点方向。
```
