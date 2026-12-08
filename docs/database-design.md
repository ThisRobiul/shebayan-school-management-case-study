# Database Design · School & Institute Management System

## Reference relational model


```mermaid
erDiagram
    RESULT_BATCH ||--o{ SCORE_ENTRY : relates_to
    RESULT_BATCH ||--o{ GRADE_RULE_VERSION : relates_to
    RESULT_BATCH ||--o{ PUBLISHED_RESULT : relates_to
    RESULT_BATCH {
        uuid id PK
        string institute_id
        string session_id
        string class_id
        string status
    }
    SCORE_ENTRY {
        uuid id PK
        string result_batch_id
        string enrollment_id
        string subject_id
        int score
    }
    GRADE_RULE_VERSION {
        uuid id PK
        string result_batch_id
        int rule_version
        string scale_json
        string effective_at
    }
    PUBLISHED_RESULT {
        uuid id PK
        string result_batch_id
        string enrollment_id
        int release_version
        string grade
    }
```

| Table | Primary key | Domain fields |
| --- | --- | --- |
| `result_batch` | `id` | institute_id, session_id, class_id, status |
| `score_entry` | `id` | result_batch_id, enrollment_id, subject_id, score |
| `grade_rule_version` | `id` | result_batch_id, rule_version, scale_json, effective_at |
| `published_result` | `id` | result_batch_id, enrollment_id, release_version, grade |

**Constraints and indexes:** unique score per batch/enrollment/subject; validate score scale; unique release per learner and version. Composite scope checks tie score, grade rule and enrollment to one session. Publishing freezes a result version and all required subjects. After correction, issue a superseding version only with authorized review.

Use a stable primary key for each row and foreign keys for the modeled parent relationships. Materialize foreign key columns from the child reference fields where the business association is direct. Canonical rule, period, device and deployment metadata may be independently owned in a full model. Prevent cross-tenant foreign references with scope-aware keys or equivalent constraints. Use staged additive migrations, backfill fixtures, validate constraints and deploy readers before removing any legacy fields.
