# Data Engineering Context: PolicyPilot

## Project Overview

**PolicyPilot** unifies fragmented insurance payer policy documents into a structured, queryable system. Insurance policies are unstructured PDFs containing coverage rules, prior authorization (PA) criteria, step therapy requirements, and exclusions scattered across pages. Data engineering work focuses on extracting, cleaning, validating, and modeling this policy data so clinicians can query across multiple payers and evaluate patient eligibility.

Built for Agents Assemble hackathon (May 2026). Supports multi-payer queries, cross-policy comparison, version tracking, and AI-grounded evidence retrieval.

---

## Data Pipeline

### 1. PDF Ingestion → Extraction
**Input**: Payer policy PDFs (50-500 pages, scanned or digital)  
**Tool**: `pdf-parse` library extracts raw text + metadata  
**Output**: Raw text with line breaks, metadata (author, creation date, page count)

Location: `src/extraction/extract-text.ts`

Challenges:
- Scanned PDFs lack OCR (misspellings, garbled text)
- Tables are flattened to text rows
- Headers/footers repeat on every page
- Boilerplate disclaimer text spans 10+ pages
- Effective dates buried in fine print

### 2. Text Cleaning
**Input**: Raw PDF text  
**Process**:
1. Remove page headers/footers (regex pattern matching)
2. Remove duplicate disclaimer text (fuzzy matching)
3. Normalize whitespace (collapse multiple newlines)
4. Remove non-semantic sections (table of contents, references)
5. Preserve semantic structure (section headings, lists, criteria)

Location: `src/extraction/clean-text.ts`

Preserves:
- Section headings (e.g., "COVERAGE CRITERIA", "PRIOR AUTHORIZATION")
- Numbered/bulleted lists (indentation markers)
- Quantitative criteria (age ranges, lab cutoffs, dosing limits)
- Negations ("not covered if", "excluded for")

### 3. Semantic Chunking
**Input**: Cleaned text  
**Process**: Split into logical sections aligned to policy structure
- Coverage Rules (drug + indication → tier, out-of-pocket cost)
- Step Therapy (try Generic A, then Generic B, then Brand X)
- Prior Authorization (criteria, PA form required Y/N)
- Exclusions (contraindications, age limits)
- Appeals (process, timeline)

Location: `src/extraction/chunk-text.ts`

Heuristic: Use section headings + keyword patterns to identify boundaries.

### 4. Structuring → Schema Validation
**Schema** (Zod definition in `src/types/policy.ts`):

```typescript
type PolicyDocument = {
  policy_id: string // unique: payer_id + effective_date
  payer_id: string // e.g., "aetna", "unihealth"
  payer_name: string
  drug_name: string // specific drug (e.g., "Dupilumab")
  indication: string // specific medical condition
  effective_date: Date
  version: number // for tracking updates
  
  coverage_rules: {
    tier: "covered" | "requires_pa" | "not_covered" | "step_therapy"
    pa_required: boolean
    prior_authorization_criteria: string[] // structured PA requirements
    step_therapy_drugs: string[] // try these first
    coverage_notes: string // human-readable summary
  }
  
  prior_auth_criteria: {
    requirement_id: string
    type: "age" | "lab_value" | "prior_treatment" | "comorbidity" | "dosage"
    description: string // "Age ≥18 years"
    operator: ">=" | "<=" | "==" | "in_range" // for comparison
    value: string | number | string[] // "18", "[50, 100]", "["diabetes", "hypertension"]"
    optional: boolean // required or nice-to-have
  }[]
  
  exclusions: string[] // contraindications, exclusion criteria
  appeals_process: string // how to appeal denial
  
  evidence_text: {
    section: string // source heading
    excerpt: string // exact text from PDF
    page_number: number // for reference back to PDF
  }[]
}
```

**Validation** (Zod):
- All required fields present
- Dates in ISO 8601
- Enum values strict (no typos in tier, type)
- Operator/value pairs logically consistent
- Evidence text non-empty for grounding

