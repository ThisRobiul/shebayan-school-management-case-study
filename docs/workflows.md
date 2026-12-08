# Workflows · School & Institute Management System

## Primary flow

1. Create a grading batch.
2. Enter and validate scores.
3. Review exceptions and approve.
4. Publish a versioned snapshot.

### Business process

```mermaid
flowchart TD
    S0["Create a grading batch"] --> S1
    S1["Enter and validate scores"] --> S2
    S2["Review exceptions and approve"] --> S3
    S3["Publish a versioned snapshot"]
```

### Request and retry

```mermaid
sequenceDiagram
    actor U as Exam Officer
    participant A as Result and grading service
    participant S as Session and score store
    U->>A: POST /v1/result-batches
    A->>S: Check scope, key and current state
    alt First valid write
        S-->>A: Commit and return REVIEW
    else Same key and payload
        S-->>A: Return recorded result
    else Version or payload conflict
        S-->>A: Reject update
    end
    A-->>U: Record, replay or conflict
```

### Domain lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted
    Submitted --> Reviewed
    Reviewed --> Published
    Submitted --> ReturnedForCorrection
    Published --> Superseded
```

Published grades are derived from a frozen enrollment and grading policy version, and changes use a reviewed superseding release.
