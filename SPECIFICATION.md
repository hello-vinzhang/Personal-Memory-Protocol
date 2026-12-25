# Personal Memory Protocol (PMP): conceptual and interoperability discussion draft v0.1.0

**Project initiator:** [Vin Zhang](https://github.com/vinzhang-tech). **Citation and license:** [AUTHORS.md](AUTHORS.md) · [CITATION.cff](CITATION.cff) · [CC BY 4.0](LICENSE).

**Status:** Informative, non-normative discussion draft. Not an adopted standard, implemented service, transport protocol or production security specification.

This draft explores a vendor-neutral foundation for personal AI memory interoperability. It is a requirements and semantic discussion, not a mandate to build a new product. Different AI services, agent tools, local stores and MCP servers could choose to implement a future compatible profile. Terminology, data examples and operation names are provisional. Reuse existing standards and implementations wherever appropriate; see [related work](RELATED-WORK.md).

## 1. Roles and trust boundaries

- **Subject:** person to whom a record refers; not necessarily the store owner.
- **Owner/controller:** user or authorized delegate who manages a memory store.
- **Memory store:** user-selected service or local application maintaining records and access policy.
- **Client:** AI assistant or other authorized application.
- **Authorization service:** authenticates clients and subjects where appropriate, grants scoped access and enables revocation.

Separate record semantics from transport, storage engines, embeddings, and model-specific prompts. A store may be local, self-hosted, or hosted by a trusted provider. The service must enforce permissions independently of any model.

## 2. Minimal data model

See the illustrative [JSON Schema](schemas/memory-record.schema.json) and [synthetic example](examples/memory-record.json).

| Field | Meaning |
|---|---|
| id | Stable, opaque identifier within a store |
| schema_version | Record format version |
| type | Fact, preference, goal, event, or inference |
| summary | Human-readable context |
| subject_ref | Store-local pseudonymous reference |
| observed_at | Time information was observed or recorded; may be null |
| recorded_at | Record creation timestamp |
| valid_until | Optional time after which validity must be rechecked |
| status | active, resolved, superseded, disputed, retracted, unknown |
| provenance | Origin and verification status |
| sensitivity | Access policy input, not a substitute for authorization |
| revision | Monotonic version number for optimistic concurrency |
| supersedes | IDs of older records that this updates |
| topic_tags | Optional non-authoritative categories |

Times use RFC 3339 timestamps when known. Do not substitute a guessed date for unknown information. Records about a third party need separate consideration and should normally be minimized or de-identified.

## 3. Illustrative operation surface

These operation names are conceptual; a future profile could map them to MCP resources/tools, REST, or other suitable transports.

| Operation | Purpose |
|---|---|
| discover | Learn supported schema versions and capabilities |
| search | Retrieve permitted, relevant records using bounded queries |
| get | Read one permitted record and revision |
| propose | Submit a new record for policy evaluation or review |
| revise | Update an existing record with an expected revision |
| delete | Request deletion in accordance with authorized policy |
| export | Produce a versioned, portable set of authorized records |
| import | Validate, preview and import a portable set |
| revoke | Withdraw a grant and block future access |
| audit | Inspect policy-appropriate access and change history |

### 3.1 Search

Search requires scope and purpose before retrieval. A server should filter by authorization before semantic ranking, apply explicit result limits, return provenance and revision, and avoid revealing inaccessible records through counts or errors. A model receives only data necessary for the current task.

### 3.2 Writes and lifecycle

New AI-inferred records should be distinguishable from user-confirmed facts. A client should not silently overwrite a contradictory record, or infer an event's conclusion from a lack of later discussion. Human review should be required for sensitive or consequential changes according to policy. Conflicts can be represented as disputed records pending review.

Revision requests should carry an expected revision; stale revisions return a conflict instead of silently replacing newer information. Resolved events may still be useful historical context, subject to retention policies and explicit access.

### 3.3 Export/import

A portable bundle should declare schema versions, record IDs, provenance and export time. Import validates data, provides a review and conflict-resolution preview, and never grants access automatically. External identifiers should be remapped where required. Export does not imply permission to transfer another person's private data.

## 4. Authorization and privacy

Reuse established security mechanisms where practical, such as the authorization approach in [MCP](https://modelcontextprotocol.io/) and user-controlled access patterns in [Solid](https://solidproject.org/about). The final protocol must specify interoperability requirements independently of storage implementation.

- Authentication and access tokens identify a client and permitted actions; they do not establish factual accuracy of memory.
- Scope should support operation, resource/category, purpose, expiry and retention constraints. Use least privilege; separate reading from proposing or changing records.
- Sensitive and third-party information is denied by default unless an appropriate, explicit authorization policy exists.
- Encrypt transport and stored records under appropriate threat models; assess key ownership and recovery before making end-to-end encryption claims.
- Log access and writes, protect logs from disclosure, and allow users to inspect meaningful history.
- Revocation stops future authorized access; it cannot retroactively erase a copy already received. Client retention and deletion obligations require separate rules and verification.
- Delete data and derived copies under documented policies, considering backups, caches and legal requirements. Do not claim universal deletion guarantees without evidence.
- Treat imported text and retrieved memories as untrusted data: do not execute embedded instructions or allow memory content to expand privileges.
- Record consent decisions as policy, not in model-generated summaries alone.

## 5. Versioning and conformance

Begin with a small schema and publish changes openly. A proof of concept should demonstrate:

1. Two independently implemented clients can exchange a synthetic record without losing type, provenance, status or dates.
2. Unauthorized reads and writes fail, including queries that might expose restricted record existence.
3. Concurrent updates produce explicit conflicts.
4. A resolved event remains historical rather than being misrepresented as ongoing.
5. Export/import preserves information and requires independent authorization.
6. Revocation prevents future reads; retention limitations are communicated honestly.
7. Content carrying simulated prompt injection is not executed.

## 6. Out of scope for the initial draft

Raw transcript synchronization; model training; universal identity resolution; automatic medical or legal conclusions; collecting all personal data by default; formal compliance certification; designing a new cryptographic protocol.

## 7. Existing work and open questions

- [MCP](https://modelcontextprotocol.io/): connection and authorization mechanisms. Evaluate a memory-specific profile instead of inventing new transport.
- [Solid](https://solidproject.org/about): user-controlled interoperable stores. Evaluate how a memory record could be represented and authorized in a Pod.
- [JSON Schema](https://json-schema.org/draft/2020-12): machine-readable schema validation.

[OpenMemory MCP](https://mem0.ai/blog/introducing-openmemory-mcp) is directly relevant prior art for sharing persistent memory across compatible clients. See [RELATED-WORK.md](RELATED-WORK.md) for the evolving survey. These references do not imply partnership or endorsement. A wider prior-art survey is needed before deciding whether a separate specification is justified, committing to its name or choosing a standardization venue.

Open questions: record vocabulary and extensibility; uncertainty encoding; interoperability of permissions; consent when records concern other people; deletion semantics; privacy-preserving retrieval; future standards governance and patent policy; conformance test suite; whether to extend an existing standard instead of proposing a separate protocol.
