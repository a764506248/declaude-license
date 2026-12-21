# Adopting DPL 1.0

Use these forms only after confirming authority to license the specified release. Check dependencies, third-party notices, contributor permissions and prior grants. If you cannot verify ownership or support affirmative acceptance, pause adoption. Consult local counsel about enforceability, privacy, notice and mandatory law.

## 1. Release Schedule

Publish the completed schedule beside the [unchanged DPL 1.0 text](DPL-1.0.md). Replace each bracketed field. Identify a fixed artifact or source snapshot separately from the schedule to avoid a self-referential commit ID.

| Field | Complete before release |
| --- | --- |
| Licensor and copyright notice | [Rights holder, year and notice] |
| Project and release | [Name, version, fixed source revision or artifact digest] |
| Effective date | [Date and time in UTC] |
| Included materials | [Paths or versioned manifest] |
| Exclusions | [Dependencies, third-party files, user content and other exceptions] |
| Terms | [Permanent link to included DPL 1.0 and this schedule] |
| Acceptance process | [Working URL or documented signature process] |
| Private notices | [Monitored contact for incidents and requests] |

Describe any additional agreements separately. Preserve rights in excluded files. Give each distributed copy the full notices, terms, schedule, modification record and acceptance instructions. Link the documents in the hosted interface as well.

## 2. Acceptance example

Show the terms and schedule before an affirmative action. Make them downloadable. Do not preselect the checkbox. Offer an opportunity to request clarification and to decline. Record the accepted documents, version, identity, authority and timestamp privately, subject to applicable law. A public repository alone does not implement this process.

> I have read and accept DPL 1.0 and the attached Release Schedule for [project, release, revision] on behalf of [recipient]. I am authorized to accept. I understand the exclusion of Anthropic tools across this project, the release checks, 24-month record requirement, 24-hour incident deadline and potential loss of permission.
>
> [Authorized signature or authenticated confirmation] · [UTC date and time]

## 3. Release approval

Block publication or deployment until all applicable checks pass. Use an authenticated approval, including for a solo release. Keep the record private.

- [ ] Identify revision, schedule, acceptance record and review date.
- [ ] Verify contribution origins, contractor commitments and redistribution rights.
- [ ] Record allowed providers, clients and models, or explicitly record none.
- [ ] Verify indexing, subagents, automatic fallback, runtime and other routes. Disable unknown routes.
- [ ] Check crawler exclusions and access controls where applicable. Document platform limits.
- [ ] Isolate suspect work and resolve open incidents affecting this release.

> I reviewed [revision] against DPL 1.0. All applicable checks passed. The approved routes and reasons for any inapplicable checks are recorded in [private reference].
>
> [Reviewer role and signature] · [UTC date and time]

## 4. Incident report

Stop and isolate first. Use the private contact in the schedule within 24 hours of awareness. Do not post incident details in a public issue.

> Affected revision [identifier]. First known at [UTC]. Exposure window [range]. Provider and route [description]. Likely scope [categories]. Containment [actions]. Follow-up due [UTC, within seven calendar days of awareness].

Report deletion requests separately from verified deletions, unresolved copies, independent rebuilds and new checks. Keep secrets, customer data, raw prompts and source out of the report. Review §§7–8 before resuming any affected workflow.
