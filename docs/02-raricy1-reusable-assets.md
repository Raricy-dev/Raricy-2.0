# Raricy 1.0 可复用资产清单与工程避坑手册（2.0 搬家参考）

> 本文件提炼自 Raricy 1.0 现有代码仓库的真实结构，帮助规划 2.0 时准确判断「哪些可以直接搬、哪些稍改即用、哪些历史坑必须彻底丢掉」。

---

## 1. 1.0 现行技术栈基线

- **框架**：Next.js 15 App Router + React 19 + TypeScript 5.7
- **样式**：原生 SCSS（`sass`），无 Tailwind，统一由 `src/styles-scss/main.scss` 按层级 `@use` 汇聚
- **ORM / 数据库**：Prisma 6 + SQLite（手写 SQL 迁移脚本 `scripts/migrate.mjs`，不用 `prisma migrate`）
- **实时服务**：同仓 `services/realtime/` 独立进程 + 主站进程内 SSE（`chat-bus.ts` / `topbar-bus.ts`）
- **富文本与交互文章**：`marked` + `dompurify` + `reactive-md`（支持交互式文档）+ CodeMirror 6 编辑器
- **图标与图片**：`lucide-react`、`sharp`、`@twemoji/svg` + 自有黄脸表情集
- **测试体系**：Vitest（单测 + 静态守卫 `guards` + 迁移校验）+ Playwright（E2E）

> **结论**：如果 2.0 延续 **Next.js 15 + React 19 + TS + Prisma + SCSS**，下面列出的高价值 UI、动效与纯逻辑模块几乎可以**直接拷贝复用**，春节前 5 周上线压力会骤降。

---

## 2. 可直接搬走的高价值资产（已打磨完成）

### A. 设计系统与基础动效层（100% 复用）
- **唯一设计主规范**：`DESIGN.md`（同步放入本笔记本的 `03-DESIGN.md`）
- **样式真相源**：
  - `src/styles-scss/base/_root.scss`（全站 `--color-*` 令牌、浅/深色、3 束品牌蓝光、安全区、View Transitions）
  - `src/styles-scss/abstracts/_variables.scss`、`_breakpoints.scss`、`_mixins.scss`（按钮 5 档配方、字段表面、同壳展开、44px 触控热区、吸顶渐隐蒙版、容器阶梯）
  - `src/styles-scss/base/_fonts.scss` + `public/static/fonts/`（自托管 `Kumbh Sans`、`Outfit`、`JetBrains Mono`、`Raricy Numeric`）
  - `src/lib/motion.ts`（`MOTION_MS = 720` / `FEEDBACK_MS = 240`）
- **全局体验基础设施**：
  - `SmoothWheelScroll.tsx`（整页 + `[data-smooth-scroll]` 局部容器指数阻尼平滑滚轮）
  - `Scrollbars.tsx` + `layout/_scrollbar.scss`（全局与局部自绘无边框悬浮滚动条，已修复缩容死锁）
  - `useExitTransition.ts`（`usePresence` 对称退场保活 Hook）
  - `RouteProgress.tsx` + `ReadingProgress.tsx`（顶沿发光 GPU 丝滑进度条）
  - 多波雾化主题切换（`public/static/js/core/base.js`）
- **通用 UI 原语**：
  - 弹窗与确认：`Modal.tsx`、`ModalOverlay.tsx`、`ConfirmModal.tsx`、`ConfirmDialogHost.tsx`、`confirm.ts`、`toast.ts`
  - 加载与空态：`RaricyLoader.tsx`、`ButtonSpinner.tsx`、`EmptyState.tsx`、`PageStage.tsx`、`SubShellPendingRegion.tsx`、`InlinePendingRegion.tsx`
  - 表单与媒体：`ExpandSelect.tsx`、`PasswordInput.tsx`、`MediaDropZone.tsx`、`ImageLightbox.tsx`、`CopyButton.tsx`、`ProseCodeCopy.tsx`、`Avatar.tsx`、`PageHeader.tsx`、`SitePager.tsx`

### B. 刚重设计打磨完毕的重量级业务模块（轻改即用）
1. **世界聊天区（`src/app/chat/*` + `_chat.scss`）**
   - 完整实现：1140px 双栏工作台、侧栏折叠 720ms 镜面过渡、全部/未读筛选与 WAAPI FLIP 重排、单轨中轴时间胶囊、头像分组、桌面锚角绽放菜单、移动端原生抽屉手势 + 滑动回复 + 350ms 长按 Bottom Sheet + 软键盘协同 + 双端合规表情面板、RMD 预取防滚动跳变、闭式临界阻尼弹簧滚底。
   - **搬迁改造点**：只需把 `QuoteBlogModal` / `blogId` 泛化为 `WorkQuote`（引用任意 `Work`），去掉商城气泡皮肤依赖（如一期不做）。
   - *附赠彩蛋*：1.0 已有 `chat-generation-reducer.ts` / `chat-generation-shared.ts` 聊天流式生成预览状态机，二期接站内 AI 对话可直接复用。
2. **分支舱评论系统（`CommentSection.tsx` + `RichComposer.tsx` + `_comments.scss`）**
   - 已具备：分支舱二级折叠与同心高亮、多条置顶、`RichComposer`（支持图床插图、黄脸表情 `StickerPicker.tsx`、`@提及` `MentionInput.tsx`、引用作品）、评论点赞、匿名化名评论。
   - **搬迁改造点**：把后端 `BlogComment` 升级为多态 `Comment(targetType, targetId)`，即可同时服务「作品详情页」与「论坛/树洞」。