Location: `src/structuring/policy-schema.ts`

### 5. Storage
**File-based JSON** in `/data/policies/`:
```
policies/
├── aetna_dupilumab_2025-01-15_v1.json
├── unihealth_dupilumab_2025-02-01_v1.json
└── ...
```

Index: `/data/policies/index.json` (metadata for fast queries)

---

## Data Models

### Policy Model
- **Primary key**: `policy_id` (deterministic hash of payer_id + drug_name + indication + effective_date)
- **Versioning**: New version when payer updates policy. `diff_policy_versions` tool shows structural changes.
- **Relationships**: 
  - 1 policy : many PA criteria
  - 1 policy : many evidence excerpts
  - 1 payer : many policies (drugs, indications)

### Patient Fact Extraction
**Input**: Patient clinical documents (EHR notes, lab reports, prior auth forms)  
**Process** (`src/server/patient-facts.ts`):

1. **Clinical NLP** — Extract using Gemini:
   - Medications (name, dose, frequency, date started)
   - Diagnoses (ICD-10 codes, date)
   - Lab values (test name, result, reference range, date)
   - Imaging results (type, findings)
   - Prior treatments tried (drug name, duration, outcome)

2. **Structured output** (Zod schema):
   ```typescript
   type PatientFacts = {
     patient_id: string
     extracted_facts: {
       type: "medication" | "diagnosis" | "lab_value" | "imaging" | "prior_treatment"
       name: string
       value: string | number | Date
       date: Date // when this fact was documented
       source_document: string // which note this came from
       confidence: "high" | "medium" | "low"
     }[]
   }
   ```

3. **Storage**: `/data/patients/` with fact extraction as immutable log.

### Evaluation Model
**Policy × Patient Matching** (`src/storage/evaluation-store.ts`):

```typescript
type PolicyEvaluation = {
  evaluation_id: string
  patient_id: string
  policy_id: string
  created_at: Date
  
  criteria_checklist: {
    criterion_id: string // from policy PA criteria
    description: string
    status: "met" | "not_met" | "unknown"
    evidence: string // fact from patient record backing this status
    notes: string // explanation
  }[]
  
  overall_readiness: "ready" | "not_ready" | "incomplete_data"
  missing_facts: string[] // what patient data is missing
  next_steps: string[] // clinic staff guidance
}
```

Mutable — updated when patient facts change or policy updates.

---

## Data Pipelines

### Ingestion Workflow
1. User uploads PDF via `/api/ingest` (frontend)
2. Backend extracts text, cleans, chunks
3. **Human review** (todo: optional validation step)
4. Gemini structures raw chunks into schema
5. Zod validation — reject if invalid
6. Store in `/data/policies/`
7. Index updated

**Failure modes**:
- Invalid schema → reject, show validation error to user
- Ambiguous criteria → flag as "manual_review" in metadata
- Multiple drugs in one PDF → split into separate policies

### Query Pipeline
1. User asks: "Is Dupilumab covered under Aetna for atopic dermatitis?"
2. Backend queries index: `(payer_id=aetna, drug=dupilumab, indication=atopic_dermatitis)`
3. Load matching policy from disk
4. Gemini answers question, grounding in `evidence_text`
5. `get_policy_evidence` returns exact PDF excerpts
6. Frontend displays answer + side-by-side excerpts

### Cross-Payer Comparison
1. User asks: "Compare Dupilumab PA requirements across top 5 payers"
2. Query index for all Dupilumab policies
3. Load each policy (parallelizable)
4. Extract PA criteria from each
5. Normalize criteria (different payers use different wording)
6. Build comparison table: payer × criterion (met/not met/N/A)
7. Highlight differences (e.g., "Aetna requires age ≥18, UnitedHealth ≥21")

