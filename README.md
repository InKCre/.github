# InKCre · Community and project guide

[InKCre](profile/README.md) is a self-hosted personal knowledge base for people, apps and AI agents.
Explore how to reuse notes, bookmarks, email and files across tools, with the original sources behind your conclusions.

- [Run the Python server or connect an AI assistant over MCP](https://github.com/InKCre/impl-py)
- [Use the web app and browser extension](https://github.com/InKCre/impl-ts) or [collect files on macOS](https://github.com/InKCre/impl-swift)
- [Find a repository](profile/README.md#project-structure) · [Get help](SUPPORT.md) · [Join a discussion](https://github.com/orgs/InKCre/discussions)

## How does AI agent memory work in InKCre?

For a new conversation to pick up an earlier decision, keep the evidence in your knowledge base.
[Connect your assistant over MCP](https://inkcre.dev/guide/sinks/chatgpt), give it read access and try asking it something you can check.

> Which date did we agree on? Find the original email and check later messages for a change. Quote both if they disagree.

The [MCP server](https://github.com/InKCre/impl-py/blob/main/docs/30-unit-tdd/mcp-sink.md) lets an authorized assistant search and read those records. Connecting it doesn't automatically save your chats. Saving a new conclusion requires a separate, authorized action.

**Working on the InKCre codebase?** [Agent skills](https://github.com/InKCre/agent-skills) provide instructions for coding agents. They don't grant access to your personal data.

## Community files

- [Git and GitHub governance](./GOVERNANCE.md)
- [Verification and test policy](./TESTING.md)
- [Contribution guide](./CONTRIBUTING.md)
- [Organization profile](./profile/README.md)
- [Default pull-request template](./.github/pull_request_template.md)

Product, system, and public website documentation belongs to
[InKCre/docs](https://github.com/InKCre/docs) and is published at
[inkcre.dev](https://inkcre.dev).

Each product repository maintains its own CI, release and deployment workflows.
