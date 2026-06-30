# AI Engineering Context: PolicyPilot

## Project Overview

**PolicyPilot** uses AI to solve insurance policy complexity at scale. Given fragmented payer policies (50-500 page PDFs), clinicians need to instantly answer eligibility questions, extract PA criteria, and evaluate patient readiness. AI backbone: **Google Gemini (gemini-2.5-flash)** integrated via **MCP (Model Context Protocol)** with 17 specialized tools.

Key innovation: **Evidence-grounded AI** — all Gemini responses cite source policy text, preventing hallucination in high-stakes healthcare.

Built for Agents Assemble hackathon (May 2026).

---

## AI Architecture

### Gemini Integration
**Provider**: Google (migrated from Ollama mid-project for capability + speed)  
**Model**: `gemini-2.5-flash` (default; `gemini-pro` for complex reasoning)  
**API**: `google-generativeai` SDK

**Client wrapper** (`src/server/gemini-client.ts`):
```typescript
const client = new GoogleGenerativeAI(process.env.GEMINI_KEY_API);

async function queryPolicy(question: string, policyText: string): Promise<string> {
  const model = client.getGenerativeModel({ model: 'gemini-2.5-flash' });
  
  const prompt = `
You are a healthcare policy analyst. Answer the following question based ONLY on the policy text below.
If the answer is not in the text, say "Not found in policy."
Always cite exact sections from the policy.

Question: ${question}

Policy Text:
${policyText}

Answer:`;

  const result = await model.generateContent(prompt);
  return result.response.text();
}
```

**Constraints**:
- **Context window**: 1M tokens (supports full 500-page policy + history)
- **Rate limit**: 15 requests/minute (free tier), 1.5K/min (paid)
- **Latency**: ~2-5 seconds per request (acceptable for healthcare UX)
- **Cost**: ~$0.075 per 1M tokens (input), ~$0.30 per 1M tokens (output). ~100K queries/day @ 2K tokens avg = ~$150/day.

### MCP (Model Context Protocol)
**Purpose**: Expose 17 AI tools that external Claude instances (or other AI agents) can invoke. Each tool is a specialized policy query.

**Tools registered** (`src/mcp/index.ts`):

#### Core Query Tools
1. **`get_drug_coverage`** — Search drug coverage across payers
   - Input: drug name, indication, payer (optional)
   - Gemini query: "Is [drug] covered for [indication] under [payer] policy?"
   - Output: coverage tier + explanation

2. **`get_prior_auth_criteria`** — Extract PA requirements
   - Input: drug name, indication, payer
   - Gemini: Parse policy for PA criteria section
   - Output: structured list of PA requirements (age, labs, prior treatments)

3. **`check_patient_readiness`** — Evaluate patient against PA criteria
   - Input: patient_id, policy_id
   - Process:
     1. Load patient facts (extracted from clinical docs)
     2. Load policy PA criteria
     3. Gemini compares: "Does patient meet criterion X? (given patient fact Y)"
     4. For each criterion: ✅ met / ❌ not met / ❓ unknown
   - Output: checklist + overall readiness

4. **`ask_policy_question`** — Natural language Q&A grounded in source
   - Input: question, policy_id
   - Gemini: Answer question with citations
   - Output: answer + list of evidence excerpts

#### Data Retrieval
5. **`list_policies`** — List available policies
6. **`get_policy_summary`** — Summarize policy in plain English
7. **`list_policy_versions`** — Version history
8. **`get_policy_evidence`** — Retrieve source excerpts backing AI answer
9. **`search_policy_rules`** — Full-text keyword search

#### Cross-Payer Analysis
10. **`compare_drug_across_payers`** — Compare drug coverage/PA across 3+ payers
    - Input: drug name, indication
    - Gemini: Fetch all policies matching drug/indication
    - Output: comparison table (payer × coverage tier × PA required × key criteria)

11. **`diff_policy_versions`** — Show what changed between policy versions
    - Input: policy_id, version1, version2
    - Process:
      1. Load both policy versions
      2. Gemini: Structural diff (added/removed/modified criteria)
      3. Output: annotated list of changes + impact summary

