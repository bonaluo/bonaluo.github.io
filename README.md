# bonaluo.github.io

bonaluo 的个人博客，使用 [Hugo](https://gohugo.io/) 与 [PaperMod](https://github.com/adityatelange/hugo-PaperMod) 主题构建，通过 GitHub Actions 自动部署到 GitHub Pages。

## 本地开发

需要安装 Hugo（与 CI 一致的版本为 0.171.0）。

```bash
git clone --recursive https://github.com/bonaluo/bonaluo.github.io.git
cd bonaluo.github.io
hugo server
```

打开 <http://localhost:1313/> 预览。

## 目录结构

```text
.
├── content/
│   └── posts/          # 文章目录，每篇文章一个文件夹
├── themes/PaperMod/    # 主题（git submodule）
├── .github/workflows/  # GitHub Actions 部署配置
└── hugo.toml           # Hugo 站点配置
```

## 写文章

```bash
hugo new content posts/my-post/index.md
```

编辑 `content/posts/my-post/index.md`，将 `draft` 改为 `false` 后提交即可。

## 部署

推送到 `master` 分支后，GitHub Actions 会自动构建并发布到 GitHub Pages：

<https://bonaluo.github.io/>