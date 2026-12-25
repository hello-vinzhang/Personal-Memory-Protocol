# Personal Memory Protocol

<p align="center">
  <img src="media/pmp-social.png" alt="Personal Memory Protocol — Models change. Memory belongs to you." width="960">
</p>

<p align="center">
  <strong>Many AI agents. One continuous personal memory.</strong>
</p>

[中文](README.zh-CN.md) · [Manifesto](MANIFESTO.md) · [Discussion draft](SPECIFICATION.md) · [Use cases](USE-CASES.md) · [Related work](RELATED-WORK.md) · [FAQ](FAQ.md) · [Roadmap](ROADMAP.md) · [Release v0.1.0](https://github.com/vinzhang-tech/Personal-Memory-Protocol/releases/tag/v0.1.0)

> **Status: discussion draft v0.1.0.** PMP is a working name for an independent open-standard initiative, not an adopted standard, product, service or implemented protocol. No vendor endorsement is implied.

**Persistent archive:** [v0.1.0 version DOI](https://doi.org/10.5281/zenodo.25635666) · [All versions DOI](https://doi.org/10.5281/zenodo.25635665). The Zenodo deposit preserves the original GitHub release snapshot.

## The problem

Your memories and personal context should not disappear when you change AI assistants.

Imagine discussing a professional learning goal with one agent for months. You complete the goal, then switch to a different assistant. The new assistant cannot distinguish the past goal from your present circumstances. Even a transcript export may not preserve which information is current, its source, or the conditions under which it may be shared.

This fictional example illustrates a broader issue: fragmented personal information and memory across providers, agents, models and tools.

<p align="center">
  <img src="media/pmp-architecture.png" alt="Today: separate memory silos. Proposed: a user-controlled memory store accessed through an interoperable memory specification." width="960">
</p>

## The proposal

Personal Memory Protocol (PMP) proposes a **vendor-neutral foundation for personal memory interoperability**. Users should be able to choose which information is retained, how it is represented, and which AI systems may access it.

It should make memory portable in meaning, not merely in bytes.

| Principle | What it enables |
|---|---|
| User control | Inspect, correct, export, delete and revoke access |
| Model independence | Switch or combine models, agents and tools without rebuilding context |
| Shared semantics | Distinguish facts, preferences, events, goals and inferences |
| Temporal continuity | Carry dates, provenance, uncertainty, revisions and event outcomes |
| Permission boundaries | Limit access by purpose and scope, with no automatic disclosure |
| Open interoperability | Independent implementations and verifiable conformance |

## A foundation, not another AI product

PMP aims to define the meaning, lifecycle and portability requirements of personal memory. It does not require a particular AI model, vector database, storage provider, user interface, transport or deployment architecture.

A future memory service, local application or MCP server could implement a PMP-compatible profile; an AI application could consume that profile. MCP can provide one possible connection mechanism. Existing memory and personal-data projects already address important parts of this problem, including OpenMemory, Solid and Letta.

The question for this initiative is whether a common memory-specific semantic and governance profile would make these different approaches more interoperable — and whether it should be proposed as an extension of existing work rather than a separate standard.

**We invite existing projects and vendors to help define that foundation.** See [related work](RELATED-WORK.md).

## Explore the proposal

| Document | Purpose |
|---|---|
| [Manifesto](MANIFESTO.md) | A public appeal and the principles behind PMP |
| [Discussion draft](SPECIFICATION.md) | Proposed terminology, requirements and open questions |
| [Use cases](USE-CASES.md) | Fictional examples and expected behavior |
| [Frequently asked questions](FAQ.md) | Scope, relationship to MCP, privacy and adoption |
| [Related work](RELATED-WORK.md) | Existing standards and memory initiatives |
| [Roadmap](ROADMAP.md) | Milestones, decision points and research priorities |
| [Illustrative memory schema](schemas/memory-record.schema.json) / [synthetic record](examples/memory-record.json) | Non-normative examples to ground discussion |

## Participate

- [Open an issue](../../issues/new) to propose a requirement, identify existing work or raise a privacy concern.
- Read the [contribution guide](CONTRIBUTING.md) before submitting examples or proposals.
- We welcome criticism and collaboration from providers, independent developers, researchers and users.

Please use synthetic or fully anonymous examples. Never publish personal records, health information, credentials or confidential workplace data.

## License and attribution

**Initiated and maintained by [Vin Zhang](https://github.com/vinzhang-tech).** See [AUTHORS.md](AUTHORS.md) and the [citation metadata](CITATION.cff).

Unless otherwise indicated, original documentation, specification text, diagrams and non-normative example records/schemas in this repository are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), to the extent that the contributors hold rights in those materials. See the full [LICENSE](LICENSE).

When reusing licensed material, attribute the Personal Memory Protocol initiative and the credited contributors, link to the original repository and license, and indicate modifications as required by CC BY 4.0. Third-party references remain subject to their own terms. The license does not grant trademark rights, imply endorsement, or create an exclusive right over the underlying ideas. Any future production software may be separately licensed.

**Models can change. Personal memory should remain under the user's control.**
