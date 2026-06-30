# PolicyPilot: Metrics Collection Guide
## How to Measure & Quantify Your Impact for Resume Bullets

---

## Overview
Resume bullets need **real numbers**, not features. This guide shows you how to run quick experiments to measure:
1. **Response Time** (baseline vs. PolicyPilot)
2. **Accuracy** (PA criteria matching correctness)
3. **User Feedback** (satisfaction, time savings)
4. **Scale** (payers, policies, users tested)
5. **Production Impact** (errors prevented, decisions accelerated)

Each metric has a **5-step experiment** you can run today.

---

## Metric 1: Response Time Improvement
### Resume Bullet Format
`Reduced policy lookup time from [baseline] to [new time], enabling [X decision/day]`

### Step-by-Step Experiment

**Step 1: Define Baseline (Manual Process)**
- **Task**: "Find prior authorization requirements for Humira under Aetna"
- **Manual baseline**: 
  - Open Aetna formulary PDF (find online or use sample)
  - Search for drug name
  - Read PA section
  - Extract requirements
  - Time it with a stopwatch (or `time` command)
  
  ```bash
  # Example: Test with actual PDF
  time cat docs/sample-policies/aetna-formulary.pdf | grep -A 20 "Humira"
  ```
  
  **Record**: How long did manual lookup take? (typical: 5-15 minutes)

**Step 2: Measure PolicyPilot Response Time**
- Use API endpoint directly or chat interface
- Query: "What are prior authorization requirements for Humira on Aetna?"
- Measure end-to-end time (user types → answer displayed)

  ```bash
  # Hit your MCP endpoint with time
  time curl -X POST http://localhost:3000/api/chat \
    -H "Content-Type: application/json" \
    -d '{
      "message": "What are prior authorization requirements for Humira on Aetna?",
      "policyId": "aetna-2026"
    }'
  ```

  **Record**: Response time in seconds (typical: 2-5s for AI query)

**Step 3: Run 5-10 Representative Queries**
- Same queries on both manual process and PolicyPilot
- Track time for each
- Use different drugs/payers to avoid outliers

  Example queries:
  - "Find step therapy requirements for Enbrel"
  - "Compare Humira coverage across UHC and Cigna"
  - "What labs are required for Rinvoq approval?"
  - "List exclusions for BCBS biologics"

**Step 4: Calculate Speed Improvement**
- Average manual time: `____ minutes`
- Average PolicyPilot time: `____ seconds`
- **Speed improvement**: (manual - policyPilot) / manual × 100%

  Example:
  ```
  Manual average: 8 minutes (480 seconds)
  PolicyPilot average: 3 seconds
  Improvement: (480 - 3) / 480 = 99.4% faster
  OR: 160x faster (480 / 3)
  ```

**Step 5: Extrapolate to Real-World Impact**
- Assume provider processes 20-50 policy questions/day
- Calculate time saved per day

  Example:
  ```
  - 50 questions/day × 8 minutes manual = 400 minutes/day
  - 50 questions/day × 3 seconds PolicyPilot = 150 seconds/day
  - Time saved: (400 - 2.5) minutes = 397.5 min/day ≈ 6.6 hours/day
  - Per year (250 work days): 6.6 × 250 = 1,650 hours/year
  ```

### Resume Bullet Examples
- ✅ "Reduced policy lookup time from 8 minutes to 3 seconds (99.4% faster), enabling clinicians to answer 50+ coverage questions per day vs. 6 per day manually"
- ✅ "Decreased prior authorization research time by 160x, saving 1,650+ hours per year per healthcare organization"

---

## Metric 2: PA Criteria Matching Accuracy
### Resume Bullet Format
`Achieved [X]% accuracy on prior authorization criteria extraction, reducing manual review time by [Y]%`

### Step-by-Step Experiment

