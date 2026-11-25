# AGENTS.md

本文件为在本仓库中协作的 AI 代理提供项目架构、开发工作流与代码/内容规范说明。

## 项目概览

**神無月雨's 魔導書**（`kannadukiame-notes`，部署域名 `https://notes.madoka.xx.kg`）是基于 Astro 与 Starlight 构建的个人中文技术笔记站点，主要收录网络代理、虚拟化、Linux 系统与个人家庭服务器（Homelab）的实践记录与排障文档。

- **框架与文档引擎**：Astro 7（静态构建）+ `@astrojs/starlight`
- **主题与样式**：`starlight-theme-rapide` + Tailwind CSS v4（`@tailwindcss/vite`）
- **图片优化**：`sharp`
- **语言与区域**：单语言简体中文（`root` locale，`lang: 'zh-CN'`，无多语言 URL 前缀）
- **包管理器与类型检查**：`pnpm`（Lockfile v9）+ 严格 TypeScript（`astro/tsconfigs/strict`）

## 开发命令

统一使用 `pnpm` 管理依赖与运行脚本，不要引入 `npm` 或 `yarn` 的 lockfile。

启动开发服务器时，优先使用后台模式：

```bash
pnpm astro dev --background
```

管理后台开发服务器：

```bash
pnpm astro dev status
pnpm astro dev logs
pnpm astro dev stop
```

常用构建与预览命令：

```bash
pnpm install        # 安装依赖
pnpm dev            # 前台启动开发服务器
pnpm build          # 构建静态站点至 dist/（修改配置、组件或文档后用于验证）
pnpm preview        # 预览构建产物
```

## 目录结构与核心模块

```text
├── astro.config.mjs                # Astro / Starlight 核心配置（站点信息、Logo、侧边栏、主题插件、Tailwind）
├── tsconfig.json                   # TypeScript 严格配置及 @assets/* 路径别名
├── .prettierrc                     # Prettier 格式化规则
├── public/                         # 原样拷贝的静态资源（如 favicon.svg）
└── src/
    ├── content.config.ts           # Content Collections 定义（docsLoader / i18nLoader）
    ├── assets/                     # 站点 Logo、首页 Hero 亮/暗色 SVG 及文章配图
    │   └── img/<topic>/            # 笔记配图目录（按主题/文章分子目录）
    ├── components/
    │   └── NotesOverview.astro     # 首页“魔導書藏书统计”与“最近更新笔记”组件
    ├── content/
    │   ├── docs/                   # 笔记正文目录（index.mdx 为 splash 首页，其余按顶级分类分目录）
    │   └── i18n/zh-CN.json         # Starlight 中文 UI 文案覆盖（当前为空对象）
    ├── lib/
    │   └── notes.ts                # 笔记集合聚合、字数估算、Git/mtime 更新时间提取与分类映射
    └── styles/
        └── custom.css              # Tailwind v4 与 Starlight / Rapide 分层样式及语义令牌
```

## 笔记内容规范

### 目录与文件命名

- 顶级分类目录与文章文件名统一使用小写 `kebab-case`（如 `src/content/docs/network-proxy/honk.mdx`、`src/content/docs/linux/openwrt.mdx`）。
- 优先使用 `.mdx` 格式，便于按需引入 `@astrojs/starlight/components` 中的组件（如 `Tabs`、`TabItem`、`Steps`）。

### Frontmatter 约定

正文笔记保持精简 Frontmatter：

```yaml
---
title: 笔记标题
description: 简短概括本文记录的技术内容或排障背景。
---
```

- `description` 会同时用于页面 SEO 与首页最近更新列表摘要；如省略则会由 `src/lib/notes.ts` 回退截取正文首段。
- 更新时间由 Starlight `lastUpdated: true` 与 `src/lib/notes.ts` 自动读取（优先级：Frontmatter `lastUpdated` > Git 提交历史 > 文件 `mtime`），通常无需手动维护。
- 未完成的草稿可设置 `draft: true`，会自动从首页统计与最近更新中排除。

