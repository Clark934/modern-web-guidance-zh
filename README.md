# Modern Web Guidance 中文版

> Google 现代 Web 规范的中文整理版，做成 coding agent 能直接用的 skill。

**English:** A Chinese adaptation of [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance), packaged as a skill for coding agents. It teaches your agent to prefer native, Baseline-supported HTML/CSS/JS over legacy patterns and heavy libraries: native `<dialog>` and Popover, container queries, `color-scheme: light dark`, View Transitions, `:user-invalid` form validation, `prefers-reduced-motion`, LCP/CLS/INP performance basics, and a pre-ship checklist. This is a community translation, not an official Google project. For the source of truth, see the upstream repo.

## 这是什么

[Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance) 是 Google Chrome、Edge、Firefox、MDN 团队维护的现代 Web 开发规范，覆盖几百个现代 Web 特性和真实用例。它解决一个具体问题：AI 模型容易按训练数据里的旧代码写东西，为浏览器已经原生支持的功能再塞一堆 JS 和库。

这个仓库把它的核心规范整理成中文，做成一个 skill 文件。装进你的 coding agent 之后，agent 写网页、UI 组件、表单、弹窗、暗色模式、动画之前，会先按规范查、再动手，而不是凭旧经验写。

**注意：这是中文整理版，不是 Google 官方出品。** 内容有出入时，以上游英文原文为准。

## 里面有什么

- [`SKILL.md`](SKILL.md)：技能本体。工作流程（先搜指南、再取指南、对照检查、改造老站用 legacy-scan）、浏览器支持规则、八大类实操规范（UX、CSS 与布局、HTML 与 DOM、JavaScript 与 API、性能、无障碍、表单、暗色模式）、上线前 checklist。
- [`examples/prompt-examples.md`](examples/prompt-examples.md)：几个可以直接用的提问例子。

## 怎么装

需要 Node 22+（agent 查上游指南时用 `npx modern-web-guidance`）。

### Claude Code

```sh
git clone https://github.com/Clark934/modern-web-guidance-zh.git
mkdir -p ~/.claude/skills/modern-web-guidance-zh
cp modern-web-guidance-zh/SKILL.md ~/.claude/skills/modern-web-guidance-zh/
```

### Codex / 其他支持 skill 的 agent

把 `SKILL.md` 放进 agent 的 skills 目录即可，目录名用 `modern-web-guidance-zh`。不同工具路径不一样，原则一样：一个文件夹，里面一个 `SKILL.md`，文件头有 `name` 和 `description`。

### 不支持 skill 的 agent

直接把 `SKILL.md` 的内容贴进系统提示或项目规则文件（如 `AGENTS.md`、`.cursorrules`）也行，它本身就是一份完整的规范清单。

### 上游 CLI（查完整指南）

skill 里的工作流程会让 agent 用上游 CLI 搜和取完整指南：

```sh
npx -y modern-web-guidance@latest search "light dismiss dialog"
npx -y modern-web-guidance@latest retrieve "<id>"
npx -y modern-web-guidance@latest legacy-scan <path> --json
```

## 怎么用

装好之后正常提需求就行，agent 会自己触发这个 skill。比如：

- “给我做一个确认弹窗，点外部能关。”
- “这个表单校验一加载就飘红，改一下。”
- “给网站加暗色模式，跟系统走，也能手动切。”
- “把这个老页面按现代规范改造一遍。”

更多例子见 [`examples/prompt-examples.md`](examples/prompt-examples.md)。

## 核心原则（速览）

1. **原生优先。** dialog、popover、anchor positioning 用浏览器原生的，不要手写焦点陷阱和 z-index 堆叠。
2. **先查再写。** 写 UI 之前先搜上游指南，不要凭记忆。
3. **Baseline 分级。** 广泛可用的直接用；还没到的按指南做轻量 fallback，不要上重型 polyfill。
4. **组件级响应式。** 容器查询管组件，媒体查询只管页面。
5. **两种主题都测。** `color-scheme: light dark` + `light-dark()`，对比度浅色深色都过。
6. **尊重用户设置。** `prefers-reduced-motion`、forced-colors、键盘焦点环，一个不能少。
7. **性能是功能。** LCP 图片优先、屏外懒加载、尺寸预留防 CLS、长任务切分。

完整规则和 checklist 在 [`SKILL.md`](SKILL.md)。

## 致谢与来源

- 上游项目：[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance)，由 Chrome、Edge、Firefox、MDN 团队维护。所有规范内容的功劳归上游。
- 本仓库只做中文整理和 skill 化封装，不代表 Google，也不代表上游团队。

## 许可证

本仓库的中文整理部分使用 [MIT 许可证](LICENSE)。上游内容版权归其作者，遵循上游仓库的许可证。

## 参与

翻译不准、规范过时、想补例子，欢迎开 issue 或 PR。改规范内容之前，先对照上游原文。
