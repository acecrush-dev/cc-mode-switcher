# Plan: docs 下载页增补 macOS「已损坏」红字提示（xattr -cr）

- Status: approved
- Author: Planner 会话（claude / cc-plan），2026-08-27
- Refs: 用户请求 2026-08-27（docs install notes 增加 macOS 红字 xattr 提示，否则报 damage 无法使用）；`worker_output.md` 末条「Docs tips + macOS xattr — blocked」回执（要求先立 plan 再动工）
  - 编号说明：worker_output 曾口头提及 006/007，均未物化为文件；以本 README 索引为准，006 未占用，本 plan 取 006。

## 1. 背景与目标

应用未做代码签名分发。新版 macOS 对带隔离属性（quarantine）的下载文件策略收紧：部分用户打开 `.dmg` 安装后首次启动报「**应用已损坏，无法打开**」，直接卡死无法使用。现有 download 页 macOS 安装说明只覆盖了 Gatekeeper 的右键打开，没覆盖「已损坏」这一更硬的拦截。

目标：在 docs 下载页（en + zh）`## Install notes` / `## 安装说明` 的 macOS 小节增加**红字警示块**，给出 `xattr -cr` 清除隔离属性的命令，用户照做即可正常安装使用。

## 2. 现状

- `docs/download.md` / `docs/zh/download.md` 均有 Install notes → `### macOS`（两步：拖入 Applications + Gatekeeper 右键打开），无「已损坏」处置说明；en/zh 结构完全镜像。
- 全 docs 源码尚未用过 `::: danger` 容器或行内红字 span；VitePress `^1.6.4`（package.json devDependencies）默认主题自带 `::: danger` 容器与 `--vp-c-danger-1` CSS 变量，**无需改主题/配置**。
- `package.json` → electron-builder `productName: "CC-Mode-Switcher"`，故安装后应用真实路径为 `/Applications/CC-Mode-Switcher.app`（**连字符，无空格**），与用户给出的 dmg 文件名 `CC-Mode-Switcher-x.x.x-arm64.dmg` 命名一致。
- `guide/01-getting-started.md` 无安装步骤复述（已 grep 确认零命中），不涉及。

## 3. 方案

- **红色呈现** = `::: danger` 容器（红色标题 + 红框，VitePress 惯用、视觉最醒目）+ 容器内说明文字包 `<span style="color:var(--vp-c-danger-1, #e53935)">`（字面红字；CSS 变量带 `#e53935` 兜底，变量缺失也红；亮/暗主题均红）。
- **命令两段**：① 用户原话的 dmg 级命令（安装前在 Downloads 清隔离属性，从源头阻断）；② 已安装仍报损坏时对 `/Applications/CC-Mode-Switcher.app` 的同款命令（兜底）。命令一律放 fenced code block。
- **插入位置**：macOS 小节两步有序列表之后、`### Windows` 之前；en/zh 镜像插入。
- **占位符**照用户原话：`xxx` = 用户名、`x.x.x` = 版本号，红字文案里写明替换规则。
- 逐字稿（Worker 逐字复制，不得改写）在 `.cc-delivery/plan_output.md §4`。

## 4. 任务拆解

1. `docs/zh/download.md`：在 macOS 小节步骤 2 之后插入 zh 版 `::: danger` 红字块（逐字稿见 plan_output.md §4-1）。
2. `docs/download.md`：同位置插入 en 版红字块（逐字稿见 plan_output.md §4-2）。
3. 验证：`pnpm run docs:build` 全绿（容器嵌 code fence / 行内 HTML 不报错）；有 GUI 则 `pnpm run docs:preview` 目检红字，无 GUI 以 build 为准。
4. path-scoped commit（`docs/`）：`docs(download): add macOS damaged-app xattr tip (en+zh)`，仅含两个 download 页。
5. 收尾自退役：README 索引 006 行 → done + 一句话结果；`git mv plans/006-*.md plans/archive/`；path-scoped commit（`plans/`）：`chore(plans): retire 006 (docs xattr tip landed)`。

## 5. 不做的事 (Out of scope)

- 不改 Install notes 其余内容（Windows/Linux 小节、Gatekeeper 两步说明原文不动）。
- 不改 guide/ 系列页、`.vitepress/config.mts`（导航/主题不动）。
- 不动 `.vitepress/dist/` 产物（由部署流程重建）。
- 不做代码签名 / notarization 等工程改动（本 plan 纯文档）。
- 不动 `src/`、`scripts/` 任何文件。

## 6. 验收 (Acceptance)

- en/zh 两页 macOS 小节均出现红字警示块，含 `xattr -cr /Users/xxx/Downloads/CC-Mode-Switcher-x.x.x-arm64.dmg`（与用户原话逐字符一致）及 `/Applications/CC-Mode-Switcher.app` 兜底命令。
- 说明文字在亮/暗主题下均渲染为红色（danger 容器 + span 兜底色）。
- 文案明示因果：不执行 → 报「已损坏/damaged」→ 无法使用。
- `pnpm run docs:build` 全绿；docs commit 仅触达两个 download 页；收尾 commit 仅触达 `plans/`。

## 7. 风险与回滚

- 行内 HTML 被 markdown-it 判为 HTML 块原样输出 → span 内**只用纯文本**（禁 `**`、`` ` `` 等 markdown 语法），块级/行内两种解析路径输出一致；逐字稿已保证。
- `--vp-c-danger-1` 变量在主题升级后缺失 → span 写 `var(--vp-c-danger-1, #e53935)` 兜底，恒红。
- `.app` 路径写成带空格的 "CC Mode Switcher.app" → 以 electron-builder `productName` 为准必须连字符 `CC-Mode-Switcher.app`（plan_output.md §5 已再次标注）。
- 回滚：revert 两个 docs commit 即可，无其它耦合。
