---
name: modern-web-guidance-zh
description: "Google Modern Web Guidance 中文版：现代 HTML/CSS/前端 JS 最佳实践。做网页、UI 组件、表单、dialog/popover、暗色模式、动画、性能或无障碍时，先用这个，不要凭旧经验写代码，也不要动不动加库。不适用于后端、基础设施、CI 和工具链配置。"
---

# Modern Web Guidance（中文版）

> 本技能是 [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) 的中文整理版，非官方出品。上游由 Chrome、Edge、Firefox、MDN 团队维护。内容有出入时，以上游英文原文为准。

核心思想：模型容易按训练数据里的旧代码写东西，为浏览器已经原生支持的功能再塞一堆 JS。优先用原生、Baseline 已支持的方案；平台确实做不到，才加库。

## 工作流程（写 UI 代码之前先做）

1. **先搜索。** 一个能力一次查询，2–5 个英文词，动词 + UI 对象，不带框架名和应用名。多个功能拆开搜。把隐含的组件说出来（“先确认一下” → 搜 `confirmation modal dialog`）。
   ```sh
   npx -y modern-web-guidance@latest search "light dismiss dialog"
   ```
2. **取指南。** 取匹配的指南，再加上对应的大类指南（`css`、`css-layout`、`html`、`performance`、`color`、`dark-mode` 等）。多个 ID 用逗号隔开。
   ```sh
   npx -y modern-web-guidance@latest retrieve "<id>"
   ```
   搜不到或结果弱：换具体的组件名词再搜一次，还不行就 `list --categories` / `list -c <name>` 浏览。实在没有，就直接做，不要硬套不相关的指南。
3. **对照指南检查**再交付：现代写法用上了、该有的 fallback 有了、没多加没要求的东西。总结里用一句话提一下 Modern Web Guidance 影响了哪部分代码。
4. **改造已有代码库**（只在用户要求整体现代化时用，不要拿它做单个功能）：
   ```sh
   npx -y modern-web-guidance@latest legacy-scan <path> --json
   ```
   每条发现对照它的 keepWhen/dropWhen 标准核实，误报直接丢；改之前先取对应指南，改完再扫一遍。legacy-scan 只覆盖约 20% 的目录；0 条发现不等于完全合规；安全的 fallback 也会被扫出来，不要为了凑 0 把代码改坏。

需要 Node 22+。有 pnpm 就优先 `pnpx`。放行命令只放 `npx -y modern-web-guidance@latest *`，不要放行裸 `npx *`。

## 浏览器支持规则

- Baseline Widely Available（广泛可用）：直接用，不用 fallback。
- 还没到 Widely Available：按指南给的 fallback 做（特性检测 + 轻量降级，不要上重型 polyfill），除非用户定了支持策略。用户定了（比如 “Safari 17.4+”“不要 polyfill”），就按指南里的 Baseline 日期判断。
- 在框架里要适配，不要删：新属性（`popover`、`commandfor`、`interestfor`）用类型断言透传，不要因为类型报错就去掉；SSR 时守卫 `window`/`HTMLElement`；每个实例的 ID 和 `anchor-name` 用 `useId()` 生成；`:root` 和 `@starting-style` 保持顶层、不加作用域。

## 核心规范与实操规则

### UX 体验

- 状态切换用原生做平滑：View Transitions（同文档和跨文档）、`@starting-style` + `transition-behavior: allow-discrete` 做进出场动画、滚动驱动动画代替 scroll 监听。
- 内容优先，减少噪音。按设备形态和输入方式（触摸 / 键盘 / 鼠标）适配，不只是看视口宽度。
- 顶层 UI 用原生的：模态框用 `<dialog>`（`showModal()`、`closedby`），菜单和提示用 Popover API（`popover`、`popover="hint"`），定位绑定用 Anchor Positioning。不要手写焦点陷阱、点外部关闭和 z-index 堆叠。

### CSS 与布局

- 布局：Grid + subgrid、Flexbox；组件级响应式用容器查询（size / style / scroll-state），媒体查询只管页面级。内在尺寸用 `min()`、`max()`、`clamp()`、`fit-content`，配 `aspect-ratio`；逻辑属性（`margin-inline`、`padding-block`）优先，除非明确不能在 RTL 下翻转。
- 层叠：开头声明 `@layer reset, base, theme, components, utilities;`；`:where()` 写容易被覆盖的默认值；不要靠 BEM 堆特异性，不要全局 reset。用嵌套和 `@scope` 代替长选择器链。
- 能用选择器就别用 JS 状态：`:has()`、`:is()` / `:where()` / `:not()`、`:focus-visible`、`:focus-within`、`:user-valid` / `:user-invalid`。
- 颜色：`oklch` / `oklab`、`color-mix(in oklab, …)` 调色（不要在 `oklch` 里和中性色混合）、`light-dark()`、相对颜色语法；用 `accent-color` 给原生控件上品牌色，不要重造控件。
- 排版：标题 `text-wrap: balance`，正文 `pretty`，`line-clamp` 截断，`clamp()` 做流式字号；尊重系统字号（用 rem）。
- 动效：动画 transform / opacity 和内在尺寸（`interpolate-size`、`calc-size()`）；独立变换属性（`translate`、`rotate`、`scale`）；一律受 `prefers-reduced-motion` 约束。

