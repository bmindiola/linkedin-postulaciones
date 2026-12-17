# Private workspace setup and CV intake

Use the recipient's own connected Google Drive and Sheets tools. Check capabilities and account first. If unavailable, explain the exact connection or access needed, continue independent installation checks and resume when access returns. Never create resources in someone else's shared folder. Never alter sharing, store credentials, or use a public link. Use only the CVs explicitly provided for intake or placed in the designated folder.

## Find or create once

1. Use a private local pointer at $CODEX_HOME/linkedin-postulaciones/workspace.json (default ~/.codex/linkedin-postulaciones/workspace.json), outside the skill. Save only account identifier, root ID, masters ID, applications ID and spreadsheet ID. Never include this file in the distribution. Verify IDs, ownership, access, parent and file types before reuse. If the account changes, stop and clarify before rebinding.
2. Without a valid pointer, search the current account's My Drive root for the exact folder “LinkedIn - Job Search”. Reuse only a verified private workspace belonging to this user. Resolve ambiguous matches, unrelated contents or shared access before writing. Create missing resources only during authorized setup or repair. Under that root create “01 - Master CVs” and “02 - Applications” and one native Google spreadsheet “Job Tracker”. Check exact names and parents before every creation and after any ambiguous result. Reuse partial setup. Never overwrite an existing file or reset rows. If a prior local perfil.md or historial.csv is offered, reconcile it with permission before any submissions.
3. Use available Sheets creation tools or create a workbook locally and import it as native Google Sheets. Verify the result is a native Sheet in the root. For new tabs use these exact row-one headers, one field per column, in order.

- Applications: Employer | Client | Role | Requisition ID | LinkedIn URL | Destination | Published | Date evidence | Timestamp | Channel | Status | CV link | Compensation supplied | Authorization scope | Receipt | Notes
- Profile: Field | Value | Source | Updated | Scope
- CVs: Drive ID | File | Link | Language | Specialty | Modified | Review

Seed missing Profile fields only. Use lookback_days = 14 and duplicate_policy = company as editable defaults. Leave unknowns blank. Include name, contact, location, timezone, work_rights, target_roles, languages, work_mode, contract_types, schedule, availability, required_filters, exclusions, minimum_pay, desired_pay, currency_period_basis, preferred_channels and sender. Keep additional verified answers as scoped rows. Preferences never authorize sending.

Freeze headers, apply readable widths, wrapping and filters. Use a Status dropdown for draft, pending, excluded, submitting, confirmed, uncertain and historical. Preserve existing formats and rules. Verify tab names, headers, defaults, folder parents and restricted access by readback. Save the pointer after verification. If local persistence fails, give the root link for recovery. Report incomplete steps accurately.

## Intake

If CVs were provided for setup, copy only those CVs into 01 - Master CVs without deleting originals. Avoid duplicates by Drive ID or verified identical content. Preserve distinct revisions. If empty, return the clickable upload folder and tracker links. Do not demand a CV to finish infrastructure setup. No background watcher is implied.

On intake or the next requested task, list that folder and compare IDs and modification times to CVs. Read new or changed CVs, index by ID, flag missing or unreadable files and preserve history. Extract only supported profile facts with file provenance. Keep conflicting values for review, never overwrite user-confirmed answers, and mark inferred job interests as suggestions. Never infer sensitive traits. Present a short summary and group only essential missing questions. Ask about previous applications before a first submission if history is unknown. During strictly read-only tasks perform comparisons in memory and defer writes. Return verified links to the master folder and spreadsheet, plus remaining actions.
