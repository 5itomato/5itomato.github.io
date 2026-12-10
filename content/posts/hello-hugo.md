---
title: "你好，Hugo"
description: "从 PaperMod 开始，搭建一个简洁、快速、属于自己的博客。"
date: 2026-12-10T12:00:00+08:00
lastmod: 2026-12-10T12:00:00+08:00
draft: false
tags: ["Hugo", "PaperMod", "博客"]
categories: ["建站"]
summary: "从零搭建一个简洁、快速的 Hugo PaperMod 博客，并通过 GitHub Pages 自动发布。"
---

欢迎来到我的博客！这个站点使用 **Hugo** 生成，采用 **PaperMod** 主题，并通过 **GitHub Pages** 免费托管。

## 为什么选择 Hugo？

Hugo 是一个用 Go 编写的静态网站生成器。它把 Markdown 内容转换成 HTML，不需要数据库，部署后也不必维护服务器。

- **构建快速**：适合从少量笔记逐步扩展为长期维护的知识库。
- **内容便携**：文章以 Markdown 保存，可以使用 Git 管理版本。
- **主题灵活**：PaperMod 提供深色模式、归档、搜索、标签和 RSS。
- **自动发布**：提交到 `main` 分支后，GitHub Actions 会构建并发布站点。

## 开始写第一篇文章

在网站根目录运行：

```bash
hugo new content content/posts/my-first-post.md
```

编辑 `content/posts/my-first-post.md`。新文章默认是草稿，可以通过两种方式预览：

```bash
hugo server --buildDrafts
```

打开终端显示的本地地址即可。准备发布时，将文章头部的 `draft` 改为 `false`：

```yaml
---
title: "我的第一篇文章"
date: 2026-12-10T20:00:00+08:00
draft: false
tags: ["随笔"]
---
```

## 使用 Git 发布

保存文章后，提交并推送到 GitHub：

```bash
git add .
git commit -m "发布我的第一篇文章"
git push
```

GitHub Actions 完成部署后，新文章就会出现在网站上。详细操作可以查看项目的 `README.md`。

> 写作不必等待完美的开始。先记录，再慢慢整理。
