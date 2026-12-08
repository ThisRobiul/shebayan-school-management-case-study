# Testing · School & Institute Management System

## Proposed acceptance matrix

| Layer | Scenario | Expected outcome |
| --- | --- | --- |
| Unit | Apply domain rule at valid, minimum and invalid values | A guardian sees the approved result version after class, rules and release are checked. |
| Integration | Exam officer publishes with a missing score | Denied. No protected state changes. |
| API | unique score per batch/enrollment/subject; validate score scale; unique release per learner and version | Guardian requests unrelated learner |
| UI | Navigate the primary flow at 390px with keyboard and visible feedback | Controls remain reachable and outcomes are announced. |
| E2E | Create a grading batch → Enter and validate scores → Review exceptions and approve → Publish a versioned snapshot | No release and actionable validation feedback |
| Concurrency | Missing practical mark blocks publish | The domain constraint remains true and the rejected operation leaves no partial state. |
| Recovery | Stop the worker after commit and replay after restart | Effects are retried without duplicate records. |
| UAT | Operator reviews final record and history | Business owner signs off against acceptance statement. |

### Domain checks

- Teacher sees only assigned class.
- Missing practical mark blocks publish.
- Guardian cannot read another learner result.
- Superseded result remains auditable.

### Evidence

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. The portfolio audit covers documentation and the portfolio website. The matrix above is a plan for product acceptance.
