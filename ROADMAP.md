# Roadmap

PMP is currently an independent discussion initiative. This roadmap is a proposed sequence of work, not a promise of dates, vendor support, adoption or completed implementation.

## Phase A — Define the problem and gather evidence

**Current phase**

- Publish a clear manifesto, scope, motivating scenarios and related-work survey.
- Welcome critique from users, implementers, privacy researchers and standards participants.
- Identify overlapping projects and evaluate whether to extend an existing specification.
- Publish a versioned discussion draft with attribution and documentation licensing; evaluate future governance, patent policy and name availability before formal standardization.

**Exit criterion:** A documented problem statement, a credible prior-art assessment and agreement on the smallest useful interoperability scope.

## Phase B — Develop an interoperable profile

- Define terminology and common memory concepts independently of implementation.
- Specify temporal semantics, provenance, uncertainty, revisions and lifecycle.
- Define permission and portability requirements, including third-party data and deletion limitations.
- Decide how to reuse transport and authorization standards (including MCP, where relevant).
- Separate normative requirements from illustrative data and examples.

**Exit criterion:** A reviewed, versioned draft and implementable conformance requirements with clearly documented unresolved questions.

## Phase C — Validate through independent implementations

Only after sufficient agreement on scope:

- Invite multiple memory services or agents to implement the profile.
- Publish synthetic fixtures and conformance tests.
- Test export/import, scoped retrieval, update conflicts, and revocation under defined assumptions.
- Solicit independent privacy and threat-model reviews.

**Exit criterion:** Demonstrated exchange between independent implementations and documented limitations.

## Phase D — Explore standardization and wider adoption

- Determine an appropriate venue, governance process and maintenance model.
- Present evidence and implementation feedback to relevant communities.
- Iterate protocol versions openly, including backwards-compatibility and deprecation policy.

The goal is a useful common foundation, not necessarily a standalone specification. If existing work is a better home, collaboration there should take priority.
