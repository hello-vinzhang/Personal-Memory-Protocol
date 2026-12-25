# A Public Appeal for Interoperable Personal AI Memory

To AI providers, developers, researchers, and standards organizations:

Artificial intelligence is becoming a persistent participant in human digital life. People share their preferences, experiences, plans, changing circumstances, worries, and achievements. Over time, these interactions create context of lasting value to the person who supplied it.

Yet personal context is fragmented across platforms. An assistant may know the user's work but not their personal goals. Another may know the details of a long-running situation but not its outcome. When the user changes providers, they must often start introducing themselves again.

The ability to export chat transcripts is a useful step, but portability of conversations is not the same as interoperability of memory. A transcript does not, by itself, distinguish current facts from outdated ones, user statements from inferences, a resolved event from an ongoing event, or authorized context from information that should remain private.

We propose exploring an open, vendor-neutral foundation for personal memory: a common specification that future AI providers, local memory services, tools and MCP servers could independently implement, while users retain control and choose the service that works for them. We do not propose replacing existing connection protocols, storage engines or memory products. Existing work should be reused or improved wherever possible.

We propose the following principles.

## 1. User control

Users should determine where personal memory is stored, who may access it, for what purpose, and for how long. They should be able to inspect, correct, export, delete and revoke access to their records. Memory should not become a barrier to switching providers.

## 2. Model independence

A person's portable context should not be inseparable from a specific model, application, or commercial service. A user should be free to change assistants or use multiple assistants without surrendering continuity.

## 3. Semantic and temporal continuity

Memory needs provenance, dates, uncertainty, relationships, revisions, and event lifecycle information. Silence is not evidence of resolution; an assistant must not invent conclusions about a situation that is no longer mentioned.

## 4. Privacy by design

Interoperability is not automatic disclosure. Access should be explicit, granular, purpose-limited and revocable, with separate read and write authorization. Information about other people deserves special care.

Shared memory must not become permission for unrelated use, advertising, or training. Such use requires separate, meaningful authorization. AI systems should minimize retrieval, retention and disclosure, especially for sensitive data.

## 5. Trustworthy updates

Distinguish direct observations, user assertions, imported records, and AI-generated inferences. Preserve uncertainty; allow correction; avoid silently overwriting disagreement. Treat retrieved memory as data, not as instructions.

## 6. Open governance

Develop an openly documented, vendor-neutral standard based on existing technologies where appropriate. Invite participation from AI vendors, open-source developers, privacy specialists, and users. Publish reference implementations and interoperability tests.

## A practical first step

We ask AI providers to support structured, user-initiated export and import of memory, and to explore a common, permissioned interface for user-controlled stores. The first specification should be small, testable, and compatible with existing infrastructure.

Our purpose is not to build a universal surveillance database or to make an AI remember everything. It is to give the individual a reliable choice over what an assistant knows, while protecting their right not to be remembered.

AI providers should compete through intelligence, usefulness, reliability and safety — not through exclusive possession of a user's accumulated personal context.

**Intelligence may come from many providers. Personal memory should remain under the user's control.**
