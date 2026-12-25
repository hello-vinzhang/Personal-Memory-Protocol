# Let Memory Belong to Users, Not Platforms

**Personal Memory Protocol (PMP)** — an open initiative for interoperable, user-controlled AI memory.

[中文](README.zh-CN.md) · [Manifesto](MANIFESTO.md) · [Draft specification](SPECIFICATION.md) · [Use cases](USE-CASES.md)

## Why this matters

As AI assistants become part of everyday life, people share more than isolated prompts: they share evolving goals, relationships, preferences, projects and significant life events. Today those memories are often distributed across providers and account histories. Changing assistants can mean losing continuity, even when the underlying information is still elsewhere.

Imagine a person who spent several months discussing a family member's medical treatment with an assistant. Later, the situation was resolved and the conversations stopped. When they turn to a different assistant a year later, that assistant knows nothing of that period. The first assistant may also be unable to retrieve all relevant history. The problem is not simply a missing search result. It is the fragmentation of a person's own digital context.

*This example is fictional. No actual person's health or private history is published in this repository.*

## Our proposal

We invite AI providers, developers, privacy researchers and standards communities to collaborate on an open specification for personal AI memory.

Our goal is to separate **memory** from **the model**. A user should be able to choose a trusted memory store, and grant an assistant narrowly scoped, revocable access to the context needed for a particular task.

```mermaid
flowchart TD
  A[AI assistant A] --> P[Interoperable memory interface]
  B[AI assistant B] --> P
  C[Local AI assistant] --> P
  U[User: consent and control] --> P
  P --> V[(User-controlled memory store)]
```

A portable memory record should represent what happened, when it happened, how the information is known, who is permitted to access it, whether it is still current, and whether an ongoing event has been resolved. Portability should never imply unrestricted sharing.

## What we ask AI providers to support

1. User-initiated export and import of structured memories, with documented semantics.
2. Open interoperability with user-authorized memory stores.
3. Granular access, including separate read and write permissions, transparent audit logs and revocation.
4. Reliable handling of updates, disagreement, provenance, expiry and deletion.
5. Independent, vendor-neutral governance and conformance tests.

## Build on what exists

MCP already defines a way for AI applications to connect to external tools and data, including an authorization framework. Solid explores user-controlled data stores and interoperable access. JSON Schema can describe portable data structures. Existing data exports are valuable, but export alone does not guarantee semantic interoperability or safe live access.

PMP is a working name for a proposal to explore the **memory-specific semantic and governance layer** on top of compatible existing technologies. The initiative does not claim novelty for all of these ideas, and it should reuse existing standards wherever possible.

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Solid Project](https://solidproject.org/about)
- [JSON Schema 2020-12](https://json-schema.org/draft/2020-12)

## Project status

This is a community discussion draft, not a formal standard or an implemented service. No vendor support is claimed.

| Document | Purpose |
|---|---|
| [Manifesto](MANIFESTO.md) | Principles and public appeal |
| [Specification](SPECIFICATION.md) | Initial technical design and open questions |
| [Use cases](USE-CASES.md) | Fictional examples and expected behavior |
| [Memory schema](schemas/memory-record.schema.json) | Illustrative machine-readable record |
| [Example](examples/memory-record.json) | Synthetic example conforming to the illustrative schema |
| [Contribution guide](CONTRIBUTING.md) | How to participate |

## Join the discussion

Which memory concepts can be standardized today? Which existing standards should be reused? What guarantees are needed before a user should trust a shared memory service?

Open an issue to propose an improvement or share a **fictional or fully anonymized** use case. Please do not post real private information, medical records, secrets, or credentials.

**Models may change. A person's memory should remain theirs.**
