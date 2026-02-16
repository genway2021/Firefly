# Firefly 博客项目 - 项目结构文档

## 项目概述

**Firefly** 是一款基于 **Astro 5.17.2** 框架开发的现代化个人博客主题模板，集成了丰富的功能模块和高度可定制的界面。

- **项目名称**: catpa
- **版本**: 6.6.5
- **框架**: Astro 5.17.2 + TypeScript 5.9.2 + Tailwind CSS 4.1.18
- **包管理器**: pnpm 9.14.4

---

## 目录结构

```
e:/静态网站/blog/
├── docs/                    # 项目文档和说明
├── public/                  # 静态资源目录
├── scripts/                 # 构建和开发脚本
├── src/                     # 源代码目录
├── _frontmatter.json        # Frontmatter 模板配置
├── astro.config.mjs         # Astro 主配置文件
├── biome.json               # Biome 代码检查配置
├── CONTRIBUTING.md          # 贡献指南
├── LICENSE                  # MIT 开源协议
├── package.json             # 项目依赖和脚本配置
├── pagefind.yml             # Pagefind 搜索配置
├── postcss.config.mjs       # PostCSS 配置
├── pnpm-lock.yaml           # pnpm 锁定文件
├── README.md                # 项目说明文档（本文档）
├── README.zh.md             # 中文说明文档
├── svelte.config.js         # Svelte 组件配置
├── tsconfig.json            # TypeScript 配置
└── vercel.json              # Vercel 部署配置
```

---

## 根目录文件说明

### 配置文件

| 文件名 | 作用说明 |
|--------|---------|
| **astro.config.mjs** | Astro 主配置文件，包含集成插件（Svelte、Swup、Expressive Code、MDX等）、Markdown 处理（Rehype/Remark）、构建优化、SEO 配置 |
| **tsconfig.json** | TypeScript 配置，定义路径别名、编译选项，包含 Astro 插件 |
| **package.json** | 项目依赖管理，定义 NPM 脚本：`dev`/`build`/`preview`/`new-post`/`format`/`lint`/`icons` |
| **biome.json** | Biome 工具配置（代码检查和格式化），定义 lint 规则、格式化风格（Tab 缩进） |
| **postcss.config.mjs** | PostCSS 配置，使用 `postcss-import` 和 `postcss-nesting` 插件 |
| **svelte.config.js** | Svelte 组件预处理器配置 |
| **vercel.json** | Vercel 部署配置，定义构建命令、输出目录、HTTP 安全头、缓存策略 |
| **pagefind.yml** | Pagefind 全文搜索配置，排除搜索选择器（如 KaTeX 公式） |
| **_frontmatter.json** | Frontmatter 模板配置，用于 VS Code Frontmatter 插件 |

### 其他文件

| 文件名 | 作用说明 |
|--------|---------|
| **CONTRIBUTING.md** | 贡献指南，说明如何参与项目贡献 |
| **LICENSE** | MIT 开源协议 |
| **README.zh.md** | 中文项目说明文档 |
| **pnpm-lock.yaml** | pnpm 依赖锁定文件，确保依赖版本一致性 |

---

## src/ 源代码目录

```
src/
├── assets/                  # 资源文件
├── components/              # 可复用组件
├── config/                 # 配置文件
├── constants/              # 常量定义
├── content/                # 内容集合（Markdown 文章）
├── content.config.ts       # 内容集合配置
├── env.d.ts                # 环境变量类型定义
├── global.d.ts             # 全局类型定义
├── i18n/                   # 国际化
├── layouts/                # 布局组件
├── pages/                  # 页面路由
├── plugins/                # 自定义插件
├── styles/                 # 样式文件
├── types/                  # TypeScript 类型定义
└── utils/                  # 工具函数
```

---

### 1. assets/ 资源目录

