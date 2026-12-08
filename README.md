# School & Institute Management System

**Concept / Architecture Study** · Shebayan technology

Publishing marks directly from draft data can expose unfinished results or overwrite prior sessions. **Publish an approved result snapshot.**

[Portfolio hub](https://github.com/ThisRobiul/shebayantechnology-software-portfolio)

![School & Institute Management System cover showing results review and publication batch.](assets/cover.png)

## Product and scope

For schools, madrasahs and institute administrators. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.

নম্বর জমা থেকে ফলাফল অনুমোদন ও প্রকাশ পর্যন্ত একাডেমিক সেশনভিত্তিক নকশা।



## Engineering decisions

- **Architecture:** Academic workspace → Result and grading service → Session and score store. PostgreSQL, versioned grading rules and controlled result projections.
- **Consistency:** Composite scope checks tie score, grade rule and enrollment to one session. Publishing freezes a result version and all required subjects. After correction, issue a superseding version only with authorized review.
- **Trade-off:** Snapshots preserve what guardians saw at release. Live pilot reporting can use a draft projection, while published transcripts refer to a version.

![Reference architecture for School & Institute Management System](assets/diagrams/architecture.png)

## Follow the workflow

1. Create a grading batch.
2. Enter and validate scores.
3. Review exceptions and approve.
4. Publish a versioned snapshot.

Intended outcome: A guardian sees the approved result version after class, rules and release are checked.

## Features and operating roles

- Admission and enrollment
- Attendance
- Timetable
- Exams and grading
- Fees and guardian portal
- Promotion

Teacher edits assigned scores. Exam office reviews a batch. Institute approver publishes. Guardian sees only linked student results.

## Data, API and security

The core model covers `result_batch` and related records. The reference write route is `POST /v1/result-batches` with a scoped exam officer. Bind marks, membership and grading rules to the same academic session. Prevent publication with missing required scores. Corrections create a reviewed replacement linked to the previous result and keep the original visible to authorized reviewers.

## UI, test strategy and deployment

[Workflow preview](docs/ui-ux-design.md) · [Proposed acceptance matrix](docs/testing.md) · [Deployment boundary](docs/deployment.md)

## Roadmap and limitations

This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation. Review prerequisites and next scope in the [roadmap](docs/roadmap.md).

## Technical documentation

[Overview](docs/overview.md) · [Problem Statement](docs/problem-statement.md) · [Requirements](docs/requirements.md) · [System Architecture](docs/system-architecture.md) · [Database Design](docs/database-design.md) · [Api Design](docs/api-design.md) · [Ui Ux Design](docs/ui-ux-design.md) · [User Roles](docs/user-roles.md) · [Workflows](docs/workflows.md) · [Security](docs/security.md) · [Testing](docs/testing.md) · [Deployment](docs/deployment.md) · [Technical Decisions](docs/technical-decisions.md) · [Roadmap](docs/roadmap.md) · [Limitations](docs/limitations.md)

## Portfolio and examples

[Examples](examples/sample-workflow.md) · [Reference OpenAPI](examples/openapi.json) · [Interview walkthrough](portfolio/interview-explanation.md) · [Architecture presentation](portfolio/project-presentation.md) · [LinkedIn post](portfolio/linkedin-post.md)

[Shebayan technology](https://shebayantechnology.com/) · [Robiul Islam](https://github.com/ThisRobiul)
