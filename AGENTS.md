# UI 设计指南

> **设计类型**: App 设计（应用架构设计）
> **确认检查**: 本指南适用于可交互的应用/网站/工具。

> ℹ️ Section 1-2 为设计意图与决策上下文。Code agent 实现时以 Section 3 及之后的具体参数为准。

## 1. Design Archetype (设计原型)

### 1.1 内容理解

- **目标用户**: 运动拍摄用户、潜在客户、内容创作者、售后支持人员，需要查阅设备规格和使用说明
- **核心目的**: 清晰展示 XbotGo Falcon 产品信息，帮助用户快速获取技术参数和使用指导，减少咨询成本
- **期望情绪**: 专业、可信、清晰、易用
- **需避免的感受**: 杂乱、信息过载、廉价感、阅读困难

### 1.2 设计语言

- **Aesthetic Direction**: 延续 XbotGo Falcon 官网极简科技风，以白色为基底，品牌蓝作为交互高亮，强调信息层级和专业感
- **Visual Signature**: 干净留白 + 清晰文字层级 + 卡片式导航 + 折叠面板 + 柔和阴影
- **Emotional Tone**: 专业可靠 - 传递 AI 运动相机的技术质感，让用户信任设备规格信息
- **Design Style**: Muji 极简 — Falcon 支持中心以内容展示为核心，去除冗余装饰，通过留白和清晰层级提升可读性
- **Application Type**: Product Knowledge Base / Landing + Content - 面向公众的产品信息展示网站，包含管理后台

## 2. Design Principles (设计理念)

1. **内容优先**：技术参数和使用指导是核心，设计服务于内容可读性，避免装饰干扰阅读
2. **信息分层**：通过折叠面板默认隐藏细节，避免信息过载，用户按需展开查看
3. **专业可信**：简洁清晰的排版、足够的留白、恰当的对比，传递专业产品的信任感
4. **高效导航**：分类明确，支持搜索和快速定位，帮助用户快速找到所需信息

## 3. Color System (色彩系统)

**配色设计理由**：AI 运动相机产品需要建立专业信任感，选择沉稳的深蓝作为主色，参考 XbotGo Falcon 官网的配色风格，保持清爽干净的阅读体验。

### 3.1 主题颜色

| 角色               | CSS 变量               | Tailwind Class            | HSL 值    
| ------------------ | ---------------------- | ------------------------- | ---------- 
| bg                 | `--background`         | `bg-background`           | `hsl(0 0% 100%)`
| card               | `--card`               | `bg-card`                 | `hsl(0 0% 100%)`
| text               | `--foreground`         | `text-foreground`         | `hsl(220 20% 12%)`
| textMuted          | `--muted-foreground`   | `text-muted-foreground`   | `hsl(220 10% 45%)`
| primary            | `--primary`            | `bg-primary`              | `hsl(210 95% 45%)`
| primary-foreground | `--primary-foreground` | `text-primary-foreground` | `hsl(0 0% 100%)`
| accent             | `--accent`             | `bg-accent`               | `hsl(210 40% 96%)`
| accent-foreground  | `--accent-foreground`  | `text-accent-foreground`  | `hsl(220 20% 12%)`
| border             | `--border`             | `border-border`           | `hsl(220 15% 91%)`

### 3.2 Topbar/Header 设计策略（仅当使用顶部导航时定义）

**背景策略**：使用 `bg-background` 白色背景，底部添加 `border-border` 细线分隔，保持页面干净清爽

**文字与图标**：
- 默认态：使用 `text-foreground`，主标题加粗，导航项常规字重
- 激活态：使用 `text-primary` 高亮当前页面
- Hover 态：使用 `text-primary` 文字高亮，不使用背景色块干扰导航

**边框与分隔**：底部使用 `border-border` 1px 细线分隔导航与内容区

## 3.4 语义颜色（可选）

| 用途 | CSS 变量 | HSL 值 |
| ---- | -------- | ------ |
| success | `--success` | `hsl(145 65% 35%)` |
| success-foreground | `--success-foreground` | `hsl(0 0% 100%)` |
| warning | `--warning` | `hsl(38 95% 55%)` |
| warning-foreground | `--warning-foreground` | `hsl(220 20% 12%)` |
| destructive | `--destructive` | `hsl(0 80% 50%)` |
| destructive-foreground | `--destructive-foreground` | `hsl(0 0% 100%)` |

## 4. Typography (字体排版)

- **Heading**: 思源黑体 SC + 系统无衬线字体栈
- **Body**: 思源黑体 SC + 系统无衬线字体栈
- **字体导入**: 使用系统字体栈，不引入外部字体

```
Heading: "Source Han Sans SC", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif
Body: "Source Han Sans SC", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif
```

**字体层级规范**：
- 页面主标题: `text-3xl font-bold tracking-tight`
- 区块标题: `text-xl font-semibold`
- 分类标题: `text-lg font-medium`
- 参数名称: `text-base font-normal text-muted-foreground`
- 参数值: `text-base font-normal`，重要参数 `font-semibold`
- 辅助文字: `text-sm text-muted-foreground`

## 5. Layout Strategy (布局策略)

### 5.1 结构方向

**导航策略**：顶部固定导航栏 + 左侧边栏分类导航（技术参数详情页），理由：支持中心内容分类清晰，顶部主导航切换大板块，左侧边栏提供参数分类快速定位，符合 XbotGo Falcon 用户的浏览习惯。

**页面架构特征**：
- 主页：卡片式导航网格，突出产品展示和功能入口
- 内容页：左侧分类导航 + 右侧内容展示，二栏布局
- 管理页：分栏布局，左侧分类管理，右侧参数项管理，下方预览区

### 5.2 响应式原则

**断点策略**：
- 桌面端 (>1024px): 显示完整侧边栏 + 内容区
- 平板 (768px - 1024px): 侧边栏折叠为可展开抽屉
- 移动端 (<768px): 侧边栏完全折叠，顶部汉堡菜单触发，内容区全屏展示

**内容密度**：
- 桌面端：双栏布局，保持合理行高和留白
- 移动端：单列展示，增大点击区域，确保可点击元素 ≥ 48px

**容器最大宽度**：
- 主页：`max-w-6xl`
- 内容页：`max-w-7xl`（侧边栏 + 内容区）

## 6. Visual Language (视觉语言)

**形态特征**：
- 极简干净 — 直角设计（0-4px 圆角），细微阴影区分层级，去除不必要装饰元素
- 信息层级清晰 — 通过字重、颜色、留白建立清晰的阅读顺序
- 参数对齐展示 — 参数名称和值采用网格对齐，重要参数加粗突出

**装饰策略**：
- 极简设计，几乎不使用额外装饰元素
- 仅产品头部区展示产品主图，内容区通过排版和留白建立层次
- 导航卡片使用轻微阴影营造浮起感，不使用复杂背景

**动效原则**：
- 折叠/展开使用 200ms 平缓过渡，营造流畅体验
- 所有可交互元素（按钮、链接、卡片）都有明确的 hover 状态反馈
- 导航高亮切换即时响应，无延迟动画

**可及性保障**：

- 正文文字对比度 ≥ 7:1，远超 WCAG AA 标准（4.5:1），保障长时间阅读舒适度
- 大号标题对比度 ≥ 4.5:1，满足可及性要求
- 交互元素有明确的 hover/focus 反馈，焦点环清晰可见
- 语义化 HTML 结构，屏幕阅读器可正确识别内容层级
