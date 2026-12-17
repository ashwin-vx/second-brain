---
status: active
area: CulturalPulse
---
# Procure AI

Working title. CulturalPulse team project, being built with a team, but this note tracks only Ashwin's personal slice of tasks/context, not the full team spec.

## What it is
Ingests previous procurement documents, procurement outcomes, and vendor details, then lets you query that corpus to:
- Draft a new RFP (LLM-assisted, grounded in past procurement docs)
- Assess vendors against a rubric
- Semantic search and Q&A over an organisation's own procurement history (gen AI, plain-language questions, grounded in past tenders/quotes/contracts)
- (likely more uses to surface as this develops: ask questions of historical procurement data generally)

## Status
VEYRA Pilot Partnership Brief: done, finalised 2026-12-17.
- File: `~/CulturalPulse/procure-ai/VEYRA-Pilot-Partnership-Brief.docx`
- Build spec (JSON, used to regenerate the docx): `~/CulturalPulse/procure-ai/veyra_brief_spec_v3.json`
- Covers: title page, Overview, Data Requirements, How We'll Use the Data (incl. gen-AI semantic search/Q&A, vendor-match recommendations with full audit trail + human-in-the-loop approval), Customer Benefits, Data Security (incl. embedded AWS reference architecture diagram), Pilot Participation, Next Steps.
- VEYRA-only branding throughout, no CulturalPulse mentions. CP Tech Group named as the ISO 27001/42001-certified build partner (in Overview and Data Security).
- Security diagram: `~/CulturalPulse/procure-ai/diagrams/veyra_security_diagram.html` (source) / `.png` (embedded in docx) — AWS ap-southeast-2 reference architecture, per-partner isolated storage, KMS, IAM/RBAC, audit logging. Explicitly captioned as indicative/reference only (real stack may include vector DBs etc., loosely follows this pattern).
- Pilot Participation deliberately does NOT mention that terms are still undecided (Ashwin's call) — see open question below, kept out of partner-facing doc on purpose.
- Prose passed a "make it sound less AI-generated" editing pass: varied sentence length, cut repetitive "X, not Y" contrastive pattern, more direct/conversational phrasing.

## My tasks
- [ ] Send the parked open question (below) to the team via email
- [ ] Once resolved, decide if/how pilot terms get added back into the brief or handled separately
- [ ] Identify which organisations to send the brief to

## Open questions / unknowns
- Foundation partner terms are undecided: free pilot access vs. a discounted rate at launch, and whether there's a commitment expected in return (named point of contact, data-delivery timeframe, etc.). Parked as of 2026-12-16/17. Do not put speculative numbers in any partner-facing document until resolved. Drafted as an email question for the team, ready to send, not yet confirmed sent.

## To resume
Check the open question above before drafting anything that mentions pilot pricing or terms. Otherwise, next step is identifying target organisations and sending the brief.

---
See [[Home]].
