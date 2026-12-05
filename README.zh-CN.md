# Folio

[English](./README.md) | 简体中文

一个面向工程师与独立开发者的极简、作品集优先（Portfolio-First）的 [Hexo](https://hexo.io/) 主题。

**零构建依赖**（纯 EJS 模板 + 单文件 CSS Token + 原生 JS），开箱即用，天然适合搭配 **GitHub Pages** 部署个人博客与项目作品集。

- 在线演示：[oksite.github.io](https://oksite.github.io/)
- 开源协议：[MIT](./LICENSE)

---

## 特性

- **作品集优先的首页布局**：个人名片 Hero + 工程聚焦概览卡（Focus Card）+ 精选项目网格 + 最新文章列表。
- **独立的 `/projects/` 作品集页面**：通过配置集中管理项目简介、技术栈、核心工程亮点与外部链接。
- **无闪屏深浅色切换**：自动跟随系统 `prefers-color-scheme`，支持手动切换并通过 `localStorage` 持久化。
- **零构建链依赖**：无需 Stylus / Sass / Webpack / Tailwind 编译，仅依赖 Hexo 默认的 `hexo-renderer-ejs`。
- **响应式与 SEO 友好**：内置 Open Graph、Twitter Card、Canonical URL 与移动端抽屉导航。

---

## 快速开始

### 1. 初始化 Hexo 站点（已有站点可跳过）

```bash
npm install -g hexo-cli
hexo init my-blog
cd my-blog
npm install
```

### 2. 安装 Folio 主题

支持以下任意一种方式（推荐方式 A）：

#### 方式 A：通过 npm 直接安装 GitHub 仓库（推荐，升级方便）

```bash
npm install github:oksite/Folio
```

#### 方式 B：通过 Git Submodule 安装

```bash
git submodule add https://github.com/oksite/Folio.git themes/folio
```

#### 方式 C：直接克隆到 `themes/folio`

```bash
git clone https://github.com/oksite/Folio.git themes/folio
```

### 3. 启用主题

修改博客根目录的 `_config.yml`，将 `theme` 设置为 `folio`：

```yaml
theme: folio
```

### 4. 配置个人信息与项目列表

建议在**博客根目录**新建 `_config.folio.yml`（Hexo 5+ 原生支持），这样后续升级主题时不会覆盖你的个人配置。

参考模板见本仓库的 [`_config.yml`](./_config.yml)，最简示例：

```yaml
profile:
  name: Your Name
  eyebrow: SOFTWARE ENGINEER & BUILDER
  role: 全栈工程师 / 独立开发者
  bio: 热爱开源、工具链与极简产品设计。
  github: https://github.com/yourname
  focus_label: ENGINEERING FOCUS
  focus_badge: Open Source
  focus_title: 系统架构 · 开源工具 · 工程实践
  stack:
    - TypeScript
    - Rust
    - Go
    - Node.js

menu:
  首页: /
  项目: /projects/
  文章: /archives/
  关于: /about/

projects:
  - id: my-awesome-project
    name: My Awesome Project
    featured: true
    status: 开源发布
    category: 桌面应用 / 工具
    summary: 一句话介绍这个项目的核心价值。
    highlights:
      - 核心技术亮点一
      - 核心技术亮点二
    stack:
      - TypeScript
      - Rust
    links:
      - label: GitHub 仓库
        url: https://github.com/yourname/my-awesome-project
        external: true
      - label: 架构详情
        url: /projects/#my-awesome-project

footer:
  note: 保持专注，持续构建。
  powered_by: true
```

### 5. 创建「项目」与「关于」页面

Folio 默认导航包含 `/projects/` 与 `/about/` 两个独立页面，在博客根目录执行：

```bash
hexo new page projects
hexo new page about
```

然后编辑 `source/projects/index.md`，**务必指定 `layout: projects`**：

```markdown
---
title: 项目作品
layout: projects
description: 以下是我主导设计与工程落地的代表性项目。
---
```

编辑 `source/about/index.md`，用 Markdown 编写你的个人介绍即可。

### 6. 本地预览

```bash
hexo clean && hexo server
```

打开浏览器访问 `http://localhost:4000`。

---

## 部署到 GitHub Pages

### 方式一：GitHub Actions 自动部署（推荐）

1. 在 GitHub 上创建仓库（例如 `<username>.github.io`），将你的 Hexo 源码推送上去。
2. 在博客根目录 `_config.yml` 中配置正确的 `url`（例如 `https://<username>.github.io`；若部署在子路径仓库 `<username>.github.io/<repo>`，请同时配置 `url: https://<username>.github.io/<repo>`）。
3. 在仓库的 **Settings → Pages → Build and deployment → Source** 中选择 **GitHub Actions**。
4. 在博客仓库中新建 `.github/workflows/pages.yml`：

```yaml
name: Deploy Hexo Blog to GitHub Pages

on:
  push:
    branches:
      - main
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4
        with:
          submodules: recursive

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Build site
        run: npx hexo clean && npx hexo generate

      - name: Upload artifact
        uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    needs: build
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v4
```

每次推送代码到 `main` 分支后，GitHub Actions 会自动构建并发布站点。

### 方式二：使用 `hexo-deployer-git` 本地一键部署

在博客根目录 `_config.yml` 中配置：

```yaml
deploy:
  type: git
  repo: https://github.com/<username>/<username>.github.io.git
  branch: main
```

然后执行：

```bash
hexo clean && hexo deploy
```

---

## 配置项速查

| 配置块 | 说明 |
| :--- | :--- |
| `profile` | 首页名片、副标题、`eyebrow`、简介、GitHub 链接、右侧 Focus Card 标题/徽章/技术栈 |
| `menu` | 顶部导航菜单项（`名称: 路径`） |
| `home` | 首页「精选项目」与「最近文章」区域的 eyebrow、标题与副标题 |
| `projects_page` | `/projects/` 页面默认 eyebrow、标题与描述（可被页面 front-matter 覆盖） |
| `archive` | `/archives/` 页面副标题 |
| `projects` | 项目列表，`featured: true` 会同时展示在首页与 `/projects/` |
| `footer` | 页脚签名（`note`）与是否显示 `Powered by Hexo & Folio`（`powered_by`） |

---

## 目录结构

```text
Folio/
├── _config.yml                # 主题默认配置与示例
├── package.json               # 支持 npm / GitHub 直接安装 (hexo-theme-folio)
├── layout/
│   ├── layout.ejs             # 全局页面骨架
│   ├── index.ejs              # 首页（Hero + 精选项目 + 最近文章）
│   ├── projects.ejs           # 独立作品集页 (/projects/)
│   ├── archive.ejs            # 归档 / 分类 / 标签列表页
│   ├── category.ejs
│   ├── tag.ejs
│   ├── post.ejs               # 文章详情页
│   ├── page.ejs               # 普通独立页面（如 /about/）
│   └── _partials/
│       ├── head.ejs           # Meta / OG / 主题防闪屏脚本
│       ├── header.ejs         # 顶部导航与深浅色切换
│       ├── footer.ejs         # 页脚
│       └── post-card.ejs      # 文章列表卡片
└── source/
    ├── css/style.css          # 单文件语义 CSS Token 样式表
    ├── js/site.js             # 深浅色切换与移动端菜单交互
    └── favicon.svg            # 自适应深浅色 SVG 图标
```

---

## License

[MIT](./LICENSE) © oksite
