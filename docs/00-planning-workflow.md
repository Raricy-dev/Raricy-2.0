# Raricy 2.0 规划协作流程

本流程用于开发前的双人规划阶段（暂缓写代码，等待目标模型投入开发）。

整体采用**自顶向下**的顺序：先面向具体页面和功能，以文件树形式把全站层级与每页包含的功能定清楚，再由页面树反向推导底层技术、数据模型与安全边界。由于双方近期精力有限，信息整理、方案起草和漏洞检查主要交给 Gemini 与 ChatGPT，两人负责判断方向与做关键决定。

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

先重新审视 `01-raricy2-brief.md` 和初始页面树 `03-site-tree.md`，避免思路被 1.0 的旧结构或常见社区模板限制。

1. 双方分别复制 Issue #1（或附 2）中的指令发给 Gemini 和 ChatGPT，把结果发到 Issue #1 评论区。
2. 两人各自有空时查看评论，挑选 1～2 个值得投入的核心功能或方向，其余舍弃。
3. 明确所选方向在一期的实现范围（或二期需要提前留什么位置），补充进 `docs/01-raricy2-brief.md`。

### 阶段 2：确定全站页面与功能树（[Issue #2](https://github.com/Raricy-dev/Raricy-2.0/issues/2)）

以 `docs/03-site-tree.md` 为基础，直接按页面层级和功能清单逐项增删、合并与明确边界：

- 明确全站有哪些页面、页面之间的父子与跳转关系、每个页面包含哪些一期功能与二期预留。
- 细节较多的核心页面，按需要拆分到 `docs/pages/` 目录下单独写清功能、权限、边界状态和对应的 `DESIGN.md` 规范；简单页面直接保留在总树中即可。
- 这一步完成后，整站能看到、能用到的功能全部锁定。

### 阶段 3～4：由页面树反推底层技术、安全与开发规范

页面与功能确定后，再由 AI 根据 `docs/03-site-tree.md`（及 `docs/pages/`）反向推导底层设计，确保每一张表和每一条安全规则都直接服务于页面需求，不遗漏也不做多余设计：

| Issue | 定稿文件 | 主要内容 |
| --- | --- | --- |
| [Issue #3](https://github.com/Raricy-dev/Raricy-2.0/issues/3) | `docs/04-stack-and-schema.md` | 技术栈选型、数据库方案、逐页推导出的核心数据模型与二期扩展位置 |
| [Issue #4](https://github.com/Raricy-dev/Raricy-2.0/issues/4) | `docs/05-sandbox-and-security.md` | 针对相关页面的 HTML 独立域沙箱、鉴权与匿名隐私保护、部署备份方案，以及后续交由代码模型施工时的工程规范 |

**阶段 2～4 的通用推进方式**：
1. 先由一方复制对应 Issue 里的指令发给 AI，让它基于现有文档给出推荐方案和需要两人决定的关键问题，贴进对应 Issue。
2. 两人不用凑同一时间在线，各自有空时在评论区回复即可（没有异议的部分按 AI 推荐方案执行，只针对意见不同的地方讨论）。
3. 由一方让 AI 整理出清晰的定稿 Markdown，再发给另一家 AI 检查有没有会导致大返工、前后矛盾或安全风险的硬伤；确认无误后存入 `docs/`，同步到双方工作区并关闭对应 Issue。

### 完成后

`DESIGN.md`、`docs/01`～`05`（及 `docs/pages/`）全部完成后，统一核对一遍前后是否一致，在仓库打上 `spec-v1.0` 标签，等目标模型就位后直接按文档开始开发。

---

## 附 1：日常规划指令（建 Gemini 笔记本/Skill、ChatGPT Project 时贴进去）

```text
我们是 2 人团队，目前处于 Raricy 2.0 的前期规划阶段（暂不写代码，后续交由新模型实现）。规划以「页面与功能文件树（docs/03-site-tree.md）」为核心，先定清楚页面层级与功能，再反推底层数据与安全。近期决策精力有限，请协助承担主要的分析与整理工作：
- 优化目标：在 2 人团队长期可维护的前提下，控制页面总数与维护成本，并为二期功能（高级故事、代部署、双货币、站内 AI）提前留好位置；避免过度设计，也避免为图一时省事埋下返工隐患。
- 沟通方式：有明确工程共识的细节直接给出推荐方案，只把真正影响整体方向的关键问题提出来讨论，并标注默认推荐项，表述保持简洁清晰。
- 定稿要求：确定方案后，输出结构清晰、无歧义、可直接作为开发依据的 Markdown 文档。
- 检查模式：当要求审查另一份方案时，只指出会导致大返工、前后文档矛盾或安全风险的实质性问题；如果没有硬伤就直接说明通过，不必硬凑修改意见。

项目公开仓库：https://github.com/Raricy-dev/Raricy-2.0
核心文档直链（若当前工作区已导入对应文件则直接阅读，未导入或需最新内容时请通过以下链接读取）：
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/DESIGN.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/01-raricy2-brief.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/02-raricy1-reusable-assets.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/03-site-tree.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/04-stack-and-schema.md（阶段 3 定稿后生效）
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/05-sandbox-and-security.md（阶段 4 定稿后生效）
```

---

## 附 2：阶段 1 方向发散指令（同 Issue #1）

```text
请先阅读以下 4 份项目文档（若当前工作区已导入对应文件则直接阅读，否则请通过链接获取最新内容）：
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/DESIGN.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/01-raricy2-brief.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/02-raricy1-reusable-assets.md
- https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/03-site-tree.md

在正式敲定全站页面树和底层技术前，我们希望重新审视 01 简报和 03 初始页面树中的既有设想，避免被 1.0 的旧结构或常见社区模板局限。请直接指出当前页面结构中容易流于常规的假设，并结合「邀请制小规模社区、DESIGN.md 的视觉气质、单文件 HTML / Reactive MD / 故事 / 实时讨论」这些特点，提出若干更具辨识度、且 2 人团队长期可维护的核心产品机制或页面形态建议（最好说明它会落在哪一层页面或改变现有页面树的哪部分）。内容保持精炼，便于我们筛选出 1～2 个重点方向。
```
