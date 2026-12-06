# Marketplace workflow and business boundaries

The case study follows the handoffs that determine whether a tutoring request becomes a delivered, traceable session. A learner states the skill they want, an eligible tutor accepts, the sandbox payment advances checkout, and session and learning records capture follow-up. Authorization and accounting sit at different boundaries. Tutor eligibility is a condition on booking; the receipt and tutor payable verify the financial record expected for the tested event.

~~~mermaid
stateDiagram-v2
  [*] --> Request
  Request --> TutorAccepted: test tutor accepts
  TutorAccepted --> SandboxCheckout
  SandboxCheckout --> Confirmed: signed local provider callback
  Confirmed --> Session
  Session --> FollowUp
  FollowUp --> [*]
~~~

This is the observed synthetic path in the six screenshots. It omits private ranking details, pricing, exception states and internal data model. Duplicate delivery and invalid signatures were checked separately. A test event entered once does not establish settlement, refunds, or payouts with a live provider.

**Potential value.** Learning teams could test whether exact-skill discovery reduces the time to connect to a qualified tutor. Operations teams could evaluate whether a traceable payment and tutoring handoff reduces time spent diagnosing exceptions. Test these on a consenting pilot against a simple manual baseline and record failed matches, abandoned bookings and ledger mismatches. This project reports no measured commercial or learning outcome.
