+++
date = '2026-11-30T11:37:23+08:00'
draft = false
title = 'Hello Hugo'
tags = ['Hugo', 'GitHub Pages']
categories = ['技术']
+++

## 欢迎

这是我的第一篇 Hugo 博客文章，由 GitHub Actions 自动构建并发布到 GitHub Pages。

## 以后怎么写文章

```powershell
cd D:\Desktop\hugo_blog
hugo new posts\my-new-post.md
```

编辑 `content/posts/my-new-post.md`，把 `draft: true` 改成 `draft: false`，然后：

```powershell
git add content\posts\my-new-post.md
git commit -m "post: my new post"
git push
```

push 后 GitHub Actions 会自动重新构建并发布。