### 新增顶级分类时的同步步骤

在 `src/content/docs/` 下新建顶级主题目录时，需同步完成以下配置：

1. 在 `astro.config.mjs` 的 `sidebar` 中注册对应分组，使用 `autogenerate: { directory: '<目录名>' }`。
2. 在 `src/lib/notes.ts` 的 `CATEGORY_MAP` 中添加**与顶级目录名完全一致**的键，并指定中文 `label` 与色调 `tone`（`green` / `blue` / `orange` / `purple`），否则首页统计会回退为自动首字母大写的英文目录名。

### 图片与写作风格

- 笔记配图统一存放在 `src/assets/img/<topic>/`，在文档中通过 `@assets/img/<topic>/<filename>` 引用，利用 Astro 内置资源管线优化。
- 站点 Logo 与首页 Hero SVG 存放在 `src/assets/` 根目录，明暗双色成对维护（`*-dark.svg` / `*-light.svg`）。
- 正文使用简体中文，善用 Starlight 指令块（`:::note`、`:::tip`、`:::caution`）、代码块语言标注及 Expressive Code 行高亮；涉及外部资料时可在文末提供 `## 参考链接`。

## 样式与组件规范

- **保持 CSS Cascade Layers 顺序**：`src/styles/custom.css` 显式声明了 `@layer base, starlight, rapide, theme, components, utilities;`，并仅导入 `tailwindcss/theme.css` 与 `tailwindcss/utilities.css`（刻意省略 Tailwind Preflight 以免破坏 Starlight 与 `starlight-theme-rapide` 样式）。**不要**改为 `@import 'tailwindcss'`。
- **使用语义化主题令牌**：编写 Tailwind 样式时优先使用 `custom.css` 中 `@theme inline` 映射的变量（如 `bg-ui-bg`、`border-ui-border`、`bg-surface-subtle`、`text-heading`、`text-body`、`text-muted`、`text-faint`、`text-accent-bright` 及 `tone-green/blue/orange/purple` 系列），避免硬编码颜色，确保亮/暗主题与 `starlight-theme-rapide` 一致。
- **暗黑模式变体**：暗色样式通过 `[data-theme=dark]` 触发（已在 `custom.css` 配置 `@custom-variant dark`）。
- **隔离 Markdown 排版样式**：嵌入 `.mdx` 的自定义 Astro 组件（如 `NotesOverview.astro`）最外层容器需添加 `not-content` 类名，避免被 Starlight 正文样式影响。

## 代码风格与验证

- 遵循 `.prettierrc`：单引号（`singleQuote: true`）、省略分号（`semi: false`）、ES5 尾随逗号（`trailingComma: "es5"`）；`*.mdx` 保持 `proseWrap: "preserve"`，不要自动折行改写中文段落。
- TypeScript 遵循 `astro/tsconfigs/strict`；引用 `src/assets/` 时可使用 `@assets/*` 别名。
- 仓库未配置 ESLint / Biome 或 CI 工作流；完成代码、配置或文档修改后，应运行 `pnpm build` 确认类型、Content Collections Schema 与静态构建均正常通过。

## 参考文档

修改相关功能前可查阅官方文档：

- Astro 文档：https://docs.astro.build
  - [路由与页面](https://docs.astro.build/en/guides/routing/)
  - [Astro 组件](https://docs.astro.build/en/basics/astro-components/)
  - [Content Collections](https://docs.astro.build/en/guides/content-collections/)
  - [样式与 Tailwind](https://docs.astro.build/en/guides/styling/)
- Starlight 文档：https://starlight.astro.build
  - [侧边栏与导航](https://starlight.astro.build/guides/sidebar/)
  - [内置组件](https://starlight.astro.build/components/using-components/)
  - [自定义 CSS 与主题](https://starlight.astro.build/guides/css-and-tailwind/)
- 主题插件：[starlight-theme-rapide](https://starlight-theme-rapide.vercel.app/)