```
src/assets/
└── images/                 # 图片资源
    ├── DesktopWallpaper/   # 桌面壁纸（d1-d6.avif）
    ├── MobileWallpaper/    # 移动端壁纸（m1-m6.avif）
    ├── avatar.avif         # 用户头像
    ├── cover.avif          # 默认封面图
    ├── firefly.png         # 项目 Logo
    └── logo.jpg            # 导航栏 Logo
```

**用途**: 存储项目使用的图片资源，包括桌面/移动端壁纸、头像、封面图、Logo 等。

---

### 2. components/ 组件目录

#### 组件分类结构

```
src/components/
├── analytics/              # 数据统计组件
│   ├── GoogleAnalytics.astro
│   └── MicrosoftClarity.astro
├── comment/                # 评论系统组件
│   ├── index.astro         # 评论主入口
│   ├── Artalk.astro
│   ├── Disqus.astro
│   ├── Giscus.astro
│   ├── Twikoo.astro
│   └── Waline.astro
├── common/                 # 公共可复用组件
│   ├── DropdownPanel.astro/.svelte
│   ├── DropdownItem.astro/.svelte
│   ├── FloatingButton.astro
│   ├── Icon.svelte
│   ├── ButtonLink.astro
│   ├── ButtonTag.astro
│   ├── WidgetLayout.astro
│   ├── ImageWrapper.astro
│   ├── CoverImage.astro
│   ├── Markdown.astro
│   ├── PioMessageBox.astro
│   ├── Pagination.astro
│   └── ClientPagination.astro
├── controls/               # 导航和交互控件
│   ├── BackToHome.astro
│   ├── BackToTop.astro
│   ├── FloatingTOC.astro
│   ├── FloatingControls.astro
│   ├── LightDarkSwitch.svelte
│   ├── LayoutSwitchButton.svelte
│   ├── Search.svelte
│   ├── ArchivePanel.svelte
│   ├── DisplaySettings.svelte
│   ├── DisplaySettingsIntegrated.svelte
│   └── WallpaperSwitch.svelte
├── features/               # 全局功能特效组件
│   ├── FancyboxManager.astro
│   ├── KatexManager.astro
│   ├── FontManager.astro
│   ├── SakuraEffect.astro
│   ├── TypewriterText.astro
│   ├── OverlayWallpaper.astro
│   ├── Live2DWidget.astro
│   ├── SpineModel.astro
│   └── MusicPlayer.astro
├── layout/                 # 页面布局组件
│   ├── Footer.astro
│   ├── Navbar.astro
│   ├── SideBar.astro
│   ├── PostPage.astro
│   ├── PostCard.astro
│   ├── PostMeta.astro
│   ├── ConfigCarrier.astro
│   ├── DropdownMenu.astro
│   └── NavMenuPanel.astro
├── misc/                   # 杂项工具组件
│   ├── License.astro
│   └── SharePoster.svelte
├── pages/                  # 页面特定组件
│   ├── AdvancedSearch.svelte
│   └── bangumi/            # 番组计划页面组件
│       ├── BangumiSection.astro
│       ├── Card.astro
│       ├── FilterControls.astro
│       └── TabNav.astro
└── widget/                 # 侧边栏小部件
    ├── Advertisement.astro
    ├── Announcement.astro
    ├── Calendar.astro
    ├── Categories.astro
    ├── Music.astro
    ├── Profile.astro
    ├── SidebarTOC.astro
    ├── SiteStats.astro
    ├── Tags.astro
    ├── Live2DWidget.astro
    └── SpineModel.astro
```

#### 组件分类说明

