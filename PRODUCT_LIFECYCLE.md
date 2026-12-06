# Product lifecycle and evidence

QuickTuto explores how to move from a specific gap in understanding to qualified help, a delivered session and useful follow-up. Broad subject labels can pair a learner with the wrong skill. One-off sessions can also lose the learning context once the booking closes. The prototype uses a skill graph and session-linked records to make the journey inspectable.

~~~mermaid
flowchart TD
    A["Discover a granular skill"]
    B["SkillGraph and available qualified tutors"]
    C["Request, acceptance and sandbox checkout"]
    D["Session and learning capsule"]
    E["Immediate or later assessment where available"]
    F["Learning Passport and follow-up"]
    G["Receipt, tutor payable and reconciliation"]
    A --> B --> C --> D --> E --> F
    C --> G
    D --> F
    F --> A
~~~

| Capability | Status and review evidence |
| --- | --- |
| Skill discovery and SkillGraph | Implemented skill-organized discovery and a versioned domain model. The case-study match capture shows a granular synthetic request. Ranking implementation and private graph data stay outside the release. |
| Qualified match and availability | Implemented eligibility and availability boundaries; a test tutor accepts and advances the synthetic booking. Result quality across a live marketplace remains unevaluated. |
| Session and learning continuity | Implemented session and capsule/follow-up records. The capture shows the session flow. Related private test evidence covers the service handoff. |
| Learning verification | Scoped immediate checks and delayed follow-up where supported by the skill. The synthetic journey exercises a check and a retained record. It does not establish efficacy, check coverage across all skills or improvements in knowledge. |
| Learning Passport | Implemented learner-facing record of selected session activity, checks and follow-up. The case study shows a synthetic Passport. Its product purpose is continuity across sessions. |
| Marketplace reliability | Verified signature checks, duplicate delivery handling and reconciliation of receipt and tutor payable in the sandbox. The case study does not establish live settlement or production uptime. |
| Next steps | Proposed supervised pilot, wider validated assessment coverage, accessible experience checks and qualification of hosted services. |

[Architecture](ARCHITECTURE.md) · [Transaction walkthrough](WORKFLOW.md) · [Validation](VALIDATION.md) · [Business evaluation](BUSINESS_CASE.md)
