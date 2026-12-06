# QuickTuto architecture

This diagram summarizes the implemented workflow at the disclosure level of the case study. It leaves internal policy, configuration and executable logic in the private application.

~~~mermaid
flowchart TD
    UI[React learner and tutor views] --> API[FastAPI workflow]
    API --> M[Skill and availability matching]
    M --> B[Booking and session lifecycle]
    B --> F[Chat and learning follow-up]
    B --> P[Sandbox checkout]
    P --> W[Signed webhook verification]
    W --> L[Receipt and tutor payable]
    L --> R[Trial balance check]
    API --> DB[(PostgreSQL)]
    L --> DB
~~~

The interface collects a request with a skill and working availability. The booking workflow connects tutor acceptance to sandbox checkout. The API verifies the callback before driving the receipt and payable workflow. PostgreSQL persists the workflow records so booking and financial outcomes can be inspected together.

The tests use synthetic data and check that duplicate callbacks are handled safely, an invalid signature is rejected, and a nonparticipant cannot access protected records. The diagram covers the verified local product path. Hosted calls and real payment systems are outside the case study.