### HTML 与 DOM

- 语义元素优先（`header`、`nav`、`main`、`article`、`details`/`summary`、`dialog`、`search`）；ARIA 只补原生语义覆盖不到的缺口。
- 表单控件用原生的，`type`、`autocomplete`、`inputmode`、`enterkeyhint` 写对；支持时用可定制 `<select>` 和 `field-sizing: content`，不要上 JS 控件。
- Web Components：声明式 Shadow DOM、表单关联自定义元素、`::part()` 样式钩子——只在组件边界真实存在时用。
- 模态框背后的内容用 `inert`；可被查找的折叠内容用 `hidden="until-found"`。

### JavaScript 与 API

- 平台 API 优先于库：`AbortController` / `AbortSignal.timeout()`、`structuredClone()`、`Intl.*`（含 `Intl.DurationFormat`）、日期用 Temporal、插入 HTML 用 Sanitizer API / Trusted Types、异步剪贴板、Navigation API、`scheduler.yield()` 切分长任务。
- 观察者代替轮询和 scroll 处理：IntersectionObserver、ResizeObserver、MutationObserver。
- 日期时区、HTML 消毒、passkey/WebAuthn 是“先查指南”类话题——实现之前先搜。

### 性能（CWV：LCP、INP、CLS）

- 图片：尺寸和格式选对；只有 LCP 图片用 `fetchpriority="high"` + preload；首屏以下 `loading="lazy"`；写明尺寸或 `aspect-ratio` 防 CLS；`image-set()` 给不同分辨率版本。
- 重活和屏外活往后放：`content-visibility: auto`、视频音频懒加载、speculation rules / prerender 预渲染大概率的下一页、后台请求降优先级。
- INP：长任务切分（`scheduler.yield()`），事件处理保持轻，复杂布局避免 layout thrash。
- 少发 JS：静态优先（Astro 式 islands），只给交互部分注水。

### 无障碍

- 一切可键盘操作；`:focus-visible` 焦点环可见，绝不 `outline: none` 又不给替代。
- 错误反馈同步：`aria-invalid` 跟 `:user-invalid` 对齐，读屏用户和普通用户一样，交互之后才听到错误。
- 生成内容（`::before` / `::after`）要给 alt 文本，纯装饰给空 alt。
- 尊重 `prefers-reduced-motion`、`prefers-contrast`、forced-colors 模式（边框和状态必须活下来：用带系统色的 `border` / `outline`，不要只靠阴影和背景）；`color-scheme: light dark` 让滚动条和表单控件跟主题走。
- 触摸目标和文字对比度在两种主题下都达标；文字色和背景色成对设置，不要透明背景文字落在错误的 Canvas 颜色上。

### 表单

- `autocomplete` token 写对（登录 / 注册 / 支付都有专门指南，先取）；错误样式用 `:user-invalid`（不要一加载就 `:invalid` 飘红）；先用 `accent-color` + CSS 给原生控件上色，再考虑自定义组件；自适应尺寸字段给 min/max 上限。

### 暗色模式与主题

- `:root` 上 `color-scheme: light dark`，`light-dark()` 或自定义属性做设计 token；默认跟 `prefers-color-scheme`，手动切换要持久化。浏览器 UI 也一起主题化（`theme-color`、`scrollbar-color`）。
- 设计 token 用自定义属性；密度和主题变体靠容器 style 查询或开关上的 `:has()` 响应，不要 JS class 乱炖。

## 上线前 checklist

- [ ] 写代码前搜过、取过相关指南；没有为原生能力加库
- [ ] 语义化 HTML；dialog / popover / anchor positioning 用原生的，焦点管理好，Esc 和点外部关闭都行
- [ ] 容器查询 + 内在尺寸做响应式；窄屏宽屏、触摸键盘都测过
- [ ] `color-scheme` 设了；浅色深色都看过；两种主题对比度都过
- [ ] 尊重 `prefers-reduced-motion`；view transitions 不弄坏导航
- [ ] `:focus-visible` 焦点环可见；forced-colors 不吞边框和状态
- [ ] LCP 图片优先加载，首屏以下媒体懒加载，尺寸预留好（无 CLS），长任务切分了
- [ ] 表单：label、`autocomplete`、`inputmode` 齐全，`:user-invalid` 错误能被无障碍播报
- [ ] 非 Baseline 特性做了特性检测 + 指南的轻量 fallback
- [ ] 改造老站时跑过 legacy-scan；发现逐条核实过，不是盲改
