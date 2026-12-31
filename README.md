# ![InKCre · Community and project guide](.github/banner.svg)

**English** · [简体中文](README.zh-CN.md)

[InKCre](profile/README.md) is a self-hosted personal knowledge base for people, apps and AI agents.
You can keep reading, taking notes and receiving email in different places. InKCre lets you connect the material across those tools and trace what you learned back to the original sources.

[Python server](https://github.com/InKCre/impl-py) · [Self-host](https://inkcre.dev/self-hosted/) · [Connect to an instance](https://inkcre.dev/guide/connect) · [Project map](profile/README.md#project-structure) · [Contribute](CONTRIBUTING.md) · [Get help](SUPPORT.md) · [Discussions](https://github.com/orgs/InKCre/discussions)

## Personal knowledge management across apps

Start with a question you already have. Each example uses a different part of the same knowledge base.

| What do you need? | Where to start |
| --- | --- |
| “How do I keep a quote with its source?” | Use the [web clipper](https://github.com/InKCre/impl-ts) to save just the passage you need. Search it later alongside your notes and open the source link. |
| “Which articles did that newsletter recommend?” | [Follow the links in an issue](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#从一期刊物补采推荐原文) or set rules for future issues. |
| “Can I still use an email archive from my old account?” | [Preview an EML file or import MBOX or Maildir](https://github.com/InKCre/impl-py/blob/main/extensions/mail/docs/user/README.md#导入本地邮件归档), including attachments. |
| “Can I bring my existing files?” | [Choose folders on your Mac](https://github.com/InKCre/impl-swift). Collect text from supported files and decide which originals to archive. |

## How does AI agent memory work in InKCre?

For a new conversation to pick up an earlier decision, keep the evidence in your knowledge base.
[Connect your assistant over MCP](https://inkcre.dev/guide/sinks/chatgpt), give it read access and try asking it something you can check.

> Which date did we agree on? Find the original email and check later messages for a change. Quote both if they disagree.

The [MCP server](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/mcp-sink.md) lets an authorized assistant search and read those records. Connecting it doesn't automatically save your chats. Saving a new conclusion requires a separate, authorized action.

**Working on the InKCre codebase?** [Agent skills](https://github.com/InKCre/agent-skills) provide instructions for coding agents. They don't grant access to your personal data.

## Community files

Start with [open issues](https://github.com/issues?q=org%3AInKCre+is%3Aissue+is%3Aopen) or [bring an idea to the community](https://github.com/orgs/InKCre/discussions/categories/ideas). Pick the implementation that owns the change in the [project map](profile/README.md#project-structure).

- [Git and GitHub governance](./GOVERNANCE.md)
- [Verification and test policy](./TESTING.md)
- [Contribution guide](./CONTRIBUTING.md)
- [Organization profile](./profile/README.md)
- [Default pull-request template](./.github/pull_request_template.md)

Product, system, and public website documentation belongs to
[InKCre/docs](https://github.com/InKCre/docs) and is published at
[inkcre.dev](https://inkcre.dev).

Each product repository maintains its own CI, release and deployment workflows.
