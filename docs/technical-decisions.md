# Technical Decisions · School & Institute Management System

## Decision record

**Workflow:** Publish an approved result snapshot.

Bind marks, membership and grading rules to the same academic session. Prevent publication with missing required scores. Corrections create a reviewed replacement linked to the previous result and keep the original visible to authorized reviewers.

**Trade-off:** Snapshots preserve what guardians saw at release. Live pilot reporting can use a draft projection, while published transcripts refer to a version.

**Technology:** PostgreSQL, versioned grading rules and controlled result projections.

**Revisit trigger:** Reconsider the design when acceptance shows that it cannot released grades are reproducible from the rule snapshot, or when measured throughput or regulatory requirements justify a different model.
