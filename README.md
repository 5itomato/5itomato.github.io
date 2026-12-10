# Tomato 的博客

基于 [Hugo](https://gohugo.io/documentation/) 和 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 的静态博客，通过 GitHub Actions 自动部署到 GitHub Pages。

在线地址：<https://5itomato.github.io/>

## 环境要求

- Hugo **Extended** v0.171.2（主题要求 v0.158.0 或更高版本）
- Git

Windows 安装 Hugo：

```powershell
winget install --id Hugo.Hugo.Extended --exact
```

## 本地预览

在项目根目录运行：

```powershell
hugo server --buildDrafts
```

打开终端中显示的本地地址（通常是 `http://localhost:1313`）。修改文章后页面会自动刷新。按 `Ctrl+C` 停止服务。

## 新建文章

```powershell
hugo new content content/posts/my-first-post.md
```

新文章默认为草稿。发布前编辑 `content/posts/my-first-post.md`，将 `draft: true` 改为 `draft: false`。可在文章头部设置：

```yaml
---
title: "文章标题"
description: "用于列表和搜索结果的文章摘要"
date: 2026-12-10T20:00:00+08:00
draft: false
tags: ["标签一", "标签二"]
categories: ["分类"]
---
```

也可以直接复制 `content/posts/hello-hugo.md` 后修改。

## 构建检查

```powershell
hugo --gc --minify
```

生成的静态文件位于 `public/`，该目录已加入 `.gitignore`，不要手动提交或编辑。

## 部署

每次推送到 `main` 分支，`.github/workflows/hugo.yaml` 都会自动安装 Hugo、构建 `public/`，再发布到 GitHub Pages。工作流使用 GitHub 提供的 `base_url`，无需为自定义域名手动修改构建命令。

仓库的 **Settings → Pages → Build and deployment → Source** 必须选择 **GitHub Actions**，不要选择传统的分支部署。

首次发布：

```powershell
git add .
git commit -m "搭建 Hugo PaperMod 博客"
git push -u origin main
```

以后发布文章只需提交并推送：

```powershell
git add .
git commit -m "发布新文章"
git push
```

可在仓库的 **Actions** 页面查看构建和部署状态。

## 个性化设置

- 修改 `hugo.yaml` 中的 `title`、`params.author`、`description`、`homeInfoParams` 和 `socialIcons`。
- 修改 `content/about.md` 中的个人介绍。
- 菜单、分页、标签和主题选项均位于 `hugo.yaml`。
- 图片等静态资源放入 `static/`，文章内的图片可与对应文章放在同一个 Page Bundle 目录中。
- 配置自定义域名时，添加 `static/CNAME`，并在 GitHub Pages 设置中配置 DNS；同时更新 `hugo.yaml` 的 `baseURL`。

## 更新主题

PaperMod 通过 Git 子模块安装。更新到主题仓库的最新版本：

```powershell
git submodule update --remote themes/PaperMod
hugo --gc --minify
```

确认构建无误后，提交主题子模块的指针变更。

## 参考文档

- [Hugo 文档](https://gohugo.io/documentation/)
- [Hugo：部署到 GitHub Pages](https://gohugo.io/host-and-deploy/host-on-github-pages/)
- [PaperMod 文档](https://github.com/adityatelange/hugo-PaperMod/wiki)
