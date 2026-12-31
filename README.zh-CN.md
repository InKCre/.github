# ![InKCre · Community and project guide](.github/banner.svg)

[English](README.md) · **简体中文**

[InKCre（第三持存）](profile/README.zh-CN.md)是一个可自部署的个人知识库，供你、应用和 AI 助手共同使用。阅读、记笔记和收邮件时可以继续用各自的工具，需要时再把资料联系起来，沿着结论找回原文。

[Python 服务](https://github.com/InKCre/impl-py) · [自行部署](https://inkcre.dev/self-hosted/) · [连接实例](https://inkcre.dev/guide/connect) · [项目地图](profile/README.zh-CN.md#项目地图) · [参与开发](CONTRIBUTING.md) · [获取帮助](SUPPORT.md)

## 从手里的资料开始

| 你想做什么？ | 可以从这里开始 |
| --- | --- |
| 留下原话和出处 | 用[浏览器扩展](https://github.com/InKCre/impl-ts)保存选文，日后和笔记一起查找。 |
| 找到邮件推荐的文章 | [从一期刊物补采原文](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#从一期刊物补采推荐原文)，也可以为选中的刊物设置规则。 |
| 继续读旧邮箱里的邮件 | [预览 EML，或导入 MBOX、Maildir](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#导入本地邮件归档)，包括附件。 |
| 接入本地文件 | 在 [Mac 应用](https://github.com/InKCre/impl-swift)中选定文件夹，采集支持的正文，按需归档原件。 |

## 在新对话里接着上次的事

[给助手接入 MCP](https://inkcre.dev/guide/sinks/chatgpt)，授予读取权限，再问一个你能核实的问题。

> 最后约定的是哪天？找到最初的邮件，再查有没有改期。如果说法有变，请引用两处原话。

[MCP 服务](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/mcp-sink.md)提供检索和读取能力。接入后不会自动保存聊天记录，写回结论需要单独授权。[编码助手指引](https://github.com/InKCre/agent-skills)用于参与仓库开发，不授予个人资料访问权限。

## 参与社区

从[开放问题](https://github.com/issues?q=org%3AInKCre+is%3Aissue+is%3Aopen)选一个任务，或去[讨论区](https://github.com/orgs/InKCre/discussions)提想法。按[项目地图](profile/README.zh-CN.md#项目地图)选择对应仓库。

[组织治理](GOVERNANCE.md) · [验证政策](TESTING.md) · [贡献指南](CONTRIBUTING.md) · [组织首页](profile/README.zh-CN.md) · [PR 模板](.github/pull_request_template.md)

产品、系统和公开网站文档由 [InKCre/docs](https://github.com/InKCre/docs) 维护，发布在 [inkcre.dev](https://inkcre.dev)。各产品仓库维护自己的检查、发布和部署流程。