#### Patient-Centric Tools
12. **`extract_patient_facts`** — Structured fact extraction from clinical docs
    - Input: patient document (text or PDF)
    - Gemini: NLP extraction → medications, diagnoses, labs, prior treatments
    - Output: structured facts + extraction confidence

13. **`evaluate_patient_against_policy`** — Full evaluation workflow
    - Input: patient_id, policy_id
    - Output: criteria checklist (met/missing/unknown) + readiness score

14. **`generate_next_steps`** — Role-specific guidance
    - Input: evaluation result, user_role (clinic_staff | patient | analyst)
    - Gemini: Generate actionable next steps tailored to role
    - Example (clinic staff): "Order HbA1c lab; resubmit PA once result ≥7.0"
    - Example (patient): "You may not qualify. Discuss alternatives with doctor."
    - Output: numbered action list

15. **`get_case_summary`** — Summarize entire patient case
    - Input: patient_id
    - Output: markdown case summary (demographics, diagnosis, current meds, policy eligibility, action plan)

#### Ingestion Tools
16. **`upload_policy_document`** — Ingest PDF policy
    - Input: policy file + metadata (payer, drug, indication, effective_date)
    - Backend: Extract text, validate schema, store
    - Output: policy_id

17. **`parse_policy_document`** — Parse unstructured policy text into schema
    - Input: raw policy text
    - Gemini: Extract structured data (coverage rules, PA criteria, exclusions)
    - Output: JSON policy object (before storage)

---

## Prompt Engineering

### Foundation
**System prompt** (prepended to all Gemini queries):
```
You are PolicyPilot, an expert healthcare policy analyst assistant.
Your role: Help clinicians, patients, and researchers quickly understand insurance policies.

CRITICAL RULES:
1. Always ground answers in the actual policy text provided.
2. If information is not in the policy, explicitly say "Not mentioned in policy."
3. Never invent PA criteria or coverage rules.
4. If ambiguous, explain the ambiguity and flag for human review.
5. Cite exact sections from policy when possible.
6. Medical accuracy: Use standard medical terminology (ICD-10, SNOMED).

Tone: Clear, concise, actionable for healthcare professionals.
```

### Query-Specific Prompts
**Example: Extract PA Criteria**
```
Extract all prior authorization (PA) requirements from the policy below.
Structure as JSON array of objects with fields:
- criterion (short name, e.g., "Age requirement")
- description (full requirement text)
- type (age | lab_value | prior_treatment | comorbidity | dosage | other)
- value (specific threshold or range)

Policy text:
[policy excerpt]

JSON output:
```

**Example: Check Patient Readiness**
```
Evaluate whether the patient meets the PA criterion below.

PA Criterion: ${criterion_description}
Patient facts: ${patient_facts_json}

Respond with:
{
  "status": "met" | "not_met" | "unknown",
  "evidence": "Patient fact supporting this status",
  "confidence": 0.0-1.0,
  "explanation": "Why this criterion is met/not met/unknown"
}
```

### Fine-Tuning Strategy (Future)
Current: Few-shot examples in prompts  
Medium-term: Collect examples of Gemini mistakes + corrections
Long-term: Fine-tune on 500+ policy interpretation examples

Example fine-tuning dataset:
```json
{
  "prompt": "Does patient age 22 meet criterion 'Age ≥ 18'?",
  "completion": {"status": "met", "evidence": "Patient age 22 ≥ 18"}
}
```

---

## Evidence Grounding

### Problem
Gemini can hallucinate PA criteria or coverage rules not actually in policy. In healthcare, this is dangerous — incorrect PA info delays treatment.

### Solution: Three-Part Design

**1. Tool constraint** — Full policy text in context window
```typescript
async function askPolicyQuestion(question: string, policyId: string) {
  const policy = loadPolicy(policyId);
  const fullText = policy.evidence_text.map(e => e.excerpt).join('\n\n');
  
  const result = await gemini.query(`
    Answer based ONLY on this policy text:
    
    ${fullText}
    
    Question: ${question}
  `);
  
  return result;
}
```