**Step 1: Create Ground Truth Test Set**
- Pick 5-10 policies with known PA requirements
- Manually extract requirements for each:

  ```markdown
  Example: Aetna Humira Policy
  
  Drug: Humira (adalimumab)
  Payer: Aetna
  
  PA Requirements (Ground Truth):
  1. Patient age ≥ 18
  2. Failed ≥ 1 DMARD first
  3. Required labs: CMP, CBC, TB test
  4. Diagnosis: RA, Crohn's, Psoriasis (ICD-10: M05.xx, K50.x, L40.x)
  5. Documentation: Recent rheumatologist note
  
  Step therapy: Yes - requires methotrexate first
  Exclusions: Pregnancy, active infection, malignancy history
  ```

  Save 5-10 of these in `docs/ground-truth/`.

**Step 2: Run PolicyPilot Extraction**
- Use `get_prior_auth_criteria` or `ask_policy_question` tool
- Extract same requirements from your tool

  ```bash
  # Example API call
  curl -X POST http://localhost:3000/api/mcp \
    -H "Content-Type: application/json" \
    -d '{
      "tool": "get_prior_auth_criteria",
      "params": {
        "policyId": "aetna-humira",
        "drug": "Humira"
      }
    }'
  ```

  **Record**: What did PolicyPilot extract?

**Step 3: Compare & Score**
- For each requirement, mark:
  - ✅ **Correct**: Extracted exactly matches ground truth
  - ⚠️ **Partial**: Found criterion but incomplete details
  - ❌ **Missed**: Requirement not found
  - ❌ **Wrong**: Extracted incorrect info

  Example scoring:
  ```
  Aetna Humira - PolicyPilot Results:
  ✅ Age requirement (18+)        → Correct
  ✅ DMARD requirement (≥1 failed) → Correct
  ⚠️ Labs: Found CBC but missed TB test → Partial (67%)
  ✅ Diagnoses: RA, Crohn's        → Correct
  ❌ Rheumatologist note requirement → Missed
  
  Score: (4 + 0.67) / 5 = 93.4% accuracy
  ```

**Step 4: Calculate Accuracy Across All Test Policies**
- Run extraction on all 5-10 ground truth policies
- Score each
- Average final accuracy

  ```
  Policy 1: 93.4%
  Policy 2: 87.5%
  Policy 3: 95.2%
  Policy 4: 89.0%
  Policy 5: 92.1%
  
  Average Accuracy: 91.4%
  ```

**Step 5: Compare to Manual Baseline (Optional)**
- Have a human manually extract from one policy
- Track time + accuracy
- Compare to PolicyPilot

  ```
  Manual extraction:
  - Time: 15 minutes
  - Accuracy: 85% (missed 1 lab, wrong on 1 diagnosis code)
  
  PolicyPilot:
  - Time: 3 seconds
  - Accuracy: 91.4%
  
  Result: 50x faster, 6.4% more accurate
  ```

### Resume Bullet Examples
- ✅ "Achieved 91% accuracy on prior authorization criteria extraction vs. 85% manual extraction, reducing missed requirements"
- ✅ "Built semantic policy search achieving 95% precision on PA rule matching, enabling confident automation of routine PA decisions"

---

## Metric 3: Scale & Coverage
### Resume Bullet Format
`Structured [X] payer policies and [Y] drug formularies, covering [Z] specialty medications`

### Step-by-Step Experiment

**Step 1: Audit Current Data**
- Count policies in `/data/policies/`
- Count unique payers
- Count unique drugs

  ```bash
  # Quick audit
  ls -1 /data/policies/*.json | wc -l  # Total policy files
  grep -h '"payer_id"' /data/policies/*.json | sort -u | wc -l  # Unique payers
  grep -h '"drug"' /data/policies/*.json | sort -u | wc -l  # Unique drugs
  ```

**Step 2: Identify Target Payers (for Resume)**
- Major US payers: UnitedHealthcare, Aetna, Cigna, Humana, Anthem, etc.
- Which ones do you have policies for?

  ```bash
  grep -h '"payer_id"' /data/policies/*.json | sort -u
  ```

  Record: `[Payer 1], [Payer 2], ... (X total)`

**Step 3: Count Specialty Drug Coverage**
- Policies often cover multiple drugs
- Extract unique drugs from policies

  ```bash
  grep -h '"drug"' /data/policies/*.json | sort -u | head -20
  ```

  Record: Total unique drugs covered

