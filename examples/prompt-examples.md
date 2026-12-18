# 提问例子

装好 skill 之后，直接这样跟 agent 说就行。它会先查上游指南，再按规范写。

## 弹窗和菜单

> 给我做一个删除确认弹窗：点外部能关，Esc 能关，焦点要在弹窗里循环，不要加库。

预期做法：原生 `<dialog>` + `showModal()`，`closedby` 控制关闭方式，不手写焦点陷阱。

> 做一个用户头像下拉菜单，贴着头像定位，点别处关闭。

预期做法：Popover API + Anchor Positioning，不手写定位和 z-index。

## 表单

> 这个注册表单一打开就飘红，改成用户填过之后才报错。邮箱、密码的自动填充也要对。

预期做法：`:user-invalid` 代替 `:invalid`，`autocomplete` token 写对，`aria-invalid` 同步。

## 暗色模式

> 给网站加暗色模式：默认跟系统，能手动切，刷新不丢。滚动条和表单控件也要跟上。

预期做法：`color-scheme: light dark` + `light-dark()` 或设计 token，切换状态持久化。

## 动画

> 页面切换想要平滑过渡，列表项进场要有动画。用户开了减动效就别动。

预期做法：View Transitions + `@starting-style`，全部受 `prefers-reduced-motion` 约束。

## 性能

> 首页 LCP 太慢，图片还老是把布局顶来顶去，修一下。

预期做法：LCP 图片 `fetchpriority="high"`，屏外图片懒加载，图片写明尺寸或 `aspect-ratio` 防 CLS。

## 改造老站

> 把这个项目按现代 Web 规范整体改造一遍，先扫一遍告诉我哪些该改。

预期做法：`legacy-scan` 扫描，逐条核实发现，取指南后再改，改完复扫。
