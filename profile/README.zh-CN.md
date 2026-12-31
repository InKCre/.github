# InKCre

[English](README.md) · **简体中文**

**收藏过，就该找得到。**

文章在 RSS 阅读器里，帖子在推特书签里，项目躺在 GitHub Stars 里，收据埋在旧邮箱里。每个地方都有自己的搜索框，有的还根本不好用。

InKCre 把它们收进你自己部署的一个数据库。你可以一次搜遍所有内容，也可以让 Claude、ChatGPT 等 AI 助手替你去找。

**[用 Docker 试一试 →](https://github.com/InKCre/impl-py/blob/main/README.zh-CN.md#用-docker-试一试)**

## 记得内容，不记得标题

> 有个人受够了自己运维 Postgres，把小网站都换成了 SQLite。我是在哪儿看到的？

搜 `sqlite postgres`，InKCre 给出的第一条是：

> **Some notes on starting to use Django**
>
> …After having a bad experience trying to operate Postgres and not being able to understand what was going on, I decided to run all of my small websites with SQLite instead…
>
> [jvns.ca](https://jvns.ca/blog/2026/01/27/some-notes-on-starting-to-use-django/)

标题里两个词都没有。InKCre 存下了全文，所以能找到，出处的链接也一并留着。这是用 Docker 装好、收进一个公开博客后的真实搜索结果。

## 可以用它做什么

**把收藏过的东西找回来。** RSS 文章、GitHub Stars、推特书签、Telegram 消息、邮件刊物和网页剪藏，用一个搜索框就能找。原帖后来被删了，已经收进来的文字还在。

**让 AI 用上你读过的东西。** 通过 MCP 接上 AI 助手，直接问自己的资料。它会去读找到的内容，也能告诉你出自哪里，不用每次开新对话都复制粘贴一遍笔记。

**翻旧邮件。** 导入 mbox、Maildir、EML 格式的邮件，或者用 IMAP 连上邮箱。邮件、订阅刊物和往来的人，都能和其他资料一起查。

**处理日常记录。** 日历、待办、通讯录和账本也可以放进来。接入的 AI 可以搜索这些资料，但要改动日历或账本，得先由你授权对应的扩展。

**接入还不支持的来源。** 每个来源都是一个扩展，可以直接安装，也可以[自己写](https://inkcre.dev/developer/ecosystem/)。

每条资料都连着它的出处和相关内容，可以从一封邮件找到发件人，也可以从一条书签找到它引用的帖子。

## 适合你吗

如果你的资料散在好几个平台，希望放在自己掌控的服务器上，也会用 Docker 和命令行，InKCre 就适合你。关键词搜索不依赖任何 AI 服务。

如果你主要想要一个好用的书签应用，或者找个地方写笔记，[有更合适的工具](https://github.com/InKCre/impl-py/blob/main/README.zh-CN.md#什么时候该选别的工具)。InKCre 还在积极开发，Mac 应用目前需要自己从源码构建。

## 代码仓库

| 仓库 | 内容 |
| --- | --- |
| **[impl-py](https://github.com/InKCre/impl-py)** | **从这里开始。** 服务端、命令行工具、MCP 服务器和大部分来源 |
| [impl-ts](https://github.com/InKCre/impl-ts) | [网页应用](https://app.inkcre.dev)，以及 Chrome、Firefox 扩展 |
| [impl-swift](https://github.com/InKCre/impl-swift) | Mac 应用，收集你指定文件夹里的文件 |
| [impl-rs](https://github.com/InKCre/impl-rs) | 使用同一数据库的 Rust 服务端和开发库 |
| [ext-reg](https://github.com/InKCre/ext-reg) | 开发和发布扩展的工具 |
| [ui](https://github.com/InKCre/ui) | 设计系统和 [Vue 组件](https://design.inkcre.dev) |
| [docs](https://github.com/InKCre/docs) | 产品文档和 [inkcre.dev](https://inkcre.dev) |

有问题或想法，欢迎来[讨论区](https://github.com/orgs/InKCre/discussions)。想参与开发，请看[贡献指南](https://inkcre.dev/developer/contributing)。

InKCre 取自 **In**formation → **K**nowledge → **Cre**ation（信息、知识、创造），读音接近 *increase*。
