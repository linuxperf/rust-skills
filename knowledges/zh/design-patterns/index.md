# Rust 设计模式

一本关于 Rust 编程语言设计模式与惯用法的开源书籍，你可以在[此处](https://rust-unofficial.github.io/patterns/)在线阅读。

你也可以通过[此链接](https://rust-unofficial.github.io/patterns/rust-design-patterns.pdf)下载本书的 PDF 版本。

## 参与贡献

发现本仓库缺少某些对他人有帮助的内容，并且渴望将其解释清楚？太棒了！我们一直非常欢迎对本项目的各种新贡献（例如对某些主题的补充说明或勘误）。

你可以查看 [汇总议题（Umbrella issue）](https://github.com/rust-unofficial/patterns/issues/116)，了解所有可以补充的模式、反模式和惯用法。

我们建议阅读我们的[贡献指南](./CONTRIBUTING.md)，以了解如何向本仓库提交贡献。

## 使用 mdbook 构建

本书使用 [mdbook](https://rust-lang.github.io/mdBook/) 构建。你可以通过运行 `cargo install mdbook` 来安装它。

### 额外依赖

- `cargo install mdbook-last-changed` 用于在页脚显示更新日期

- `cargo install mdbook-pandoc` 用于将本书渲染为 PDF

- `cargo install mdbook-i18n-helpers` 用于翻译和国际化（i18n）支持

#### Texlive

```sh
# Source the .env file to get the PANDOC_VERSION
. ./.env

sudo apt-get update

sudo apt-get install -y texlive texlive-latex-extra texlive-luatex texlive-lang-cjk librsvg2-bin fonts-noto

curl -LsSf https://github.com/jgm/pandoc/releases/download/$PANDOC_VERSION/pandoc-$PANDOC_VERSION-linux-amd64.tar.gz | tar zxf -
```

### 构建本书

如果你想在本地构建本书，可以在仓库根目录下运行以下两条命令之一：

- `mdbook build`

  生成静态 HTML 页面，默认输出到 `/book` 目录中。

- `mdbook serve`

  在 `http://localhost:3000` 上启动本地预览服务（端口可变，请查看终端输出以确认），并在文件发生变更时自动刷新浏览器。

## 许可证

本仓库的内容采用 **MPL-2.0** 许可证；详见 [LICENSE](./LICENSE)。