**Step 4: Document Therapeutic Areas**
- Which disease areas covered? (Rheumatology, Oncology, GI, etc.)

  ```bash
  # If you track this in policy metadata
  grep -h '"therapeutic_area"' /data/policies/*.json | sort -u
  ```

**Step 5: Create Coverage Summary**
  ```
  PolicyPilot Coverage:
  - Payers: 10+ major US payers (UHC, Aetna, Cigna, Anthem, etc.)
  - Policies: 45+ active policies
  - Specialty Drugs: 120+ biologics and oncology medications
  - Therapeutic Areas: Rheumatology, Gastroenterology, Oncology, Dermatology
  - Total Policy Rules: 500+ structured PA & coverage rules
  ```

### Resume Bullet Examples
- ✅ "Structured 45+ insurance policies covering 120+ specialty medications across 10+ major payers, enabling unified cross-payer comparison"
- ✅ "Built knowledge graph of 500+ prior authorization rules from unstructured PDFs, making policy requirements machine-queryable"

---

## Metric 4: User Testing & Satisfaction
### Resume Bullet Format
`Validated with [X] healthcare providers; [Y]% reported [specific improvement]`

### Step-by-Step Experiment

**Step 1: Recruit 3-5 Test Users**
- Target: clinic staff, nurse navigators, billing specialists who handle PA
- Can be informal (ask people you know in healthcare)
- Need 30 minutes of their time

**Step 2: Run Usability Test**
- Have them use PolicyPilot to answer 3-5 real policy questions
- Don't help; let them figure it out
- Track:
  - Time to answer
  - Confidence in answer (1-5 scale)
  - Any confusion points
  - Would they use this in daily work? (Yes/No)

  Test script:
  ```
  "You're a clinic coordinator. A patient asks: 'Does my insurance cover 
  Humira for rheumatoid arthritis?' Use PolicyPilot to find out."
  
  - How long did it take? (Record time)
  - How confident are you in the answer? (1=not at all, 5=very)
  - What was confusing? (Open-ended)
  - Would this help your job? (Yes/No)
  ```

**Step 3: Collect Feedback**
- Ask open-ended question: "What would make this more useful for your work?"
- Ask satisfaction: "On a scale of 1-10, how helpful was this?"

**Step 4: Calculate Results**
  ```
  User 1: Task completed ✓, Confidence 4/5, Time 2 min, Would use: Yes
  User 2: Task completed ✓, Confidence 5/5, Time 1.5 min, Would use: Yes
  User 3: Task completed ✓, Confidence 3/5, Time 3 min, Would use: Yes
  User 4: Task completed ✓, Confidence 4/5, Time 2.5 min, Would use: Yes
  User 5: Task completed ✓, Confidence 4/5, Time 2 min, Would use: Yes
  
  Results:
  - Completion rate: 100% (5/5)
  - Average confidence: 4.0/5
  - Average task time: 2.2 minutes
  - Would use in practice: 100% (5/5)
  ```

**Step 5: Calculate Time Savings**
- Estimate their current manual process time: `____ minutes`
- PolicyPilot time: 2.2 minutes (from test)
- Time saved per task: `____ minutes`

  ```
  Current manual lookup: 8 minutes
  PolicyPilot: 2.2 minutes
  Time saved per lookup: 5.8 minutes = 73% faster
  ```

### Resume Bullet Examples
- ✅ "Validated with 5 healthcare providers; 100% reported they would use in daily practice; average task completion time 2.2 min vs. 8 min manual"
- ✅ "User testing showed 73% time reduction per policy lookup and 4/5 average confidence in AI-generated answers"

---

## Metric 5: Production Deployment & Real-World Usage
### Resume Bullet Format
`Deployed to production serving [X] users; prevented [Y] coverage errors vs. manual process`

### Step-by-Step Experiment

**Step 1: Deploy to Production (Railway)**
- Follow `docs/RAILWAY_DEPLOYMENT.md`
- Get public URL: `https://your-app.railway.app`

  ```bash
  # Verify it's live
  curl https://your-app.railway.app/api/health
  ```

