# Related work and interoperability landscape

This living survey identifies important existing approaches. It is not exhaustive, does not claim that PMP is novel, and does not imply affiliation or endorsement. The project should reuse or contribute to compatible existing standards whenever appropriate.

## Existing projects and standards

| Work | What it addresses | How it informs PMP |
|---|---|---|
| [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) | A protocol for connecting AI apps to external resources and tools; HTTP authorization mechanisms are defined in its specification. | Examine a memory-specific semantic profile carried by MCP rather than reinventing transport and connection. |
| [OpenMemory MCP (Mem0)](https://mem0.ai/blog/introducing-openmemory-mcp) | A local-first persistent memory layer intended to share context among MCP-compatible clients. | Directly relevant prior art. Learn from existing memory workflows and investigate portable record semantics, transfer, provenance and independent implementations. |
| [Solid](https://solidproject.org/about) | User-controlled data stores (Pods) and interoperable access to data. | Evaluate whether memory records can live in user-controlled stores with established access mechanisms. |
| [Letta memory](https://docs.letta.com/configuration/memory) | Persistent agent memory with inspectable, editable memory files and a revision history. | Learn from structured, durable agent memory and update semantics. |
| [JSON Schema 2020-12](https://json-schema.org/draft/2020-12) | Machine-readable descriptions and validation of JSON structures. | A useful way to express illustrative portable data formats, without prescribing storage or retrieval. |
| [ChatGPT data export](https://help.openai.com/en/articles/7260999-exporting-your-chat-history-and-data) | User-initiated account history and data export. | Illustrates the value of export; a memory interoperability profile would additionally need portable semantics and authorized access. |

## Candidate interoperability gap

A common connection mechanism does not, by itself, prescribe how independent memory implementations should represent the distinction between a fact, a user preference and an inference; how to identify a resolved event; or how to retain provenance, permissions and revisions when transferring memory.

Conversely, these capabilities may already exist in overlapping projects or standards. The initiative should determine what is missing **through comparison and collaboration**, not by assuming that existing projects lack particular features.

## Questions to research before a formal proposal

- Can an existing specification or working group host a memory interoperability profile?
- Which portable concepts and vocabularies already exist?
- How do different memory providers handle revision conflicts, disputed facts, expiry, deletion and consent?
- Can independent implementations exchange records without privately agreeing on meaning?
- Which aspects are best handled by existing authorization and data-portability mechanisms?
- Is a separate standard justified, or is a contribution to an existing initiative preferable?

The intended deliverable is a useful, vendor-neutral specification or profile, not a replacement for working products. Suggestions and corrections are welcome via [GitHub Issues](../../issues/new).
