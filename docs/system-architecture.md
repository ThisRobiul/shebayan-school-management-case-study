# System Architecture · School & Institute Management System

## Component boundary


```mermaid
flowchart LR
    A["Academic workspace"] --> B["Result and grading service"]
    B --> C["Session and score store"]
    B --> D["Publication worker"]
```

| Component | Ownership |
| --- | --- |
| Academic workspace | Collects role-scoped inputs and presents the result. |
| Result and grading service | Authorizes the operation, validates state and coordinates the write. |
| Session and score store | Owns transactions and canonical records for this case study. |
| Publication worker | Receives scoped work or reads committed records, with independent retries when necessary. |

**Technology decision:** PostgreSQL, versioned grading rules and controlled result projections.

**Write path:** Bind marks, membership and grading rules to the same academic session. Prevent publication with missing required scores. Corrections create a reviewed replacement linked to the previous result and keep the original visible to authorized reviewers.

**Scale:** Keep the authoritative domain store in one transaction boundary. Optimize read-heavy reporting with a scoped projection and add background capacity for external work when measured load warrants it.
