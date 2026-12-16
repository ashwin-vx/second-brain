---
status: active
area: CulturalPulse
---
# ISO 27001 / 42001 Compliance

Project home: ~/CulturalPulse/iso/ (evidence in ~/CulturalPulse/iso/evidence/)
Audit reference: IA-2026-002 — Minor NCs #1-#77, all accounted for across 3 CSVs (Clauses 4-10, ISO 27001 Annex A, ISO 42001 Annex A). Source: ~/Downloads/jira-import-nonconformities-*.csv.
Jira: culturalpulse-team.atlassian.net, project ISMS, board /jira/software/c/projects/ISMS/boards/203.

Strategy discussions happen via Claude web; Friday runs commands/collects evidence on request.

## Open items
1. **NC field-layout fix — re-verify.** Fixed by creating "ISMS:Incident Screen" (NC fields removed) + new screen scheme, set as default on the Kanban Issue Type Screen Scheme, with an explicit Non-Conformity override back to the original scheme. User reported NC fields still missing from an actual NC issue after the change — may have been stale cache, unconfirmed. **Re-check a fresh/hard-refreshed NC issue.**
2. **Data classification gap (not yet logged).** No DataClassification/Confidentiality/Sensitivity tag scheme found anywhere in prod account 236580259202 (checked all 188 tagged resources). Relevant to A.5.12. Open decision: log as risk-register entry or as an NC.
3. **CHG ticket drafted, not yet created in Jira.** Mitigate IAM user AshwinS having full AdministratorAccess without MFA in the management account (932647055025) — duplicates the SSO admin path. Verified: member of Administrators + Engineers groups, inline OpenSearchEmbeddings policy, managed RedshiftDataAPIAccess policy, zero MFA devices, no console login profile, 2 active access keys (2024-07-29, 2026-01-20). 5-step mitigation plan: (1) check CloudTrail/Access Advisor usage on both keys, (2) remove from Administrators group, (3) scope to least privilege, (4) rotate/deactivate older key then the second, (5) confirm no new console login profile without MFA.
4. Evidence saved: `~/CulturalPulse/iso/evidence/artifact-org-env-separation-prod-dev2-01.txt` — proves Prod (236580259202) and Development2 (654047456956) are genuinely separate AWS accounts. Maps to A.8.31.

## Related sub-task: ISMS Jira NC-field bug (original ticket)
ISMS-271 "Incident Walkthrough Test" (Type=Incident) was showing NC-only fields (Root cause, Immediate correction, Corrective action, Closure evidence, NC Class, NC Source, Root cause category, Control Affected, Correction date, Closure confirmed by). Fix approach: screen/field config only, no data cleanup, driven via computer_use against the user's logged-in desktop browser (field config lives under Space settings, not standard Jira project settings). This is item 1 above — same issue.

## To resume
1. Re-check NC field layout (item 1).
2. Decide risk-register vs NC for the data-classification gap, then draft in the same CSV/Jira format as the other 77 NCs if going the NC route.
3. Paste/create the AshwinS admin-access CHG ticket in Jira if not already done.
4. Continue any remaining IA-2026-002 import/reconciliation work if the 3 CSVs aren't fully imported.

---
Migrated from ~/.hermes/notes/iso_compliance_session_state.md and jira_isms_nc_fields_task.md. See [[Home]].
