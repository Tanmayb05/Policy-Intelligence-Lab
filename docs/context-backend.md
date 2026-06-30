# Backend Engineering Context: PolicyPilot

## Project Overview

**PolicyPilot** solves a critical healthcare workflow problem: insurance payer policy documents for specialty drugs are fragmented, long PDFs scattered across vendor websites. Clinicians spend hours manually searching policies to answer eligibility questions, prior authorization (PA) criteria, and cross-payer comparisons. PolicyPilot unifies multi-payer policies into a queryable system, backed by AI-grounded evidence.

Built for Agents Assemble hackathon (May 2026), deployed on Railway with 17 MCP tools covering the full PA discovery workflow.

---

## Architecture

### Unified Server Design
Single Node.js + Express 5 process serving three distinct interfaces:
- **React SPA frontend** (static files from `/dist` in production)
- **REST API** (`/api/*`) for frontend data needs
- **MCP server** (`/mcp`) — stateless HTTP endpoint, new `McpServer` instance per request

Monorepo structure `/src`:
- `mcp/` — MCP server, 17 tool implementations
- `server/` — Express routes, Gemini client, chat engine, PDF ingestion
- `storage/` — File-based policy/patient/evaluation stores
- `extraction/` — PDF parsing pipeline
- `structuring/` — Zod schema validators
- `frontend/` — React app
- `types/` — TypeScript definitions

### MCP Server (17 Tools)
Built stateless HTTP MCP server on Express. Each request instantiates fresh `McpServer` with all 17 tools:

1. `get_drug_coverage` — Search drug coverage across payers
2. `get_prior_auth_criteria` — Extract PA requirements from policy
3. `check_patient_readiness` — Evaluate patient against PA criteria
4. `list_policies` — List available payer policies
5. `get_policy_summary` — Summarize specific policy
6. `compare_drug_across_payers` — Cross-payer drug comparison
7. `ask_policy_question` — Natural language Q&A grounded in source text
8. `upload_policy_document` — Ingest PDF policy
9. `parse_policy_document` — Parse and structure policy
10. `list_policy_versions` — Version history
11. `diff_policy_versions` — Diff between versions
12. `get_policy_evidence` — Retrieve source excerpts
13. `search_policy_rules` — Full-text search across rules
14. `extract_patient_facts` — Structured extraction from patient docs
15. `evaluate_patient_against_policy` — Checklist: met/missing/unknown criteria
16. `generate_next_steps` — Role-specific guidance (clinic, analyst, patient)
17. `get_case_summary` — Summarize patient case

---

## Data & Storage

### File-Based JSON Storage
Pragmatic choice for SMB clinic deployments — no external database dependency.

**Policy Store** (`/data/policies`):
```
- policy_id
- name, payer_id
- effective_date, version
- coverage_rules (drug + indication → tier, PA criteria, step therapy)
- criteria (age, lab values, prior treatments, etc.)
- evidence_text (raw policy text for grounding)
```

**Patient Store** (`/data/patients`):
```
- patient_id, demographics
- conditions, medications
- clinical_facts (extracted from EHR/documents)
- evaluations (policy_id → met/missing/unknown for each criterion)
```

**Policy Versions**:
- Track policy_id + version_number
- `diff_policy_versions` computes structural diff (added/removed/modified rules)

### PDF Ingestion Pipeline
`src/extraction/`:
1. **PDF parsing** — `pdf-parse` extracts raw text + metadata
2. **Text cleaning** — Remove boilerplate, normalize whitespace
3. **Chunking** — Split into semantic sections (Coverage, Step Therapy, PA Criteria)
4. **Structuring** — Map text to schema (Zod validation)
5. **Storage** — JSON + evidence_text for grounding

---

## Key Technical Decisions

### Stateless HTTP MCP
- Fresh `McpServer` per request = no session state, scales horizontally
- Trade-off: Slight latency per request vs simplicity & Railway compatibility
- Each tool loads needed data from file store on demand

### TypeScript + Node.js
- Full type safety across MCP tools, REST API, storage layer
- `tsx` runtime for TypeScript execution without build step (dev convenience)
- Zod for schema validation at all data boundaries