3. **正文与交互渲染管线**
   - `src/lib/rich-text.ts`（`marked → DOMPurify → 后处理` 统一安全管线）
   - `src/lib/reactive/`（Reactive MD 交互文章渲染与编译隔离）
   - `src/styles-scss/components/_markdown-body.scss`（含行内代码胶囊、行内用户名片胶囊 `a.rich-user-ref`、代码块复制等）
   - `MarkdownEditor.tsx`（CodeMirror 6 编辑器）
4. **通知中心（`NotificationItems.tsx` + `_notifications.scss` + `notification-service.ts`）**
   - 已完成视觉重设计（清透蓝微染未读卡、类型筛选、一键已读、顶栏红字毛玻璃角标）。

### C. 可直接抽取复用的服务端纯逻辑
- **邀请码与账号安全**：`invite-code.ts`、`member-invite-service.ts`、`account-service.ts`（JWT + `sessionVersion` 立即失效机制）、`password.ts`、`rate-limit.ts`、`request-ip.ts`（严格只信反代覆盖的 `X-Real-IP`）。
- **图床与文件安全**：`image-sniff.ts`（纯字节嗅探图片真实格式，零依赖）、`image-upload.ts`、`image-client.ts`、`http-cache.ts`（ETag / 条件请求）。
- **云剪贴板**：`clipboard-service.ts`、`clipboard-query.ts`、`clipboard-limits.ts`（代码精简干净，几乎原样搬入官方工具区）。
- **匿名化名机制**：`anon-identity.ts`（同一帖内每人按首次发言先后分配原子递增 `anonSeq`，由纯函数映射稳定化名，删评不漂移，底层保留真实 `authorId` 用于风控与自删——**非常适合 2.0 树洞/匿名评论**）。

---

## 3. 1.0 验证过非常对、2.0 务必沿用的设计模式

1. **匿名评论的原子发号表**（1.0 `BlogAnonIdentity` + `anonSeq`）：
   - 只用可空 `anonSeq` 表达是否匿名（不额外加 `isAnonymous` 布尔列，杜绝状态矛盾）；
   - `(targetType, targetId, userId)` 唯一索引 + 原子序号分配，确保同一人在同一帖里永远同号且不因删评改名；真实 `authorId` 仍落库但对外出口严格屏蔽，不泄露到通知或审计。
2. **跨实体引用松耦合**（1.0 `Comment.imageId / quoteBlogId`）：
   - 评论或帖子引用图片/作品时，不加会阻塞删除的强外键约束，读路径批量解析，若被引用物软删/隐藏则优雅降级为占位态。
3. **装扮/权益的“权威持有 + 装备副本”分离**（1.0 `UserFrame` + `User.equippedFrameKey`）：
   - 2.0 用户称号建议完全照搬：`Title`（定义）+ `UserTitle`（持有关系与来源/有效期）+ `User.equippedTitleId`（快速展示冗余列，写入收口到唯一 Service）。
4. **不可逆状态变更有账可查**（1.0 `BlogVisibilityLog`）：
   - 作品从私密/未列出转为公开时记录审计日志，后续排查与合规省心。
5. **货币精度整数化**（1.0 `User.driedFish` 踩坑修正）：
   - 二期双货币**严禁使用浮点数**，必须用整数最小单位 + 独立流水账本（`postEntry` 单入口事务写账 + 幂等键）。
6. **轻静守卫替代笨重检查**（1.0 `npm run guards` 经验）：
   - 用少量脚本守住结构红线（如密钥检查、文档/索引一致性、敏感出口不泄露匿名作者），但**纯样式不写截图快照测试或样式正则守卫**。

---

## 4. 1.0 踩过的坑（2.0 必须趁重写彻底甩掉）

| 1.0 痛点 | 2.0 规避方案 |
| --- | --- |
| **烟囱式内容表与页面**：博客、故事、玩具、工具各自建表和页面，累积出 140+ 路由与 60+ 独立页面 SCSS，维护失控 | 全站收敛为 **1 个统一 `Work` 主表 + 4 套标准页面壳**（错峰流画廊壳 / 统一作品详情壳 / 论坛与聊天社区壳 / 极简工具与设置壳），严禁每加一个小功能就另起一套页面风格 |
| **历史局部时钟包袱（`db-time.ts`）**：兼容早期 SQLAlchemy 写库格式导致大量日期兼容代码与 Unix 毫秒规整坑 | 2.0 全新数据库**从第 1 行起全存标准 UTC 时间戳**，只在前端展示层做本地时区格式化 |
| **SQLite 并发写锁与能力天花板**：单机轻便，但在多表并发写入、全文检索同步、JSON 字段查询、未来 AI 向量检索上都很别扭 | 慎重评估是否在 2.0 **起步即切 PostgreSQL**（单机 Docker 部署成本极低，一次解决并发、JSONB、全文索引、未来 `pgvector`） |
| **第三方 iframe 与用户代码缺乏沙箱隔离设计**：1.0 仅托管官方内建小游戏，未面对任意用户上传 HTML 的 XSS / 同源窃取风险 | 2.0 的单文件 HTML 作品**从第一天落独立沙箱域 + Host-Only 主站 Cookie + 严禁同域混用 `allow-scripts` 与 `allow-same-origin`** |
| **SCSS 同特异性 `@use` 隐性顺序依赖**：1.0 `main.scss` 存在 10 条顺序决胜链，页面覆写容易互相打架 | 2.0 从头建立清晰的**作用域命名空间 + 组件优先于页面**规范，绝不覆写全局通用控件基类 |
| **后台与工具入口碎片化**：1.0 管理页分散在 `/admin/*`、`/image/admin`、`/audio/admin`、`/audit` | 2.0 所有管理动作收拢到单一极简 `/admin` 壳下，前期只保留核心风控与邀码/称号管理 |
