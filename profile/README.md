# ![InKCre · A personal knowledge base for your apps and AI](https://raw.githubusercontent.com/InKCre/.github/main/.github/banner.svg)

**English** · [简体中文](https://github.com/InKCre/.github/blob/main/profile/README.zh-CN.md)

**InKCre is an open-source, self-hosted personal knowledge base.** Save a passage in your browser today. Months later, pick up the same thread in a different app or a fresh AI conversation, with the original source still attached.

[Get started](https://inkcre.dev/getting-started) · [Self-host](https://inkcre.dev/self-hosted/) · [Open the web app](https://app.inkcre.dev/) · [Connect an AI assistant](https://inkcre.dev/guide/sinks/chatgpt) · [Contribute](#project-structure)

## Two newsletters cite a study. Is that two pieces of evidence?

On Monday, one writer says a new study settles a debate. On Friday, another reads it and disagrees. By the time you need the evidence, you remember the argument but have forgotten where you read it.

1. **Keep the sources.** InKCre can [follow links in selected newsletters](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#为选定刊物开启自动整理) and save the public articles it can access.
2. **Compare the accounts.** Open the issue, read each writer’s interpretation and [trace a synthesis back to its sources](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/organization.md#单篇摘要与多来源综合). Two perspectives may rest on just one study.
3. **Use the work again.** When preparing a talk, you or an authorized assistant can return to the study and show exactly where the interpretations diverge.

![InKCre displaying a Python Weekly issue, its table of contents and a selected recommendation](https://raw.githubusercontent.com/InKCre/impl-py/main/extensions/mail/docs/global/images/newsletter-reading-desktop.png)

*Inside the web app, move between the recommendations in one issue of Python Weekly. [Try it with a newsletter you receive.](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#从一期刊物补采推荐原文)*

## What else can you do with the same collection?

- **Keep a quote in context.** [Clip a passage](https://github.com/InKCre/impl-ts) while reading and find it alongside notes and [files from your Mac](https://github.com/InKCre/impl-swift).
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

**Want to build something?** Start with the language you use or the app you want to change. Each implementation provides a Core SDK. The web app and browser extension, for example, share the TypeScript SDK.

| Implementation | Core SDK | Apps and tools |
| --- | --- | --- |
| [Python](https://github.com/InKCre/impl-py) | [`inkcre_core`](https://github.com/InKCre/impl-py/tree/main/inkcre_core) | [HTTP server with MCP support](https://github.com/InKCre/impl-py/tree/main/app) and [`inkcre-cli`](https://github.com/InKCre/impl-py/tree/main/cli) |
| [TypeScript](https://github.com/InKCre/impl-ts) | [`@inkcre/core`](https://github.com/InKCre/impl-ts/tree/main/packages/core) | [Web app](https://github.com/InKCre/impl-ts/tree/main/apps/web) and [browser extension](https://github.com/InKCre/impl-ts/tree/main/apps/webext) |
| [Rust](https://github.com/InKCre/impl-rs) | [`inkcre-core`](https://github.com/InKCre/impl-rs/tree/main/crates/core) | [HTTP server](https://github.com/InKCre/impl-rs/tree/main/crates/app) and [CLI](https://github.com/InKCre/impl-rs/tree/main/crates/cli) |
| [Swift](https://github.com/InKCre/impl-swift) | [`PeerCore`](https://github.com/InKCre/impl-swift/tree/main/Packages/PeerCore) | [InKCre for Mac](https://github.com/InKCre/impl-swift/tree/main/Sources/InKCreApp) |

The Python implementation maintains the shared database schema and migrations. First-party extensions live alongside their respective implementations.

Development guides · [Python](https://github.com/InKCre/impl-py/blob/main/CONTRIBUTING.md) · [TypeScript](https://github.com/InKCre/impl-ts/blob/main/CONTRIBUTING.md) · [Rust](https://github.com/InKCre/impl-rs/blob/main/CONTRIBUTING.md) · [Swift](https://github.com/InKCre/impl-swift/blob/main/docs/development.md)

**Adding a new source?** Start with the [extension toolkit](https://github.com/InKCre/ext-reg) and look at the [RSS collector](https://github.com/InKCre/impl-py/tree/main/extensions/rss).

### Shared resources

- [`InKCre/ui`](https://github.com/InKCre/ui) — design system and `@inkcre/ui-web` · [Develop](https://github.com/InKCre/ui/blob/main/CONTRIBUTING.md)
- [`InKCre/docs`](https://github.com/InKCre/docs) — product specifications, guides and [inkcre.dev](https://inkcre.dev) · [Develop](https://github.com/InKCre/docs/blob/main/README.md)
- [`InKCre/ext-reg`](https://github.com/InKCre/ext-reg) — Extension Developer Toolkit, extension runtimes, and legacy Registry implementation · [Develop](https://github.com/InKCre/ext-reg/blob/main/CONTRIBUTING.md)
- [`InKCre/agent-skills`](https://github.com/InKCre/agent-skills) — shared Agent asset catalog and common instructions

Pick an [open task](https://github.com/issues?q=org%3AInKCre+is%3Aissue+is%3Aopen) or [propose an idea](https://github.com/orgs/InKCre/discussions/categories/ideas). For changes spanning repositories, see the [contribution guide](https://inkcre.dev/developer/contributing). The [Kotlin CameraX sample](https://github.com/InKCre/impl-kotlin) is a historical Android project.

[Discussions](https://github.com/orgs/InKCre/discussions) · [Get help](https://github.com/InKCre/.github/blob/main/SUPPORT.md) · [Current work](https://github.com/orgs/InKCre/projects/12)

## Why "InKCre"?

**In · K · Cre** = **In**formation → **K**nowledge → **Cre**ation, and sounds like _increase_.

Also known in Chinese as **第三持存** — _tertiary retention_.
