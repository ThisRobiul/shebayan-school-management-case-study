# Architecture presentation

1. Introduce schools, madrasahs and institute administrators and the workflow issue. Publishing marks directly from draft data can expose unfinished results or overwrite prior sessions.
2. Show the workflow: Create a grading batch → Enter and validate scores → Review exceptions and approve → Publish a versioned snapshot.
3. Walk through [the component boundary](../docs/system-architecture.md) and [the data model](../docs/database-design.md).
4. Discuss the main trade-off. Snapshots preserve what guardians saw at release. Live pilot reporting can use a draft projection, while published transcripts refer to a version.
5. Demonstrate a failure scenario: Exam officer publishes with a missing score.
6. Close with the current status and [roadmap](../docs/roadmap.md).
