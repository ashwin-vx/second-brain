---
status: active
area: CulturalPulse
---
# AskGenie2

CulturalPulse name/culture matching SaaS, being redesigned for AWS Marketplace customer-deployed distribution (per-customer VPC, keyed hashing for name matching, de-identified storage).

Full design discussion/decisions live in `~/CulturalPulse/askgenie2-marketplace-design.md`.

**Note:** IngestionGenie (`~/CulturalPulse/IngestionGenie`, migrated from CPA-DevOps/AskGenieBrain) is a SEPARATE, unrelated project despite the similar original name — do not conflate the two.

## Sub-projects

### 1. Marketplace design (architecture/strategy only, no code)
- Doc: `~/CulturalPulse/askgenie2-marketplace-design.md`
- Problems 1 and 2 resolved (per-customer key; hashing alone doesn't stop a determined local attacker since names are low-entropy).
- Problem 3 OPEN: closing the brute-force/IP-exposure gap. Matching confirmed EXACT not fuzzy, so Labeled PSI stays viable as a real v2 fix. Open question: do PSI now, or ship v1 with slow-hash + legal protection (Argon2 + Marketplace EULA) and revisit PSI later.
- AWS infra stacks already exist for prod: `~/CulturalPulse/aws-shared-infrastructure/stacks/askgenie2/` (network-tiers, db-migration, appweb, app-config-access, alb — CloudFormation).

### 2. Local DuckDB + census parquet data
- DuckDB CLI v2.0.0 "Cyanoptera" (prebuilt binary, no wrapper/alias — run `duckdb <file>.duckdb` directly).
- Working DB: `~/CulturalPulse/askgenie2.duckdb` — placeholder/sandbox only, nothing loaded yet.
- Parquet census data: `~/CulturalPulse/askgenie2/census-pq/` (2,454 files, ~13MB) via `~/CulturalPulse/askgenie2/download_tbnsw_run29_ancp.sh` (`aws s3 sync` from `s3://tbnsw-runs-654047456956/cells/run_id=29/pass=ancp/`, profile cptech-dev2-admin — safe to re-run).
- Query pattern: `SELECT * FROM read_parquet('/home/msi-omarchy/CulturalPulse/askgenie2/census-pq/*.parquet')` — schema/row-count not checked yet.
- Separate dataset exists in AWS: bucket `askgenie-census` under `cptech-mgmt-admin` profile (NOT dev2/prod) — 3,398 objects, ~7GB, mostly CSVs (2016 Census ancestry etc. by electorate). Distinct from the tbnsw-runs parquet cells — don't conflate when asked about "the census data."

## To resume
1. Check what's in the parquet files (schema, row counts) — nothing explored beyond confirming the download landed.
2. If resuming the Marketplace design discussion: re-read Problem 3 in the design doc, that's the open thread.

---
Migrated from ~/.hermes/notes/askgenie2_session_state.md. See [[Home]].
