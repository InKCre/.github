# InKCre

**Information → Knowledge → Creation**

InKCre is an open-source, self-hostable system for **collecting, organizing, and reusing information — for people and agents**. It brings information from different sources into one durable, graph-based **info-base**, so what you have already encountered stays useful in future work.

[Website](https://inkcre.dev) · [Developer Guide](https://inkcre.dev/developer/) · [Architecture](https://inkcre.dev/developer/architecture)

[Discussions](https://github.com/orgs/InKCre/discussions) · [Get involved](https://github.com/InKCre/.github/blob/main/SUPPORT.md) · [Current work](https://github.com/orgs/InKCre/projects/12)

## The idea

Information is scattered across messages, feeds, documents, and apps. Capturing it is only the first step — the harder problem is making it remain useful after its original context has passed.

InKCre's answer is a graph-based **info-base**:

- A **Block** is one persisted information unit. A **Relation** is a directed semantic connection between Blocks.
- **Sources** collect from external systems. **Resolvers** interpret content with graph context. **Storage** owns the bytes. **Sinks** project the info-base into downstream apps and agents.
- **Retrieval** exposes lexical, semantic, and graph-navigation primitives — composed per task, not hidden behind one search box.
- **Organization** is explicit and additive: rumination, refinement, synthesis, supersession, evidence stance, referent anchoring, duplicate assertion. Collection does not auto-trigger AI processing.

Provenance is preserved end-to-end: source-authored facts, raw content, Resolver-derived meaning, and model-authored interpretation stay distinguishable.

## For agents

InKCre exposes an MCP Sink: external agents can recall information, read Blocks, expand graph context, find paths, and invoke typed Resolver methods. Agents can also participate in Organization — bounded graph operations validated against structural invariants.

## Engineering boundaries

<details>
<summary>Click to expand</summary>

- **Authoritative graph, derived support** — Blocks and Relations are authoritative; embeddings and lexical records are derived and rebuildable.
- **Interpretation and bytes are different responsibilities** — Resolvers own meaning; Storage owns bytes.
- **Persisted information outlives runtime enablement** — an installed decoder continues to interpret its persisted Blocks even when its Source is disabled.
- **Peers around shared authority** — Python, TypeScript, Rust, and macOS Peers share one info-base. PostgreSQL owns shared persisted state.

</details>

## Project structure

InKCre is a multi-repository project under active development.

- [`InKCre/impl-py`](https://github.com/InKCre/impl-py) — Python peer; owns schema/migrations, `inkcre-cli`, and first-party Python extensions · [Develop](https://github.com/InKCre/impl-py/blob/main/CONTRIBUTING.md)
- [`InKCre/impl-ts`](https://github.com/InKCre/impl-ts) — TypeScript peer; web app, browser extension, and first-party TypeScript extensions · [Develop](https://github.com/InKCre/impl-ts/blob/main/CONTRIBUTING.md)
- [`InKCre/impl-rs`](https://github.com/InKCre/impl-rs) — Rust core SDK and HTTP Peer · [Develop](https://github.com/InKCre/impl-rs/blob/main/CONTRIBUTING.md)
- [`InKCre/impl-swift`](https://github.com/InKCre/impl-swift) — native macOS Peer · [Develop](https://github.com/InKCre/impl-swift/blob/main/docs/development.md)
- [`InKCre/ui`](https://github.com/InKCre/ui) — design system and `@inkcre/ui-web` · [Develop](https://github.com/InKCre/ui/blob/main/CONTRIBUTING.md)
- [`InKCre/docs`](https://github.com/InKCre/docs) — canonical product truth Hub and [inkcre.dev](https://inkcre.dev) · [Develop](https://github.com/InKCre/docs/blob/main/README.md)
- [`InKCre/ext-reg`](https://github.com/InKCre/ext-reg) — Extension Developer Toolkit, extension runtimes, and legacy Registry implementation · [Develop](https://github.com/InKCre/ext-reg/blob/main/CONTRIBUTING.md)
- [`InKCre/agent-skills`](https://github.com/InKCre/agent-skills) — shared Agent asset catalog and common instructions

For changes spanning repositories, see the [contribution guide](https://inkcre.dev/developer/contributing). The [Kotlin CameraX sample](https://github.com/InKCre/impl-kotlin) is a historical Android project.

## Why "InKCre"?

**In · K · Cre** = **In**formation → **K**nowledge → **Cre**ation, and sounds like _increase_.

Also known in Chinese as **第三持存** — _tertiary retention_.
