# Interview walkthrough

Open with the user handoff: teacher → exam office → approver. Explain the consequence of failure using this scenario: Publishing marks directly from draft data can expose unfinished results or overwrite prior sessions.

Describe how the service and datastore protect the primary write. Bind marks, membership and grading rules to the same academic session. Prevent publication with missing required scores. Corrections create a reviewed replacement linked to the previous result and keep the original visible to authorized reviewers.

Explain the trade-off. Snapshots preserve what guardians saw at release. Live pilot reporting can use a draft projection, while published transcripts refer to a version.

Close with the acceptance criteria and the evidence boundary. A guardian sees the approved result version after class, rules and release are checked. This is a design proposal. Screens and records are illustrative. Product integration, load and user acceptance tests are pending implementation.
