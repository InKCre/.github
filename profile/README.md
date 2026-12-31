# InKCre

**English** · [简体中文](https://github.com/InKCre/.github/blob/main/profile/README.zh-CN.md)

**You saved it. Now you can find it.**

The article is in your RSS reader, the thread is in your X bookmarks, the repo is somewhere in your GitHub stars, and the receipt is in an old mailbox. Each has its own search box, or none that works.

InKCre collects them into one database that you host. Search everything at once, or let Claude, ChatGPT and other AI assistants look things up for you.

**[Try it with Docker →](https://github.com/InKCre/impl-py#try-it-with-docker)**

## You remember the story, not the title

> Someone gave up on running Postgres and moved their small websites to SQLite. Where did I read that?

Search for `sqlite postgres`, and InKCre returns this first:

> **Some notes on starting to use Django**
>
> …After having a bad experience trying to operate Postgres and not being able to understand what was going on, I decided to run all of my small websites with SQLite instead…
>
> [jvns.ca](https://jvns.ca/blog/2026/01/27/some-notes-on-starting-to-use-django/)

Neither word is in the title. InKCre finds it because it saves the full article, along with the link to where it came from. This is a real result from the Docker setup, with one public blog loaded.

## What people can use it for

**Finding things again.** Put RSS articles, GitHub stars, X bookmarks, Telegram messages, newsletters and web clips behind one search box. If a post is later taken down, the text you already collected is still there.

**Letting AI use what you have read.** Connect an assistant through MCP and ask about your own material. It reads the items it finds and can point you to them, so you don't have to paste notes into every new chat.

**Searching old email.** Import mbox, Maildir and EML exports, or connect a mailbox over IMAP. Look up messages, newsletters and the people behind them along with everything else.

**Working across your everyday records.** Calendars, tasks, contacts and account books can live in the same library. An assistant you connect can search them, but it can only change a calendar or an account book after you allow that extension.

**Bringing in something we don't support yet.** Each source is an extension that you can install or [write yourself](https://inkcre.dev/developer/ecosystem/).

Items keep links to their origin and to each other, so you can go from an email to its sender, or from a bookmark to the post it quotes.

## Is it for you?

InKCre fits if your material is spread over several services, you want to keep it on a server you control, and you are comfortable with Docker and a terminal. Keyword search works without any AI service.

If you mainly want a polished bookmark app or a place to write notes, [other tools will suit you better](https://github.com/InKCre/impl-py#when-to-pick-something-else). InKCre is under active development, and the Mac app must be built from source for now.

## Repositories

| Repository | What it is |
| --- | --- |
| **[impl-py](https://github.com/InKCre/impl-py)** | **Start here.** The server, command line, MCP server and most sources |
| [impl-ts](https://github.com/InKCre/impl-ts) | The [web app](https://app.inkcre.dev) and the Chrome and Firefox extension |
| [impl-swift](https://github.com/InKCre/impl-swift) | The Mac app, which collects files from folders you choose |
| [impl-rs](https://github.com/InKCre/impl-rs) | A Rust server and library that work with the same database |
| [ext-reg](https://github.com/InKCre/ext-reg) | Tools for building and publishing extensions |
| [ui](https://github.com/InKCre/ui) | The design system and [Vue components](https://design.inkcre.dev) |
| [docs](https://github.com/InKCre/docs) | Product documentation and [inkcre.dev](https://inkcre.dev) |

Questions and ideas are welcome in [Discussions](https://github.com/orgs/InKCre/discussions). To contribute, start with the [contribution guide](https://inkcre.dev/developer/contributing).

InKCre stands for **In**formation → **K**nowledge → **Cre**ation, and sounds like *increase*.
