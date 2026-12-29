# 开源设计与前端项目索引

以下是适合研究设计系统、组件、动效与界面实现的项目入口。此清单是学习起点，不代表实时维护评级。研究时请打开官方仓库，核实最近提交、发布版本、Issue 活跃度、文档和许可证。

## 组件与设计系统

### shadcn/ui
- 仓库：https://github.com/shadcn-ui/ui
- 文档：https://ui.shadcn.com/
- 学习重点：组件组合、设计令牌、可定制组件、代码组织和文档示例。
- 研究问题：组件如何兼顾默认体验与项目级定制？示例如何展示真实用法？

### Radix Primitives
- 仓库：https://github.com/radix-ui/primitives
- 文档：https://www.radix-ui.com/primitives
- 学习重点：无样式交互原语、键盘操作、焦点管理、弹层和可访问性。
- 研究问题：复杂交互的行为规范如何与视觉样式解耦？

### Headless UI
- 仓库：https://github.com/tailwindlabs/headlessui
- 文档：https://headlessui.com/
- 学习重点：无头组件、交互状态和 Tailwind CSS 组合。
- 研究问题：如何让组件提供可靠行为，同时保留视觉自由度？

### USWDS
- 仓库：https://github.com/uswds/uswds
- 文档：https://designsystem.digital.gov/
- 学习重点：完整设计系统、内容规范、可访问性和政府服务界面。
- 研究问题：如何将规范落实到可复用组件和真实页面？

### Carbon Design System
- 仓库：https://github.com/carbon-design-system/carbon
- 文档：https://carbondesignsystem.com/
- 学习重点：企业级组件、数据密集型界面、设计语言和组件状态。

## 动效与交互

### Motion
- 仓库：https://github.com/motiondivision/motion
- 文档：https://motion.dev/
- 学习重点：声明式动画、手势、布局动画、滚动相关动效和性能。
- 研究问题：怎样让动效自然且不干扰核心任务？

### React Bits
- 仓库：https://github.com/DavidHDev/react-bits
- 文档/演示：https://reactbits.dev/
- 学习重点：React 视觉组件、背景效果、文字效果和交互灵感。
- 使用提醒：把它作为组件研究和灵感来源，不要将所有效果同时堆叠到一个页面。

## CSS 与工具

### Tailwind CSS
- 仓库：https://github.com/tailwindlabs/tailwindcss
- 文档：https://tailwindcss.com/
- 学习重点：实用类设计、响应式变体、设计令牌与样式约束。

### Utopia
- 网站：https://utopia.fyi/
- 学习重点：流体排版与间距尺度，理解连续响应式尺寸，而不只依赖大量断点。

## 项目研究记录模板

复制以下字段为每个项目建立独立记录：
- 项目名称与官方仓库：
- 文档/演示地址：
- 研究日期：
- 当前版本或最近维护信息（现场核实）：
- 许可证（现场核实）：
- 主要用途：
- 设计层面值得学习的点：
- 实现层面值得学习的点：
- 适合采用的场景：
- 不适合采用的场景：
- 实际试用结果：
- 来源链接：

## 选择项目时的判断标准

1. 与当前问题是否相关？
2. 官方文档是否清楚、示例是否可运行？
3. 是否有真实使用场景，而不只是视觉演示？
4. 可访问性和响应式是否被认真处理？
5. 维护情况是否满足项目长期需求？
6. 许可证是否允许目标用途？
7. 引入依赖的体积、复杂度和维护成本是否合理？
