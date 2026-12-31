# InKCre

**What you learn in one app should help you in the next.**

InKCre is an open-source, self-hosted personal knowledge base for people, apps and AI agents.
Bring together notes, bookmarks, RSS feeds, email and local files. Connect a conclusion to the sources behind it, then put that work to use in a new project, another app or a fresh AI conversation.

[Get started](https://inkcre.dev/getting-started) · [Self-host](https://inkcre.dev/self-hosted/) · [Web app & browser extension](https://github.com/InKCre/impl-ts) · [Connect an AI assistant](https://inkcre.dev/guide/sinks/chatgpt) · [Build an extension](https://github.com/InKCre/ext-reg)

**InKCre（第三持存）** 是一个开源、可自部署的个人知识库。收藏时，你可以还不知道它有什么用。等到写文章、准备会面或[核对一笔旧账](https://github.com/InKCre/impl-py/blob/main/extensions/accounting/README.md#账单导入与银行对账)，你和 AI 助手都能沿着过去理清的联系，找到依据，接着做下去。

## Two newsletters cite a study. Is that two pieces of evidence?

On Monday, a newsletter says a new study settles a debate. On Friday, another writer reads the same study and disagrees. Months later, you're preparing a talk.

- **When you read**, InKCre can [follow links in selected newsletters](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#为选定刊物开启自动整理) and save the public articles it can access. You choose the rules.
- **When you compare**, keep both writers' interpretations, the study and your own conclusion distinct. A [synthesis](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/organization.md#单篇摘要与多来源综合) links back to the materials it draws on.
- **When you present**, start with your conclusion and follow those links back. You have two perspectives on one study. Now you can show your audience exactly where the disagreement begins.

## What else can you do with the same collection?

- **Prepare for a meeting.** A collaborator changed jobs. [Connect their old and new addresses](https://github.com/InKCre/impl-py/blob/main/extensions/people/docs/global/index.md#从已确认的人物找到邮件和邀请) and look up correspondence and calendar invitations across both.
- **Keep using an old mailbox.** [Import MBOX, Maildir or EML](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#导入本地邮件归档) to read messages and attachments without signing back in.
- **Do the bookkeeping.** Pass a supported statement from an email attachment to the [accounting extension](https://github.com/InKCre/impl-py/blob/main/extensions/accounting/README.md#账单导入与银行对账). Review draft entries and trace each one back to the original file.

## Can I use InKCre for AI agent memory?

Yes, for information you keep in your own knowledge base. Connect an authorized assistant to the [MCP server](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/mcp-sink.md) and try a request like this in a new conversation.

> We're meeting again tomorrow. What did we promise last time? Check for later changes, quote the relevant messages and tell me what's still unclear.

An agent can combine full-text search, semantic search and graph traversal, then read the underlying records. Available tools depend on your configuration and permissions. Connecting over MCP alone doesn't save chat history. Writing back a result requires an authorized action.

## Build on what people already have

A new app can work with information collected before the app existed. A new source can supply material to existing apps. They share one PostgreSQL knowledge graph.

- A **Block** is an independently addressable item, such as a message or an attachment. A **Relation** records a directed connection, such as which sources support a conclusion.
- **Sources** collect material. **Storage** supplies the bytes. **Resolvers** interpret what was saved. **Sinks** make it available to other tools.
- The saved records and relationships outlive individual collection jobs. Search indexes can be rebuilt. [Architecture](https://inkcre.dev/developer/architecture) · [Developer guide](https://inkcre.dev/developer/)

## Project structure

Choose an implementation by the app you want to run or the language you use. Each implementation provides a Core SDK for building your own apps. The web app and browser extension, for example, share the TypeScript SDK.

| Implementation | Core SDK | Apps and tools |
| --- | --- | --- |
| [Python](https://github.com/InKCre/impl-py) | [`inkcre_core`](https://github.com/InKCre/impl-py/tree/main/inkcre_core) | [HTTP server with MCP support](https://github.com/InKCre/impl-py/tree/main/app) and [`inkcre-cli`](https://github.com/InKCre/impl-py/tree/main/cli) |
| [TypeScript](https://github.com/InKCre/impl-ts) | [`@inkcre/core`](https://github.com/InKCre/impl-ts/tree/main/packages/core) | [Web app](https://github.com/InKCre/impl-ts/tree/main/apps/web) and [browser extension](https://github.com/InKCre/impl-ts/tree/main/apps/webext) |
| [Rust](https://github.com/InKCre/impl-rs) | [`inkcre-core`](https://github.com/InKCre/impl-rs/tree/main/crates/core) | [HTTP server](https://github.com/InKCre/impl-rs/tree/main/crates/app) and [CLI](https://github.com/InKCre/impl-rs/tree/main/crates/cli) |
| [Swift](https://github.com/InKCre/impl-swift) | [`PeerCore`](https://github.com/InKCre/impl-swift/tree/main/Packages/PeerCore) | [InKCre for Mac](https://github.com/InKCre/impl-swift/tree/main/Sources/InKCreApp) |

The Python implementation maintains the shared database schema and migrations. First-party extensions live alongside their respective implementations.

Development guides · [Python](https://github.com/InKCre/impl-py/blob/main/CONTRIBUTING.md) · [TypeScript](https://github.com/InKCre/impl-ts/blob/main/CONTRIBUTING.md) · [Rust](https://github.com/InKCre/impl-rs/blob/main/CONTRIBUTING.md) · [Swift](https://github.com/InKCre/impl-swift/blob/main/docs/development.md)

### Shared resources

- [`InKCre/ui`](https://github.com/InKCre/ui) — design system and `@inkcre/ui-web` · [Develop](https://github.com/InKCre/ui/blob/main/CONTRIBUTING.md)
- [`InKCre/docs`](https://github.com/InKCre/docs) — canonical product truth Hub and [inkcre.dev](https://inkcre.dev) · [Develop](https://github.com/InKCre/docs/blob/main/README.md)
- [`InKCre/ext-reg`](https://github.com/InKCre/ext-reg) — Extension Developer Toolkit, extension runtimes, and legacy Registry implementation · [Develop](https://github.com/InKCre/ext-reg/blob/main/CONTRIBUTING.md)
- [`InKCre/agent-skills`](https://github.com/InKCre/agent-skills) — shared Agent asset catalog and common instructions

For changes spanning repositories, see the [contribution guide](https://inkcre.dev/developer/contributing). The [Kotlin CameraX sample](https://github.com/InKCre/impl-kotlin) is a historical Android project.

[Discussions](https://github.com/orgs/InKCre/discussions) · [Get help](https://github.com/InKCre/.github/blob/main/SUPPORT.md) · [Current work](https://github.com/orgs/InKCre/projects/12)

## Why "InKCre"?

**In · K · Cre** = **In**formation → **K**nowledge → **Cre**ation, and sounds like _increase_.

Also known in Chinese as **第三持存** — _tertiary retention_.