### Evidence-Grounded AI
- All Gemini responses must cite source policy text excerpts
- `get_policy_evidence` tool retrieves exact sections backing AI answers
- Prevents hallucination in high-stakes healthcare context

### FHIR Integration
- `fhir-kit-client` for patient data import from EHR systems
- Extracted clinical facts (medications, labs, conditions) mapped to policy criteria
- Bidirectional: export patient readiness assessment back to EHR

### Storage Trade-offs
- ✅ Zero external dependency, easy to bootstrap demo data
- ✅ JSON + git-friendly (versioning via git history)
- ✅ Suitable for SMB clinics (50-500 patients, <100 policies)
- ❌ Not suitable for >10K patients (use Postgres for scale)

---

## Interview Talking Points

**Q: How would you handle policy ingestion at scale?**
A: Current PDF pipeline uses `pdf-parse` for extraction + text cleaning. At scale (1K+ policies/month), this needs:
- Async queue (Bull/RabbitMQ) to decouple ingestion from API requests
- OCR integration (Textract/Paddle) for scanned PDFs
- Incremental updates: hash policy_id + effective_date to detect duplicates
- Batch processing: nightly cron job to parse, validate, diff against prior versions

**Q: How do you ensure AI answers are grounded?**
A: Three-part design:
1. **Tool constraint** — `ask_policy_question` tool includes full policy text in context window
2. **Prompt engineering** — Gemini instructed to cite source text excerpts and return confidence
3. **Verification** — `get_policy_evidence` retrieves exact policy sections; frontend displays side-by-side with AI answer
4. **Human review** — Clinic staff can flag AI answers as incorrect; feeds into fine-tuning

**Q: How do you handle policy version diffing?**
A: Implemented custom diff logic in `/storage/policy-store.ts`:
- Parse both versions into structured schema
- Structural comparison: added rules, removed rules, modified criteria
- Text-level diff for modified fields (using `diff-match-patch` for readability)
- Store as `{ type: 'add'|'remove'|'modify', field, old_value, new_value }`
- API returns annotated policy with changes highlighted

**Q: REST API vs MCP — why both?**
A: Frontend uses REST for CRUD (list policies, upload, manage patients). MCP tools for complex workflows (ask_policy_question, evaluate_patient_against_policy). MCP tools are:
- Stateful (they call Gemini, which maintains context)
- Composable (judges/integrators chain tools together)
- Decoupled from frontend (work on Vercel or Railway independently)

**Q: What happens if a patient's clinical facts don't match any policy?**
A: `evaluate_patient_against_policy` returns three-state checklist:
- ✅ Criterion met (patient lab value in range, age ≥18, etc.)
- ❌ Criterion not met (disqualifies patient from coverage)
- ❓ Criterion unknown (missing lab value, unclear from documentation)

`generate_next_steps` then suggests:
- Clinic: "Order missing lab test X; then resubmit PA"
- Patient: "You may not qualify due to Y; talk to your doctor"
- Analyst: "Flag for manual review due to missing Z"

---

## Deployment Context

- **Primary**: Railway + Dockerfile (multi-stage: build frontend, copy dist, node runtime)
- **Port**: 3000 (configurable `PORT` env var)
- **Health checks**: `/api/health` + `/health` (MCP endpoint)
- **AWS S3**: Document/asset storage (policy PDFs, patient records backup)
- **Environment**: `GEMINI_KEY_API`, `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `DATABASE_URL` (if scaling to Postgres)

Frontend alternative: Vercel (same API contract, just hosted separately).

---

## Testing

- **Unit**: Vitest for storage, extraction, structuring modules
- **Integration**: Test PDF ingestion end-to-end (parse → structure → validate)
- **E2E**: Test MCP tools via health endpoint + sample API calls
- **Accessibility**: axe-core + jest-axe (WCAG AA compliance)

Key edge cases:
- Policy PDF missing required sections (graceful error)
- Patient data with conflicting facts (flag for manual review)
- Cross-payer comparison with different schema versions (normalize first)
