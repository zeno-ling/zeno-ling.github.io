---
title: "Hugo 建站与 GitHub Pages：部署链路和版本兼容"
date: 2026-12-14T00:30:00+08:00
draft: false
tags: ["Hugo", "GitHub Pages", "静态站点"]
categories: ["建站"]
---

这个博客用 Hugo + Blowfish 主题，部署在 GitHub Pages。这一周把本地 Hugo 从非 extended 版本换成了与 CI 一致的 extended 版本，顺便把整条链路重新验证了一遍。

## 一、为什么选 Hugo

静态站点生成器的主流选择：

| 方案 | 适合 | 代价 |
|---|---|---|
| Hugo | 文章多、想省事 | 模板语法需要适应 |
| Astro | 想改样式、用组件 | 需要 Node 环境 |
| Hexo | 熟悉 Node、中文资料多 | 构建较慢 |
| Quartz | 已有 Obsidian 笔记 | 定制空间有限 |

Hugo 的优势是单个二进制、构建在百毫秒级、主题生态成熟。对以 Markdown 为主、很少改模板的博客，维护成本最低。

## 二、部署链路

GitHub Pages 的部署由仓库里的 Actions workflow 完成，结构是标准的 build 与 deploy 两段：

- 触发条件：推送到 `main`，或手动触发。
- 权限：`contents: read`、`pages: write`、`id-token: write`。
- build：检出代码（包含子模块）、配置 Pages、安装指定版本的 Hugo、执行 `hugo build --gc --minify`、上传 `public` 目录。
- deploy：部署到 `github-pages` 环境，输出线上地址。

仓库的 Pages 设置为 `build_type: workflow`，与 workflow 部署对应。HTTPS 已启用。

这条链路一旦通了，日常流程就是：写 Markdown、本地构建确认、提交、推送。不需要手动上传产物。

## 三、extended 版本是第一个坑

本地 `hugo` 命令能构建成功，但每次都会输出一条警告：

```
Module "blowfish" is not compatible with this Hugo version:
0.169.0/0.172.0 extended
```

最初判断是版本号超出范围，安装了 Arch 仓库里的 `hugo` 包。结果警告没有消失。检查二进制的构建标签才发现：

```
build -tags=withdeploy
```

Arch 的 `hugo` 包只带 `withdeploy`，没有 `extended`。主题的模块元数据要求 extended 构建，所以即使版本在范围内，兼容性检查仍然失败。

### 解决方式

从 GitHub Release 下载官方 extended 包，版本与 CI 保持一致：

```bash
curl -fL -o hugo.tar.gz \
  "https://v6.gh-proxy.org/https://github.com/gohugoio/hugo/releases/download/v0.170.0/hugo_extended_0.170.0_linux-amd64.tar.gz"
tar -xzf hugo.tar.gz
```

替换 `~/.local/bin/hugo` 之前先备份旧文件。验证不只是看 `hugo version`，而是重新构建，确认主题警告消失、`public/css` 下生成完整的 bundle 文件。

这里有个容易误判的点：`hugo version` 的输出不一定带 `+extended` 标记。可靠的判据是主题兼容性检查和构建产物，不是版本字符串。

## 四、子模块指向与 CI 不一致

主题以 git 子模块的形式放在 `themes/blowfish`。本地检查时发现：

- 工作区的子模块 HEAD 指向较新的提交。
- 仓库 index 里记录的仍是旧提交。
- `git status` 显示子模块为修改状态。

CI 检出时使用 submodule gitlink 记录的提交，也就是旧版本。结果是本地构建用新版主题，线上构建用旧版。这类差异不会让部署失败，但会让“本地正常、线上不一样”的问题很难排查。

处理原则：子模块的版本变更要么提交，要么明确保持现状，不要在未提交状态下长期开发。如果需要升级主题，单独提交子模块指针，提交信息写清版本变化。

## 五、网络与前缀

这台机器访问 GitHub 网页经常超时，下载 Release 文件需要走代理前缀。规则是：

- Release、raw 文件、源码压缩包：加 `https://v6.gh-proxy.org/` 前缀。
- `gh` CLI 和 GitHub API：直连 `api.github.com`，不加前缀。
- git 的远端地址已经通过 `insteadOf` 统一改写，推送不需要额外处理。

## 六、验证清单

每次改站点配置或主题后，按这个顺序检查：

1. `hugo build --gc --minify` 退出码为 0，没有主题兼容警告。
2. `public/index.html` 生成，`public/css` 下有非空的样式文件。
3. 本地预览关键页面，确认布局和字体正常。
4. 推送后检查 Actions 运行结果，确认 build 和 deploy 两步都成功。
5. 用 `curl -I` 检查线上地址返回 200，并核对 `last-modified` 时间。
6. 如果改了子模块，确认 CI 使用的提交与本地一致。

## 七、结论

Hugo 的部署链路本身不复杂，问题集中在三个地方：Hugo 构建变体、子模块版本、网络访问。三者在本地都表现为“看起来正常”，只有构建产物和 Actions 日志能给出确定答案。

把版本对齐、子模块提交、验证命令固定下来之后，发布就退化成一个简单动作：写文章，推送。