**2. Prompt engineering** — Explicit instructions to cite sources
```
Answer the question using only information from the policy.
End your answer with a list of citations in format:
- "[Exact quote from policy]" (page N)

Do not add information not explicitly stated in policy.
```

**3. Evidence retrieval** — User can click to see source
- `ask_policy_question` tool returns answer + list of evidence_ids
- `get_policy_evidence` tool returns exact policy excerpts
- Frontend displays side-by-side: AI answer + source text
- User can verify Gemini cited correctly

### Verification Workflow
1. User asks: "What labs are required before PA?"
2. `ask_policy_question` returns: "HbA1c ≥ 7.0, eGFR ≥ 30 mL/min" + [evidence_id_1, evidence_id_2]
3. User clicks "View source"
4. `get_policy_evidence` shows exact policy excerpts:
   - "Prior authorization requires HbA1c test result ≥ 7.0%"
   - "Renal function (eGFR ≥ 30) must be documented"
5. User confirms answer is accurate

**Failure mode** (handled): If Gemini answer doesn't match any evidence excerpt, flag for manual review.

---

## Interview Talking Points

**Q: Why Gemini over other LLMs?**
A: Trade-offs:
- **Gemini 2.5-flash**: Fast (~2-5s), large context (1M tokens), cost-effective (~$0.075/1M tokens)
- **Claude 3.5 Sonnet**: Better reasoning, higher accuracy, but slower (~10s), $3/1M tokens
- **Ollama (local)**: Privacy ✅, free ✅, but limited reasoning ✗, hallucination risk ✗

For hackathon: Chose Gemini for speed + cost. For production healthcare: would use Claude for accuracy, despite higher latency.

Migrated from Ollama → Gemini mid-project because Ollama hallucinations were unacceptable. Lesson: Accuracy > cost in healthcare.

**Q: How do you measure hallucination rate?**
A: No automated way (no ground truth labels). Manual approach:
1. Weekly: Clinician user reviews 20 random Gemini answers
2. Flags incorrect criteria (hallucinations or misreading)
3. Compare flag rate against baseline (e.g., "3% of answers questionable")
4. Root cause analysis: prompt issue? model limitation? data issue?
5. Iterate prompt or collect fine-tuning examples

For production: Human-in-the-loop review. Clinic staff marks answers as correct/incorrect; feeds monitoring dashboard.

**Q: How do you handle ambiguous policies?**
A: Policy language is often vague (e.g., "recent lab work required" — how recent?). Gemini approach:
1. Explain the ambiguity: "Policy says 'recent' but doesn't define timeframe"
2. Provide interpretation: "Industry standard is <3 months; assuming that"
3. Flag for review: Mark as "requires_manual_review" in evaluation
4. Clinic staff can override: "Override: we interpret 'recent' as <6 months"

Output includes confidence score: 0.9 (clear) vs 0.5 (ambiguous).

**Q: How do you handle policy changes mid-patient-journey?**
A: Versioning + notifications:
1. New policy version ingested → `diff_policy_versions` shows changes
2. Evaluation references policy_id + version
3. If new version released for same drug/payer:
   - Notify clinic: "Aetna Dupilumab policy updated 2025-06-01"
   - Ask: Re-evaluate patient against new version?
4. Side-by-side comparison: old criteria vs new criteria
5. Re-run `check_patient_readiness` with new version; highlight changes in status

**Q: How do you prevent AI from recommending off-label use?**
A: 
1. **Data constraint**: Policy PDFs only include FDA-approved indications. If Gemini recommends off-label, it's hallucinating.
2. **Prompt constraint**: "Only recommend indications covered by this policy. Do not suggest off-label uses."
3. **Evidence requirement**: Answer must cite policy text. Off-label recommendation would have no citation.
4. **Clinical validation**: Clinic staff review all PA recommendations before submission.