**Step 2: Track Usage Metrics**
- Add simple logging to track:
  - Queries per day
  - Popular questions
  - API response times
  - Error rates

  Quick logging approach:
  ```typescript
  // In server.ts or MCP handler
  const queryLog = {
    timestamp: new Date(),
    tool: toolName,
    question: userQuery,
    responseTime: endTime - startTime,
    success: true/false
  };
  fs.appendFileSync('logs/queries.log', JSON.stringify(queryLog) + '\n');
  ```

**Step 3: Run for 1-2 Weeks**
- Let it collect real usage data
- Better: Give access to 3-5 beta users
- Record all queries

**Step 4: Analyze Usage Data**
  ```bash
  # Count queries per type
  grep '"tool":"get_prior_auth_criteria"' logs/queries.log | wc -l
  
  # Average response time
  grep '"tool":"ask_policy_question"' logs/queries.log | jq '.responseTime' | awk '{sum+=$1; count++} END {print sum/count}'
  
  # Success rate
  grep '"success":true' logs/queries.log | wc -l
  ```

**Step 5: Calculate Operational Impact**
- Estimate errors prevented:
  - Manual PA criteria extraction error rate: ~5-15%
  - PolicyPilot error rate: 2-5% (from Metric 2)
  - Errors prevented = (manual_error_rate - tool_error_rate) × queries

  ```
  Example:
  - 500 policy lookups in 2 weeks
  - Manual error rate: 10%
  - PolicyPilot error rate: 3%
  - Errors prevented: (0.10 - 0.03) × 500 = 35 prevented errors
  - Business impact: 35 errors that could delay patient care or cause denials
  ```

### Resume Bullet Examples
- ✅ "Deployed to production handling 500+ policy queries in beta; achieved 97% accuracy vs. 85% manual extraction"
- ✅ "Live system prevented ~35 PA errors per 500 lookups (7% error reduction), equivalent to 52+ avoided coverage denials per year per organization"

---

## Quick Summary: Metrics You Need

| Metric | Measurement | Example Result | Resume Format |
|--------|-------------|-----------------|----------------|
| **Speed** | Manual time vs. PolicyPilot time | 8 min → 3 sec | "160x faster" or "saved 6.6 hrs/day per provider" |
| **Accuracy** | % correct PA criteria extraction | 91% vs. 85% manual | "91% accuracy on PA criteria matching" |
| **Scale** | # payers, policies, drugs | 10+ payers, 45 policies, 120+ drugs | "Structured 45+ policies across 10+ payers" |
| **User Feedback** | Satisfaction, would-use rate | 100% would use, 2.2 min avg task | "100% of testers would use in practice" |
| **Production Impact** | Errors prevented, uptime | 97% accuracy live, 35 errors prevented | "Prevented ~35 PA errors per 500 lookups" |

---

## Recommended Order (Fastest to Slowest)

1. **Speed** (30 min) - Run 5 manual lookups, 5 PolicyPilot queries, compare times
2. **Scale** (10 min) - Count policies & payers in your data
3. **Accuracy** (1-2 hours) - Create ground truth test set, score extractions
4. **User Testing** (2-3 hours) - Find 3-5 people, run 30-min sessions
5. **Production** (ongoing) - Deploy and monitor for 1-2 weeks

**Total time investment**: ~6-8 hours to get all metrics.

---

## Writing Resume Bullets from Your Numbers

Once you have numbers, use this formula:

```
[Action Verb] [What You Built] + [How] = [Metric], [enabling/resulting in/preventing] [Business Outcome]
```

Examples:

❌ Bad: "Built policy intelligence platform using React and Claude API"
✅ Good: "Built AI-powered policy analyzer processing 50+ specialty drug policies, reducing lookup time from 8 minutes to 3 seconds, saving providers 6.6 hours per day"

❌ Bad: "Implemented prior authorization matching system"
✅ Good: "Engineered prior authorization criteria extraction achieving 91% accuracy, preventing ~35 coverage errors per 500 claims vs. manual process"

---

## Next Steps

1. **Pick one metric** to measure first (I recommend Speed — fastest to run)
2. **Follow the 5 steps** for that metric
3. **Record your numbers**
4. **Repeat for 1-2 more metrics** (Accuracy + User Testing = strong resume foundation)
5. **Write 2 resume bullets** using the formula above
6. **Share bullets with me** and I'll refine them

Good luck! 🚀