| 目录 | 用途 |
|------|------|
| **analytics/** | 集成 Google Analytics 和 Microsoft Clarity 数据统计 |
| **comment/** | 第三方评论系统集成（Twikoo、Waline、Giscus、Disqus、Artalk） |
| **common/** | 通用可复用 UI 组件（下拉菜单、按钮、图标、图片包装、分页等） |
| **controls/** | 用户交互控件（返回顶部、主题切换、搜索、布局切换、壁纸切换等） |
| **features/** | 全局功能特效管理器（Fancybox、KaTeX、字体、樱花、看板娘、音乐播放器） |
| **layout/** | 页面布局框架（页脚、导航栏、侧边栏、文章页面、文章卡片） |
| **misc/** | 辅助工具组件（许可证显示、分享海报生成） |
| **pages/** | 特定页面组件（高级搜索、番组计划） |
| **widget/** | 侧边栏小部件（广告、公告、日历、分类、标签、站点统计、看板娘） |

---

### 3. config/ 配置目录

```
src/config/
├── index.ts                    # 配置统一导出
├── siteConfig.ts               # 站点基础配置
├── backgroundWallpaper.ts      # 背景壁纸配置
├── profileConfig.ts            # 用户资料配置
├── musicConfig.ts              # 音乐播放器配置
├── sakuraConfig.ts             # 樱花特效配置
├── commentConfig.ts            # 评论系统配置
├── announcementConfig.ts       # 公告配置
├── licenseConfig.ts            # 许可证配置
├── footerConfig.ts             # 页脚配置
├── FooterConfig.html           # 页脚 HTML 内容
├── expressiveCodeConfig.ts     # 代码高亮配置
├── fontConfig.ts               # 字体配置
├── sidebarConfig.ts            # 侧边栏布局配置
├── navBarConfig.ts             # 导航栏配置
├── pioConfig.ts                # Pio 模型配置（Live2D、Spine）
├── adConfig.ts                 # 广告配置
├── friendsConfig.ts            # 友链配置
├── sponsorConfig.ts            # 赞助配置
├── coverImageConfig.ts         # 封面图配置
└── README.md                   # 配置文件说明
```

#### 配置文件详细说明

| 配置文件 | 主要配置项 |
|---------|-----------|
| **siteConfig.ts** | 站点标题、副标题、URL、描述、关键词、主题色、语言、卡片样式、Favicon、导航栏、页面开关（赞助、留言板、番组）、文章布局 |
| **backgroundWallpaper.ts** | 壁纸模式、桌面/移动端壁纸列表、横幅标题、副标题、背景色 |
| **profileConfig.ts** | 头像、姓名、简介、社交链接（GitHub、Twitter、Bilibili 等） |
| **musicConfig.ts** | 音乐播放器列表、自动播放、循环模式、音量、Meting API 配置 |
| **sakuraConfig.ts** | 樱花数量、下落速度、大小、旋转、透明度 |
| **commentConfig.ts** | 评论系统选择、Twikoo/Waline 配置、访问量统计配置 |
| **announcementConfig.ts** | 公告标题、内容、链接、显示状态 |
| **licenseConfig.ts** | 默认许可证名称、URL、作者信息 |
| **footerConfig.ts** | 自定义页脚开关、ICP 备案号、版权信息 |
| **expressiveCodeConfig.ts** | 代码高亮主题、代码折叠配置、行号 |
| **fontConfig.ts** | 中文字体、英文字体、字体大小、行高 |
| **sidebarConfig.ts** | 左/右侧边栏组件列表、顺序、显示状态 |
| **navBarConfig.ts** | 导航链接、下拉菜单、样式配置 |
| **pioConfig.ts** | Live2D/Spine 模型选择、消息配置 |
| **adConfig.ts** | 广告位内容、图片、链接 |
| **friendsConfig.ts** | 友链列表（名称、描述、URL、头像） |
| **sponsorConfig.ts** | 赞助方式、爱发电、支付宝/微信二维码 |
| **coverImageConfig.ts** | 随机封面图 API 列表 |

---

### 4. constants/ 常量目录

```
src/constants/
├── constants.ts              # 全局常量定义
├── icon.ts                   # 图标相关常量
├── icons.ts                  # 自动生成的图标数据（由 generate-icons.js 生成）
└── link-presets.ts           # 链接预设
```

**constants.ts 主要常量**:
```typescript
PAGE_SIZE = 8                    // 每页文章数
LIGHT_MODE = "light"             // 亮色模式
DARK_MODE = "dark"               // 暗色模式
SYSTEM_MODE = "system"           // 系统模式
WALLPAPER_BANNER = "banner"      // 横幅壁纸模式
WALLPAPER_OVERLAY = "overlay"    // 全屏壁纸模式
WALLPAPER_NONE = "none"          // 无壁纸模式
BANNER_HEIGHT = 35               // 横幅高度
PAGE_WIDTH = 90                  // 页面宽度
UNCATEGORIZED = "uncategorized"  // 未分类名称
```

---

### 5. content/ 内容目录

```
src/content/
├── posts/                      # 博客文章
│   ├── code-examples.md        # 代码示例
│   ├── draft.md                # 草稿示例
│   ├── firefly-layout-system.md # Firefly 布局系统说明
│   ├── firefly.md              # Firefly 介绍
│   ├── katex-math-example.md   # KaTeX 数学公式示例
│   ├── markdown-extended.md    # Markdown 扩展语法
│   ├── markdown-mermaid.md     # Mermaid 图表示例
│   ├── markdown-tutorial.md    # Markdown 教程
│   ├── video.md                # 视频文章示例
│   └── guide/                  # 指南分类
│       └── index.md
└── spec/                       # 特殊页面内容
    ├── about.md                # 关于页面
    ├── friends.md              # 友链页面
    └── guestbook.md            # 留言板页面
```

**用途**: 存放博客文章和特殊页面内容的 Markdown/MDX 文件，通过 Astro Content Collection 管理。

**Frontmatter 字段**:
```yaml
---
title: 文章标题
published: 2023-09-09          # 发布日期
updated: 2024-01-01            # 更新日期（可选）
description: 文章描述
image: ./cover.jpg             # 封面图（或使用 "api" 获取随机图）
tags: [标签1, 标签2]           # 标签数组
category: 分类名               # 分类
draft: false                   # 是否为草稿
lang: zh-CN                    # 语言（可选）
pinned: false                  # 是否置顶
comment: true                  # 是否开启评论
---
```

---

### 6. i18n/ 国际化目录

```
src/i18n/
├── languages/                  # 语言文件
│   ├── en.ts                  # 英语
│   ├── ja.ts                  # 日语
│   ├── ru.ts                  # 俄语
│   ├── zh_CN.ts               # 简体中文
│   └── zh_TW.ts               # 繁体中文
├── i18nKey.ts                 # 国际化键名定义（类型安全）
└── translation.ts             # 翻译获取函数
```

**用途**: 支持多语言切换，定义界面文本的国际化映射，支持简体中文、繁体中文、英语、日语、俄语。

---

### 7. layouts/ 布局目录

```
src/layouts/
├── Layout.astro               # 主布局（基础 HTML 结构）
└── MainGridLayout.astro       # 主网格布局（首页、分类页、标签页）
```

**Layout.astro**: 基础布局组件，包含 HTML 结构、Head 元素、导航栏、页脚、全局脚本、样式引入。

**MainGridLayout.astro**: 主内容网格布局，包含横幅、左右侧边栏、内容区域、文章列表。

---

### 8. pages/ 页面路由目录

```
src/pages/
├── 404.astro                  # 404 页面
├── about.astro                # 关于页面
├── archive.astro              # 归档页面
├── bangumi.astro              # 番组计划页面
├── friends.astro              # 友链页面
├── guestbook.astro            # 留言板页面
├── search.astro               # 搜索页面
├── sponsor.astro              # 赞助页面
├── rss.astro                  # RSS 订阅页面（可视化）
├── rss.xml.ts                 # RSS XML 生成
├── robots.txt.ts              # robots.txt 生成
├── [...page].astro            # 分页路由（/[page], /page/[page]）
├── api/                       # API 路由
│   └── calendar.json.ts       # 日历数据 API
└── og/                        # OG 图片生成
    └── [...slug].png.ts       # 动态生成文章分享图片
```

**用途**: 定义页面路由，Astro 会根据文件结构自动生成路由。

---

### 9. plugins/ 自定义插件目录

```
src/plugins/
├── mermaid-render-script.js   # Mermaid 图表渲染脚本
├── rehype-component-github-card.mjs  # GitHub 仓库卡片组件
├── rehype-email-protection.mjs        # 邮箱保护（防止爬虫）
├── rehype-figure.mjs                  # 图片/表格自动包裹
├── rehype-mermaid.mjs                 # Mermaid 代码块转换
├── remark-directive-rehype.js         # 自定义指令解析
├── remark-excerpt.js                  # 提取文章摘要
├── remark-mermaid.js                  # Mermaid 指令处理
└── remark-reading-time.mjs            # 计算阅读时间
```

**用途**: 自定义 Rehype/Remark 插件，扩展 Markdown 功能（Mermaid 图表、GitHub 卡片、邮箱保护、摘要提取等）。

---

### 10. styles/ 样式目录

```
src/styles/
├── main.css                   # 主样式入口
├── variables.styl             # CSS 变量定义（颜色、字体、间距）
├── layout-styles.css          # 布局样式
├── navbar.css                 # 导航栏样式
├── widget-responsive.css      # 侧边栏响应式样式
├── banner-title.css           # 横幅标题样式
├── markdown.css               # Markdown 基础样式
├── markdown-extend.styl       # Markdown 扩展样式
├── expressive-code.css       # 代码块样式
├── twikoo.css                # Twikoo 评论样式
├── fancybox-custom.css       # Fancybox 样式
├── photoswipe.css            # PhotoSwipe 样式
├── toc.css                   # 目录样式
├── transition.css            # 页面过渡动画
├── waves.css                 # 波浪效果
├── custom-scrollbar.css      # 自定义滚动条
└── scrollbar.css             # 滚动条样式
```

**用途**: 项目全局样式，使用 Stylus 和 CSS，定义主题变量、布局、组件样式。

---

### 11. types/ 类型目录

```
src/types/
├── bangumi.ts                # Bangumi 类型定义
└── config.ts                 # 配置类型定义（20+ KB）
```

**config.ts 主要类型**:
- `SiteConfig` - 站点配置类型
- `ProfileConfig` - 用户资料类型
- `CommentConfig` - 评论配置类型
- `SidebarConfig` - 侧边栏配置类型
- 以及其他所有配置相关的类型定义

---

### 12. utils/ 工具函数目录

```
src/utils/
├── content-utils.ts           # 内容处理工具（文章排序、过滤、分类统计）
├── date-utils.ts             # 日期处理工具（格式化、相对时间）
├── icon-loader.ts            # 图标加载工具
├── image-utils.ts            # 图片处理工具（尺寸计算）
├── language-utils.ts         # 语言处理工具
├── layout-utils.ts           # 布局工具（网格/列表切换）
├── navigation-utils.ts       # 导航工具（面包屑、分页）
├── responsive-utils.ts       # 响应式工具（断点检测）
├── sakura-manager.ts         # 樱花特效管理
├── setting-utils.ts          # 设置工具（主题、布局、壁纸存储）
├── tocUtils.ts               # 目录生成工具（提取标题）
└── url-utils.ts              # URL 处理工具
```

**用途**: 提供各种工具函数，处理内容、日期、布局、导航等逻辑。

---

## public/ 静态资源目录

```
public/
├── assets/                    # 公共资源
│   ├── css/
│   │   └── highlight-github-dark.min.css  # 代码高亮 CSS
│   ├── js/
│   │   ├── highlight.min.js             # Highlight.js
│   │   ├── marked.min.js                # Marked 解析器
│   │   └── firefly-twikoo-1.6.44.all.min.js  # Twikoo 评论
│   ├── images/
│   │   ├── sakura.png                   # 樱花图片
│   │   └── sponsor/                     # 赞助二维码
│   │       ├── afdian.png
│   │       ├── alipay.png
│   │       └── wechat.png
│   └── music/                           # 音乐文件
│       └── cover/                        # 音乐封面
│           └── 109951169585655912.webp
├── favicon/                   # 网站图标
│   ├── favicon.ico
│   ├── favicon-dark-32/128/180/192.png
│   └── favicon-light-32/128/180/192.png
└── pio/                       # 看板娘模型
    ├── README.md
    ├── models/                # 模型文件
    │   ├── live2d/           # Live2D 模型
    │   │   ├── illyasviel/   # 伊莉雅模型
    │   │   └── snow_miku/    # 雪未来模型
    │   └── spine/            # Spine 模型
    │       └── firefly/      # 萤火虫模型
    └── static/               # 模型运行时文件
        ├── live2d-sdk/
        └── spine-player.min.{js,css}
```

**用途**: 存放静态资源文件，这些文件会被原封不动地复制到构建输出目录（`dist/`），可通过 `/` 路径直接访问。

---

## scripts/ 脚本目录

```
scripts/
├── generate-icons.js          # 图标预处理脚本
└── new-post.js                # 创建新文章脚本
```

### 脚本说明

| 脚本 | 功能 | 使用方式 |
|------|------|----------|
| **generate-icons.js** | 扫描 Svelte 组件中使用的图标，生成内联 SVG 数据到 `src/constants/icons.ts` | `pnpm icons` |
| **new-post.js** | 在 `src/content/posts/` 创建带 Frontmatter 的新文章 | `pnpm new-post <filename>` |

---

## TypeScript 路径别名

```json
{
  "@components/*": "src/components/*",
  "@assets/*": "src/assets/*",
  "@constants/*": "src/constants/*",
  "@utils/*": "src/utils/*",
  "@i18n/*": "src/i18n/*",
  "@layouts/*": "src/layouts/*",
  "@/*": "src/*"
}
```

**用途**: 简化导入路径，如 `import { getSortedPosts } from "@utils/content-utils"`。

---

## NPM 脚本命令

| 命令 | 功能 |
|------|------|
| `npm install` | 安装依赖 |
| `npm run dev` | 启动开发服务器（localhost:4321） |
| `npm run build` | 构建项目到 `dist/` |
| `npm run preview` | 预览构建后的站点 |
| `npm run check` | 检查代码错误 |
| `npm run format` | 使用 Biome 格式化代码 |
| `npm run lint` | 使用 Biome 检查代码 |
| `npm run new-post <filename>` | 创建新文章 |
| `npm run icons` | 生成图标数据 |

---

## 技术栈

| 技术 | 版本 | 用途 |
|------|------|------|
| **Astro** | 5.17.2 | 静态站点生成框架 |
| **TypeScript** | 5.9.2 | 类型安全 |
| **Tailwind CSS** | 4.1.18 | CSS 框架 |
| **Svelte** | 5.50.3 | 交互组件 |
| **Swup** | - | 页面过渡动画 |
| **Expressive Code** | 0.41.6 | 代码块增强 |
| **KaTeX** | 0.16.28 | 数学公式渲染 |
| **Mermaid** | - | 图表渲染 |
| **Pagefind** | 1.4.0 | 全文搜索 |
| **PhotoSwipe** | 5.4.4 | 图片灯箱 |

---

## 特性总结

### 核心功能
- ✅ Astro + Tailwind CSS 超快速静态站点生成
- ✅ Swup 平滑页面过渡动画
- ✅ 响应式设计（桌面/平板/移动端）
- ✅ i18n 多语言支持（中/繁/英/日/俄）
- ✅ Pagefind 全文搜索

### 个性化
- ✅ 动态侧边栏（单/双侧边栏配置）
- ✅ 文章布局（列表/网格/瀑布流）
- ✅ 字体管理
- ✅ 页脚自定义
- ✅ 亮/暗/系统三种主题模式
- ✅ 导航栏自定义
- ✅ 壁纸模式切换
- ✅ 360° 主题色调整

### 页面组件
- ✅ 留言板页面
- ✅ 公告栏
- ✅ 看板娘（Live2D/Spine）
- ✅ 站点统计
- ✅ 日历组件
- ✅ 赞助页面
- ✅ 分享海报
- ✅ 樱花特效
- ✅ 友链
- ✅ 广告组件
- ✅ Bangumi 番组计划
- ✅ 评论系统
- ✅ 访问计数
- ✅ 音乐播放器

### 内容增强
- ✅ Fancybox 图片灯箱
- ✅ 浮动目录
- ✅ 邮箱保护
- ✅ 侧边栏目录
- ✅ Expressive Code 代码块增强
- ✅ KaTeX 数学公式
- ✅ 随机封面图
- ✅ Markdown 扩展语法

### SEO
- ✅ SEO 优化
- ✅ RSS 订阅
- ✅ Sitemap
- ✅ Google Analytics / Microsoft Clarity

---

## 快速开始

### 环境要求

- Node.js >= 22
- pnpm >= 9（或 npm）

### 本地开发

1. **安装依赖:**
   ```bash
   npm install
   ```

2. **启动开发服务器:**
   ```bash
   npm run dev
   ```
   
   博客将在 `http://localhost:4321` 启动

3. **构建生产版本:**
   ```bash
   npm run build
   ```

4. **预览生产构建:**
   ```bash
   npm run preview
   ```

---

## 配置说明

### 修改站点信息

编辑 `src/config/siteConfig.ts`:

```typescript
export const siteConfig: SiteConfig = {
  title: "catpa",              // 站点标题
  subtitle: "Demo site",      // 副标题
  site_url: "https://yourdomain.com",  // 站点 URL
  description: "站点描述",
  keywords: ["关键词1", "关键词2"],
  // ... 其他配置
};
```

### 修改个人资料

编辑 `src/config/profileConfig.ts`:

```typescript
export const profileConfig: ProfileConfig = {
  avatar: "assets/images/logo.jpg",  // 头像
  name: "catpa",                      // 姓名
  bio: "Hello, I'm catpa.",          // 个人签名
  links: [
    {
      name: "GitHub",
      icon: "fa7-brands:github",
      url: "https://github.com/genway2021",
      showName: false,
    },
    {
      name: "Bilibli",
      icon: "fa7-brands:bilibili",
      url: "https://space.bilibili.com/438077497",
      showName: false,
    },
  ],
};
```

---

## 项目结构说明

### 文件组织原则

1. **组件化设计**: 所有可复用的 UI 组件放在 `src/components/`
2. **配置集中管理**: 所有配置文件放在 `src/config/`
3. **类型安全**: 使用 TypeScript 确保类型安全，类型定义在 `src/types/`
4. **工具函数分离**: 工具函数统一放在 `src/utils/`
5. **内容与代码分离**: Markdown 文章放在 `src/content/`

### 构建流程

1. **开发模式**: `npm run dev` 启动热重载开发服务器
2. **构建**: `npm run build` 生成静态站点到 `dist/`
3. **预览**: `npm run preview` 预览构建后的站点

---

## 许可证

本项目采用 [MIT 许可证](https://mit-license.org/) 开源。

版权声明:
- Copyright (c) 2024 [saicaca](https://github.com/saicaca) - [fuwari](https://github.com/saicaca/fuwari)
- Copyright (c) 2025 [CuteLeaf](https://github.com/CuteLeaf) - [Firefly](https://github.com/CuteLeaf/Firefly)

---

## 贡献指南

欢迎提交 Issue 和 Pull Request 来改进这个项目！

---

## 相关链接

- [Firefly 官方文档](https://docs-firefly.cuteleaf.cn/)
- [Astro 官方文档](https://docs.astro.build/)
- [Tailwind CSS 文档](https://tailwindcss.com/docs)
- [TypeScript 文档](https://www.typescriptlang.org/docs/)

---

**最后更新时间**: 2026-02-16