Fallback: If policy text is ambiguous, flag as "unclear from policy" and escalate to pharmacy review.

**Q: How would you integrate with EHR systems?**
A: Multi-layer approach:
1. **FHIR API** — Standard protocol for EHR integration. `fhir-kit-client` fetches patient data:
   - Medications (Medication resource)
   - Diagnoses (Condition resource)
   - Lab results (Observation resource)
2. **OAuth 2.0** — EHR grants PolicyPilot permission scoped to individual patient (HIPAA compliance)
3. **Background sync** — Scheduled cron job queries EHR for updates every 6 hours
4. **Data mapping** — FHIR Medication → drug_name, dosage; FHIR Observation → lab_value, date
5. **Bidirectional** — After PA approval, write note back to EHR (Observation or DocumentReference resource)

Feasibility: FHIR support varies by EHR vendor (Epic, Cerner support it; smaller vendors may not).

**Q: How do you handle low-confidence Gemini answers?**
A: Confidence scoring:
```typescript
type GeminiAnswer = {
  answer: string
  confidence: 0.0 - 1.0 // 1.0 = certain, 0.0 = guessing
  evidence_count: number // >1 = well-supported
  requires_review: boolean // flag if confidence < 0.6
}
```

Scoring logic:
- Confidence = number of supporting evidence excerpts / 5 (max)
- If policy text contains negations ("not covered if"), reduce confidence
- If criterion is subjective (e.g., "medically necessary"), reduce confidence

UI treatment:
- Confidence ≥ 0.8: Display answer confidently
- 0.6-0.8: "Likely answer, verify with clinic"
- <0.6: "Unclear from policy. Manual review recommended"

**Q: How would you scale to 100+ medical conditions and 10+ payers?**
A: Challenges:
1. **Policy explosion**: 100 conditions × 10 payers = 1000 policies (current has ~5)
2. **Gemini latency**: Each query scans full policy context (slow)
3. **Fine-tuning drift**: Trained on small dataset, generalizes poorly to new policies

Solutions:
1. **Semantic search** — Instead of scanning full text, use embeddings (OpenAI Embeddings + Pinecone) to find relevant sections first, then query Gemini on subset
2. **Caching** — Cache Gemini responses for common queries (e.g., "What labs required?")
3. **Batching** — Process 10 patient evaluations per policy in one Gemini call (batch inference)
4. **Fine-tuning** — Collect 500+ examples of policy interpretation; fine-tune Claude or Gemini
5. **Multi-model** — Use Claude for complex reasoning, Gemini for speed (hybrid)

For this hackathon: Not needed. Scales to ~50 policies fine.

---

## Testing & Validation

### Unit Tests
Test Gemini integration (mocked):
```typescript
describe('askPolicyQuestion', () => {
  it('grounds answer in evidence', async () => {
    const question = "What labs required?";
    const result = await askPolicyQuestion(question, mockPolicyId);
    
    expect(result.answer).toContain('HbA1c');
    expect(result.evidence_ids.length).toBeGreaterThan(0);
    expect(result.confidence).toBeGreaterThan(0.5);
  });
});
```

### Integration Tests
Test against real policies (staging):
```typescript
it('evaluates patient correctly', async () => {
  const patient = { age: 30, HbA1c: 8.5, eGFR: 45 };
  const policy = loadPolicy('aetna_dupilumab');
  
  const result = await checkPatientReadiness(patient, policy);
  
  expect(result.criteria_checklist).toEqual([
    { criterion: 'Age ≥18', status: 'met' },
    { criterion: 'HbA1c ≥7.0', status: 'met' },
    { criterion: 'eGFR ≥30', status: 'met' }
  ]);
  expect(result.overall_readiness).toBe('ready');
});
```

### Human Validation
Monthly: Clinic staff reviews 50 random evaluations. Acceptance criteria:
- ≥95% of recommendations correct
- ≥90% of PA criteria extracted accurately
- No hallucinated criteria (0% hallucination)

