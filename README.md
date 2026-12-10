# My Blog

A Hugo blog using [Hugo Theme Stack](https://github.com/CaiJimmy/hugo-theme-stack), deployed to GitHub Pages.

## Quick Start

### Local Development
```bash
# Install Hugo extended (Go-based, no Node.js needed)
# Windows: choco install hugo-extended
# Mac: brew install hugo
# Linux: snap install hugo

# Preview locally
hugo server
```

### Deploy to GitHub Pages

1. **Create a new repo** on GitHub (e.g., `web` or `yourusername.github.io`)
2. **Push this code** to the repo:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git remote add origin https://github.com/yourusername/web.git
   git branch -M main
   git push -u origin main
   ```
3. **Enable GitHub Pages**: Go to repo Settings → Pages → Source: "GitHub Actions"
4. **Update baseurl**: Edit `config/_default/config.toml` → set `baseurl = "https://yourusername.github.io/web/"` (or `/` if using `yourusername.github.io` repo)
5. **Push any change** → GitHub Actions builds and deploys automatically

### Update Theme
```bash
hugo mod get -u github.com/CaiJimmy/hugo-theme-stack/v4
hugo mod tidy
```

## Project Structure
```
├── config/_default/       # Hugo config (config.toml, params.toml, etc.)
├── content/post/          # Blog posts (Markdown)
├── static/                # Static assets (favicon, robots.txt)
├── assets/                # Processed assets (SCSS, images)
├── content/page/          # Standalone pages (search, archives, links)
├── .github/workflows/     # CI/CD (deploy.yml)
├── go.mod / go.sum        # Hugo Modules dependencies
└── config/_default/module.toml  # Module config (theme import)
```

## Writing Posts
Create `content/post/my-post/index.md`:
```markdown
---
title: "My Post"
description: "Brief description"
date: 2025-12-10
categories:
    - Category
tags:
    - tag1
---

Content here...
```