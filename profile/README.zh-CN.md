# ![InKCre · A personal knowledge base for your apps and AI](https://raw.githubusercontent.com/InKCre/.github/main/.github/banner.svg)

[English](https://github.com/InKCre/.github/blob/main/profile/README.md) · **简体中文**

**InKCre（第三持存）是一个可自部署的开源个人知识库。** 今天在浏览器里留下一段原文，几个月后，换个应用或开一次新的 AI 对话，仍能接着上次的发现往下做。

[开始使用](https://inkcre.dev/getting-started) · [自行部署](https://inkcre.dev/self-hosted/) · [打开 Web 应用](https://app.inkcre.dev/) · [连接 AI 助手](https://inkcre.dev/guide/sinks/chatgpt) · [参与开发](#项目地图)

## 两封邮件都提到同一项研究，算几份证据？

周一，一位作者说新研究已经平息了争议。周五，另一位作者读了同一项研究，得出了不同结论。几个月后，你要在一次分享里谈起它，只记得当时的分歧，早就想不起原文在哪儿。

1. **留下出处。** 给选中的刊物[配置自动整理](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#为选定刊物开启自动整理)，让 InKCre 沿着推荐链接保存能访问的公开文章。
2. **比较解读。** 打开原邮件，把两人的解读与研究原文放在一起读。你还可以从[综合结论追溯到各份材料](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/organization.md#单篇摘要与多来源综合)，看清两种观点是否只依赖一份证据。
3. **接着用。** 准备分享时，你和获准访问的助手都能回到原文，说明分歧到底出在哪里。

![在 InKCre 阅读 Python Weekly，左侧是本期目录，右侧是选中的推荐内容](https://raw.githubusercontent.com/InKCre/impl-py/main/extensions/mail/docs/global/images/newsletter-reading-desktop.png)

*在 Web 应用里，按目录切换同一期刊物的推荐内容。[用你收到的一期邮件试试。](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#从一期刊物补采推荐原文)*

## 同一份资料，还能用在哪儿？

- **写作。** 阅读时[剪下选文](https://github.com/InKCre/impl-ts)，以后把它和笔记、[Mac 上的文件](https://github.com/InKCre/impl-swift)放在一起查找。
- **准备会面。** 同事换了工作，把[新旧邮箱关联到同一个人](https://github.com/InKCre/impl-py/blob/main/extensions/people/docs/global/index.md#从已确认的人物找到邮件和邀请)，回顾往来邮件和日历邀请。
- **迁移旧邮箱。** [导入 MBOX、Maildir 或 EML](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#导入本地邮件归档)，以后查阅来信和附件无需再登录旧账户。
- **对账。** 把支持的账单附件交给[会计扩展](https://github.com/InKCre/impl-py/blob/main/extensions/accounting/README.md#账单导入与银行对账)，核对交易后生成凭证草稿，日后还能追到原始文件。

## 怎样给 AI 助手接上记忆？

通过 [MCP 服务](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/mcp-sink.md)连接获准访问的助手。在一次新对话里，试着这样问。

> 明天又要见面了。上次我们答应了什么？查一下后面有没有变动，引用原话，标出还不确定的地方。

助手可以组合全文检索、语义搜索和关系遍历，读取信息库里已有的记录。可用工具取决于配置和权限。连接 MCP 不会自动保存对话，写回新结论需要单独授权。

## 在已有资料上开发新应用

新应用可以使用它诞生之前积累的资料，新来源也能为已有应用供给材料。它们共用 PostgreSQL 中的知识图谱。

- **Block** 可以独立寻址，例如一封邮件或一份附件。**Relation** 记录有方向的联系，例如某条结论有哪些来源。
- **Source** 采集资料，**Storage** 提供原始字节，**Resolver** 解释内容，**Sink** 让其他工具使用这些资料。
- 采集任务结束后，记录和关系仍然保留，检索索引可以重建。[架构](https://inkcre.dev/developer/architecture) · [开发指南](https://inkcre.dev/developer/)

## 项目地图

从你熟悉的语言或想改进的应用开始。每种语言实现都提供自己的 Core SDK，例如 Web 应用和浏览器扩展共用 TypeScript SDK。

| 语言实现 | Core SDK | 应用和工具 |
| --- | --- | --- |
| [Python](https://github.com/InKCre/impl-py) | [`inkcre_core`](https://github.com/InKCre/impl-py/tree/main/inkcre_core) | [支持 MCP 的 HTTP 服务](https://github.com/InKCre/impl-py/tree/main/app)、[`inkcre-cli`](https://github.com/InKCre/impl-py/tree/main/cli) |
| [TypeScript](https://github.com/InKCre/impl-ts) | [`@inkcre/core`](https://github.com/InKCre/impl-ts/tree/main/packages/core) | [Web 应用](https://github.com/InKCre/impl-ts/tree/main/apps/web)、[浏览器扩展](https://github.com/InKCre/impl-ts/tree/main/apps/webext) |
| [Rust](https://github.com/InKCre/impl-rs) | [`inkcre-core`](https://github.com/InKCre/impl-rs/tree/main/crates/core) | [HTTP 服务](https://github.com/InKCre/impl-rs/tree/main/crates/app)、[CLI](https://github.com/InKCre/impl-rs/tree/main/crates/cli) |
| [Swift](https://github.com/InKCre/impl-swift) | [`PeerCore`](https://github.com/InKCre/impl-swift/tree/main/Packages/PeerCore) | [InKCre for Mac](https://github.com/InKCre/impl-swift/tree/main/Sources/InKCreApp) |

Python 实现维护共享数据库结构和迁移。第一方扩展在相应实现的仓库里维护。

开发指引 · [Python](https://github.com/InKCre/impl-py/blob/main/CONTRIBUTING.md) · [TypeScript](https://github.com/InKCre/impl-ts/blob/main/CONTRIBUTING.md) · [Rust](https://github.com/InKCre/impl-rs/blob/main/CONTRIBUTING.md) · [Swift](https://github.com/InKCre/impl-swift/blob/main/docs/development.md)

要接入新来源，可以从[扩展工具包](https://github.com/InKCre/ext-reg)和 [RSS 采集扩展](https://github.com/InKCre/impl-py/tree/main/extensions/rss)入手。共享资源包括[界面组件](https://github.com/InKCre/ui)、[产品规格和手册](https://github.com/InKCre/docs)、[编码助手指引](https://github.com/InKCre/agent-skills)。[Kotlin CameraX](https://github.com/InKCre/impl-kotlin) 是历史示例。

挑一个[待解决的问题](https://github.com/issues?q=org%3AInKCre+is%3Aissue+is%3Aopen)，或者[提出想法](https://github.com/orgs/InKCre/discussions/categories/ideas)。跨仓改动请看[贡献指南](https://inkcre.dev/developer/contributing)。

[讨论](https://github.com/orgs/InKCre/discussions) · [获取帮助](https://github.com/InKCre/.github/blob/main/SUPPORT.md) · [当前工作](https://github.com/orgs/InKCre/projects/12)

## 名字的由来

InKCre 取自 **In**formation、**K**nowledge、**Cre**ation，读音接近英文的 *increase*。中文名是**第三持存**。
