# Frequently asked questions

## What is PMP?

Personal Memory Protocol is a working name for a community proposal to explore interoperable and user-controlled personal data and long-term AI memory. It is currently a discussion draft, not an adopted or operational protocol.

## Is this a competitor to MCP?

No. MCP addresses connection with external tools and resources. PMP explores a memory-specific foundation: what portable memory records mean, how they change with time, and what constraints should govern their exchange. A future memory MCP server or another service could implement a compatible profile. PMP need not specify a new transport.

## Isn't OpenMemory already solving shared memory?

OpenMemory is directly relevant work in shared memory across compatible AI applications. PMP does not claim to invent shared memory. Its proposed focus is common, independently implementable semantics and governance across different implementations. An important first step is determining whether a separate specification is needed at all.

## Where does memory live?

The proposal does not mandate a central service or database. A person could choose a local store, a self-hosted provider, a Solid-compatible Pod, or another trusted implementation. A supported client would request permission appropriate to its task.

## Does this mean every assistant can see everything about me?

No. Shared memory must remain selectively accessible. The proposed policy model emphasizes consent, purpose limitation, least privilege, separate read/write scopes, revocation, and protections for sensitive and third-party information. These are desired properties, not guarantees of any current system.

## Is memory the same as chat history?

No. A conversation transcript is a record of interaction. A durable memory record may represent a selected fact, preference, assertion, goal or event, along with dates, source, uncertainty, status and access policy. Raw transcripts can remain separate.

## What if two assistants disagree or a memory becomes inaccurate?

The proposal should support provenance, explicit uncertainty, user correction and revision conflict handling. A model's inference must never automatically become a verified fact. A lack of recent conversation is not proof that an event has ended.

## Can revocation erase all previous copies?

No. Revoking a grant can stop future authorized retrieval, but cannot by itself erase information already obtained. Copies, retention, backups and derived data need honest, separate controls and documented limitations.

## Will PMP require providers to adopt a particular database, model or transport?

No. The intended scope is interoperable memory semantics and governance. Storage, inference, retrieval and transport are implementation choices subject to compatible policy and future conformance requirements.

## How can I participate?

Start with the [manifesto](MANIFESTO.md), [related work](RELATED-WORK.md), [discussion draft](SPECIFICATION.md) and [roadmap](ROADMAP.md). Suggest missing requirements or prior art in a [GitHub issue](../../issues/new). Please use fictional examples only.