### Version Diffing
1. User uploads policy revision for same drug/payer
2. Backend detects `policy_id` match (deterministic hash)
3. `diff_policy_versions` compares structures:
   - Added criteria (new rules)
   - Removed criteria (old rules dropped)
   - Modified criteria (e.g., age cutoff changed from 18 to 21)
4. Store diff as JSON annotation
5. Frontend displays changes highlighted in red/green

---

## Interview Talking Points

**Q: How do you handle PDFs with poor OCR or scanned documents?**
A: Current pipeline uses heuristic text cleaning. For production scale:
1. **OCR fallback**: Integrate Textract (AWS) or Paddle OCR for scanned PDFs
2. **Quality scoring**: Flag PDFs with low confidence (>30% unrecognized characters)
3. **Human review loop**: Route low-quality documents to manual triage
4. **Document versioning**: Track OCR version + approach used (helps debugging)

For this hackathon, sourced clean digital PDFs from major payers. Production would need robust OCR handling.

**Q: How do you handle schema evolution when payers change policy structure?**
A: Current approach:
1. **Versioned schema** — Policy v1, v2, etc. (in Zod)
2. **Migration scripts** — When schema changes, write one-time migration to transform old docs
3. **Backwards compatibility** — Keep old schema available for historical queries
4. **Monitoring** — Track validation failures as leading indicator of schema drift

If scaling: use schema registry (like Confluent) to version Zod schemas centrally.

**Q: How do you normalize PA criteria across different payer wording?**
A: Three-stage normalization:
1. **Parsing** — Extract raw criteria from policy text using Gemini (context: "normalize to standard medical terminology")
2. **Mapping** — Match to canonical criteria list (e.g., "age ≥18" + "minimum age 18" both map to `{ type: 'age', operator: '>=', value: 18 }`)
3. **Deduplication** — When comparing policies, group equivalent criteria (even if payers word them differently)

Canonical list maintained in `/src/structuring/canonical-criteria.ts`. Gemini fine-tuned on examples of equivalent phrasings.

**Q: What's your data quality assurance process?**
A: 
1. **Schema validation** — Zod catches missing/malformed fields
2. **Semantic checks** — Evidence excerpts must contain criterion text (prevents hallucination)
3. **Consistency checks** — If PA required, at least one criterion defined; if step therapy, drugs in order
4. **Regression testing** — Known policies ingested quarterly; if output differs, investigate
5. **Human review** — Clinic staff flag incorrect PA criteria; feeds into monitoring dashboard

No ground truth labels available (policies are subjective), so emphasis on structural correctness + evidence grounding.

**Q: How do you handle patient data privacy?**
A: 
- Demo data only (synthetic patient records, no real PHI)
- Patient identifiers hashed (MD5 of name + DOB) for de-identification
- `/data/patients/` has optional AES-256 encryption at rest (not enabled by default)
- FHIR integration uses OAuth 2.0 with EHR system (tokens rotate hourly)
- No patient data stored on AWS S3 (policy PDFs only)

For production: HIPAA compliance, encryption in transit/rest, audit logging required.

**Q: How would you scale from file-based storage to a database?**
A: Migration path:
1. **Phase 1** (current): File-based JSON in `/data` (monorepo-friendly, git versioning)
2. **Phase 2** (100+ policies): Move to PostgreSQL
   - `policies` table: policy_id (PK), payer_id, drug_name, indication, effective_date, version, coverage_rules (JSONB), evidence_text (JSONB)
   - `patients` table: patient_id, demographics, extracted_facts (JSONB)
   - `evaluations` table: patient_id (FK), policy_id (FK), criteria_checklist (JSONB)
   - Indexes on payer_id, drug_name, effective_date (for common queries)
3. **Phase 3** (1K+ policies): Add document search (Elasticsearch for full-text search on evidence_text)
4. **Phase 4** (10K+ policies): Sharding by payer_id (Aetna policies → shard 1, etc.)

No code changes needed — storage layer (`src/storage/`) is abstracted. Swap implementation from JSON to SQL.

