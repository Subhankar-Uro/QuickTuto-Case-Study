# QuickTuto Case Study

## Getting from a learning request to a reconciled booking

A learner starts with a particular skill, while a tutor can only take work that fits their expertise and availability. A marketplace has to bring those two facts together, then keep booking state, payment state and session access consistent. I designed and built QuickTuto to test that workflow end to end.

This case study presents the workflow, architecture and verified synthetic evidence. The complete React, FastAPI and PostgreSQL application remains private.

![Synthetic match results showing an eligible tutor for a specific skill](images/01-matched-tutor.png)

## A complete learning workflow

Skill discovery, marketplace fulfillment and continuity solve separate problems. A learner needs a qualified tutor at an available time. The tutor needs a request that fits their expertise. Both need a reliable booking and a session record that supports follow-up. I designed and implemented the prototype, from SkillGraph-backed discovery and sessions to signed sandbox payments and reconciliation.

| Explore | What is documented |
| --- | --- |
| [Product lifecycle](PRODUCT_LIFECYCLE.md) | SkillGraph, qualified supply, session delivery, immediate and delayed verification, Passport and continuity |
| [System architecture](ARCHITECTURE.md) | React interface, FastAPI services, PostgreSQL and sandbox transaction boundaries |
| [Business evaluation](BUSINESS_CASE.md) | Marketplace viability questions, buyer and tutor value, pilot design and unit-economics concepts |

The six screenshots follow the verified synthetic journey. The repository is a case-study candidate. [Verification conditions and reproduction boundary](VALIDATION.md).

## How the workflow works

| Step | Product decision | Evidence |
| --- | --- | --- |
| Discover | A skill-tagged request narrows the search. Eligibility and availability determine which tutor can take the booking. | [Matched tutor](images/01-matched-tutor.png) |
| Book and pay | Tutor acceptance advances the booking. Checkout uses a local sandbox provider. | [Sandbox checkout](images/02-sandbox-checkout.png) |
| Deliver | The confirmed booking connects to session activity and tutor response. | [Session view](images/03-session.png) |
| Follow up | A learning record connects the session to a capsule and retention check. | [Learning Passport](images/04-learning-passport.png) |
| Record | The payment flow produces a learner receipt. | [Synthetic receipt](images/05-paid-receipt.png) |
| Reconcile | The system records the tutor payable and checks the sandbox trial balance. | [Tutor ledger](images/06-tutor-ledger.png) |

**Matching rationale.** A narrowly described skill helps a learner see why a tutor was surfaced. Availability constrains which matches can turn into bookings. The synthetic journey verified an exact skill-tagged request and an eligible tutor who accepted it. Match quality across a real marketplace remains unevaluated.

**Transaction integrity.** The verified path checked a signed sandbox webhook, a persisted learner receipt, the tutor payable and a zero trial balance. Focused tests covered duplicate delivery and rejected an invalid signature. Authorization checks kept unrelated accounts out of protected booking and financial workflows.

See the [architecture and control boundaries](ARCHITECTURE.md) and [verification results](VALIDATION.md).

## Practical business applications

The design can be evaluated as a starting point for tutoring marketplaces, structured skills coaching or internal expert scheduling. Its useful operational questions are whether qualified matches turn into sessions, whether interrupted transactions reconcile, and whether staff can resolve exceptions from an auditable trail. Those are proposed uses and evaluation criteria. The evidence here is from synthetic accounts and sandbox transactions. It establishes no commercial outcome.

[Marketplace state transitions and business evaluation](WORKFLOW.md).

## Attribution and usage

Original materials by Soumya Subhankar Ranasingh are provided for portfolio inspection and technical discussion. Existing third-party terms apply to their respective materials. See the [copyright and usage notice](COPYRIGHT.md) for permissions and contact details.
