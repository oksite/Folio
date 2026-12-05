# Folio

English | [简体中文](./README.zh-CN.md)

A minimal, portfolio-first [Hexo](https://hexo.io/) theme crafted for software engineers and indie builders.

**Zero build dependencies** (pure EJS templates + single-file semantic CSS tokens + vanilla JS). Ready out of the box and designed for effortless deployment on **GitHub Pages**.

- Live Demo: [oksite.github.io](https://oksite.github.io/)
- License: [MIT](./LICENSE)

---

## Features

- **Portfolio-First Homepage**: Personal hero card, Engineering Focus overview card, featured projects grid, and recent writing feed.
- **Dedicated `/projects/` Showcase**: Manage project summaries, tech stacks, architectural highlights, and external links cleanly from a single config file.
- **Flicker-Free Light & Dark Mode**: Automatically follows `prefers-color-scheme` with manual toggle and `localStorage` persistence.
- **Zero Build Toolchain**: No Stylus, Sass, Webpack, or Tailwind build step required—only Hexo's built-in `hexo-renderer-ejs`.
- **Responsive & SEO-Ready**: Built-in Open Graph, Twitter Card, Canonical URLs, and mobile drawer navigation.

---

## Quick Start

### 1. Initialize a Hexo Site (skip if you already have one)

```bash
npm install -g hexo-cli
hexo init my-blog
cd my-blog
npm install
```

### 2. Install Folio

Choose any of the installation methods below (Option A is recommended):

#### Option A: Install directly from GitHub via npm (Recommended)

```bash
npm install github:oksite/Folio
```

#### Option B: Install as a Git Submodule

```bash
git submodule add https://github.com/oksite/Folio.git themes/folio
```

#### Option C: Clone directly into `themes/folio`

```bash
git clone https://github.com/oksite/Folio.git themes/folio
```

### 3. Activate the Theme

Update your site's root `_config.yml`:

```yaml
theme: folio
```

### 4. Configure Your Profile & Projects

Create a `_config.folio.yml` file in your **Hexo site root** (supported natively since Hexo 5.0). This keeps your personal settings separate from theme source files so upgrades stay conflict-free.

See [`_config.yml`](./_config.yml) for all available options. Minimal example:

```yaml
profile:
  name: Your Name
  eyebrow: SOFTWARE ENGINEER & BUILDER
  role: Full-Stack Engineer / Indie Builder
  bio: Focused on local-first software, developer tools, and minimal product design.
  github: https://github.com/yourname
  focus_label: ENGINEERING FOCUS
  focus_badge: Open Source
  focus_title: Systems Architecture · Open Source · Engineering
  stack:
    - TypeScript
    - Rust
    - Go
    - Node.js

menu:
  Home: /
  Projects: /projects/
  Writing: /archives/
  About: /about/

home:
  projects_eyebrow: SELECTED WORK
  projects_title: Selected Projects
  projects_subtitle: Representative open-source projects and engineering work.
  posts_eyebrow: WRITING
  posts_title: Recent Posts

projects:
  - id: my-awesome-project
    name: My Awesome Project
    featured: true
    status: Open Source
    category: Desktop App / Developer Tool
    summary: A concise one-line summary describing what this project solves.
    highlights:
      - Key architectural or engineering highlight #1
      - Key architectural or engineering highlight #2
    stack:
      - TypeScript
      - Rust
    links:
      - label: GitHub
        url: https://github.com/yourname/my-awesome-project
        external: true
      - label: Details
        url: /projects/#my-awesome-project

footer:
  note: Stay focused and keep building reliable software.
  powered_by: true
```

### 5. Create the `projects` and `about` Pages

Folio's default navigation links to `/projects/` and `/about/`. Generate both pages from your Hexo site root:

```bash
hexo new page projects
hexo new page about
```

Edit `source/projects/index.md` and **be sure to set `layout: projects`**:

```markdown
---
title: Projects
layout: projects
description: Selected open-source projects, architecture notes, and developer tools.
---
```

Edit `source/about/index.md` with your personal bio in standard Markdown.

### 6. Preview Locally

```bash
hexo clean && hexo server
```

Visit `http://localhost:4000` in your browser.

---

## Deploying to GitHub Pages

### Option 1: Automatic Deployment with GitHub Actions (Recommended)

1. Push your Hexo site repository to GitHub (e.g., `<username>.github.io`).
2. Set `url` properly in your site's root `_config.yml` (e.g., `https://<username>.github.io`, or `https://<username>.github.io/<repo>` for project sites).
3. Go to **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
4. Create `.github/workflows/pages.yml` in your blog repository:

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

Every push to `main` will automatically build and publish your blog.

### Option 2: One-Command Deploy via `hexo-deployer-git`

Configure the `deploy` block in your root `_config.yml`:

```yaml
deploy:
  type: git
  repo: https://github.com/<username>/<username>.github.io.git
  branch: main
```

Then run:

```bash
hexo clean && hexo deploy
```

---

## Configuration Reference

| Section | Description |
| :--- | :--- |
| `profile` | Homepage hero info, `eyebrow`, bio, GitHub URL, and Focus Card badge/title/stack |
| `menu` | Top navigation bar links (`Label: /path/`) |
| `home` | Eyebrows, headings, and subtitles for the homepage projects and posts sections |
| `projects_page` | Default eyebrow, title, and description for `/projects/` (overridden by front-matter) |
| `archive` | Optional subtitle displayed on `/archives/` |
| `projects` | Portfolio items; items with `featured: true` appear on both the homepage and `/projects/` |
| `footer` | Footer note (`note`) and optional `Powered by Hexo & Folio` toggle (`powered_by`) |

---

## Directory Structure

```text
Folio/
├── _config.yml                # Default theme config & examples
├── package.json               # Enables npm / GitHub installation (hexo-theme-folio)
├── layout/
│   ├── layout.ejs             # Base HTML shell
│   ├── index.ejs              # Homepage (Hero + Featured Projects + Recent Posts)
│   ├── projects.ejs           # Dedicated portfolio page (/projects/)
│   ├── archive.ejs            # Archive / Category / Tag listings
│   ├── category.ejs
│   ├── tag.ejs
│   ├── post.ejs               # Article detail page
│   ├── page.ejs               # Standalone pages (e.g., /about/)
│   └── _partials/
│       ├── head.ejs           # Meta tags, Open Graph & anti-FOUC theme script
│       ├── header.ejs         # Navigation bar & light/dark toggle
│       ├── footer.ejs         # Site footer
│       └── post-card.ejs      # Post list row component
└── source/
    ├── css/style.css          # Single-file semantic CSS token stylesheet
    ├── js/site.js             # Theme toggle & mobile menu interactions
    └── favicon.svg            # Adaptive light/dark SVG favicon
```

---

## License

[MIT](./LICENSE) © oksite
