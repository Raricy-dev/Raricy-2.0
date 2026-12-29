# Raricy 2.0 怎么一起做规划（大白话版）

最近咱俩精力都有限，而且还要等新模型来写代码。所以原则很简单：**费脑子的整理、想方案、查漏洞都交给 AI，咱俩只管「挑喜欢的点子」和「拍板做决定」。**

---

## 一、准备工作（5 分钟）

1. **我用 Gemini App**：建一个叫 `Raricy 2.0` 的 **笔记本**（日常指令可以直接写进笔记本，或者存成一个随时调用的 **Skill**）。
2. **你用 ChatGPT**：建一个叫 `Raricy 2.0` 的 **Project**。
3. **两边放一样的文件**：把仓库里的 `DESIGN.md` 和 `docs/` 里的文件放进去，再贴上文末的「日常指令」。
   - **用手机也完全行**：直接在添加来源时粘贴下面 4 个链接就行（电脑传过的话，手机会自动同步）：
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/DESIGN.md`
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/00-planning-workflow.md`
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/01-raricy2-brief.md`
     - `https://raw.githubusercontent.com/Raricy-dev/Raricy-2.0/main/docs/02-raricy1-reusable-assets.md`
4. **装个 GitHub App**：咱们用仓库的 **Issues**（就像 4 个单独的讨论帖）来留言拍板，回复会有通知，不会像微信聊天那样被刷没。

---

## 二、一共只做 4 步（慢慢来，不赶进度）

### 第 1 步：先打开脑洞，别被 1.0 框住（[Issue #1](https://github.com/Raricy-dev/Raricy-2.0/issues/1)）
1. 咱俩各自把文末的「脑洞指令」发给 Gemini 和 ChatGPT；
2. 把两个 AI 给的点子都粘到 **Issue #1** 下面；
3. 像逛菜单一样看一眼，只挑出 **1～2 个咱俩都觉得很酷的点子**（没感觉的直接跳过），记进 `docs/01-raricy2-brief.md`。

### 第 2～4 步：把最容易导致返工的 3 件事定死
按顺序来，有空就推一步（比如一周过 1 个，每次花 15 分钟）：

- **[Issue #2](https://github.com/Raricy-dev/Raricy-2.0/issues/2) → 存成 `docs/03-stack-and-schema.md`**：决定用什么技术、数据表怎么设计，顺便给二期功能留好位置。
- **[Issue #3](https://github.com/Raricy-dev/Raricy-2.0/issues/3) → 存成 `docs/04-sandbox-and-security.md`**：保证用户上传的 HTML 绝对安全、匿名评论不泄密，定好怎么部署和备份。
- **[Issue #4](https://github.com/Raricy-dev/Raricy-2.0/issues/4) → 存成 `docs/05-pages-and-build-rules.md`**：列清楚全站有哪些页面、怎么遵守 `DESIGN.md`，定好将来交给新模型写代码的规矩。

**每件事固定走 3 小步：**
1. **让 AI 先出方案**：让一边 AI 根据已有文档给出推荐做法，只把需要咱俩拿主意的几个关键问题贴到对应 Issue 里。
2. **咱俩抽空回一句话**：没意见就按 AI 推荐的来，只针对有分歧的地方聊两句。
3. **写定稿 + 另一家 AI 查漏**：让一边 AI 整理出最终文档，丢给另一家 AI 检查有没有硬伤（没大问题就直接通过）→ 存进仓库 `docs/` → 两边顺手把新文件传进各自的笔记本 / Project。

> **手机怎么存定稿进仓库？**
> - **直接存**：手机浏览器打开 `docs/` 目录 → 点右上角 `+` → `Create new file` → 粘贴内容保存；
> - **更偷懒**：直接把定稿贴在 Issue 最后一楼，等坐电脑前让本地 AI 一句话帮你存进去并推送。

---

## 三、全部定完后
`DESIGN.md` + `docs/01`～`05` 全部齐活后，等新模型上线，直接把仓库丢给它照着写代码就行。

---

## 附 1：日常指令（建 Gemini 笔记本/Skill、ChatGPT Project 时贴进去）

```text
我们是 2 人小团队，正在规划 Raricy 2.0（暂不写代码，等新模型落地）。最近精力有限，希望你帮我们扛起主要思考负担：
- 优化目标：2 人团队长期总维护成本最低、二期（高级故事/代部署/双货币/AI）零重写；不做大厂重型基建，也不为图省事埋返工雷。
- 沟通方式：有明确最佳实践的细节直接给出默认方案，只把真正需要我们拍板的关键分叉提出来并标注默认推荐，表达尽量精炼。
- 定稿输出：拍板后输出无歧义、可供编程 Agent 直接施工的 Markdown。
- 审稿模式：如果我让你审查另一份方案，只指正会导致大返工、跨文档冲突或安全事故的硬伤；没硬伤就直说通过，不硬凑建议。
```

---

## 附 2：第 1 步用的脑洞指令（Gemini 和 ChatGPT 各发一次）

```text
请先读完仓库里的 DESIGN.md、01-raricy2-brief.md 和 02-raricy1-reusable-assets.md。
我们很担心 2.0 的初始设想被 1.0 的惯性和传统大厂社区模板封死了。请跳过客套，直接挑战 01 简报里的默认假设：结合“邀请制小圈子 + 聪明山审美 + 原生单文件 HTML / Reactive MD / 故事 / 聊天”这手牌，提出几个真正反常规、让人眼前一亮、且 2 人团队扛得住维护成本的核心形态或灵魂机制。篇幅保持精炼好读，方便我们像逛菜单一样筛选出 1~2 个真正兴奋的方向。
```
