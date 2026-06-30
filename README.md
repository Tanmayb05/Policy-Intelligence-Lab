# PolicyPilot

**Healthcare policy intelligence platform — coverage answers in seconds, not hours.**

> Built for the Anthropic x Prompt Opinion Hackathon · Track: Healthcare AI

---

## The Problem

Clinic staff spend 1–2 hours/day answering coverage questions. Payer policies are fragmented PDFs, change constantly, and live in different systems. There's no single source of truth — so providers make decisions on stale data or spend time on hold.

## What It Does

PolicyPilot ingests payer drug policies, normalizes them into a structured knowledge base, and gives clinic staff instant answers:

- **AI Chat** — Ask "Is Herceptin covered for Jennifer Kim under Aetna?" and get a cited answer in seconds
- **Drug Coverage Search** — Look up any drug across all loaded payers at once
- **Cross-Payer Comparison** — Side-by-side policy differences with evidence drill-down
- **Patient Readiness** — Match patient facts (diagnosis, prior therapies, labs) against PA criteria and get a pass/fail checklist
- **Evidence Explorer** — Full-text search across policy documents with page-level citations
- **Policy Change Tracking** — See exactly what changed between policy versions (cosmetic / operational / clinical severity)
- **Next Steps Generator** — Role-specific guidance for clinic staff, payer analyst, and patient after coverage evaluation

---

## Demo

> 📽️ [Demo video — Jennifer Kim's Herceptin coverage decision](https://youtu.be/placeholder)

![PolicyPilot Screenshot](docs/screenshot.png)

**Scenario:** Oncologist has Jennifer Kim (HER2+ metastatic breast cancer) ready for Herceptin. PolicyPilot answers the coverage question — Aetna vs UHC comparison with evidence — in under 3 minutes.

---

## Tech Stack

| Layer      | Tech                                                              |
| ---------- | ----------------------------------------------------------------- |
| Frontend   | React + TypeScript + Vite                                         |
| Backend    | Node.js + Express + TypeScript                                    |
| AI         | Claude API (Anthropic) — chat, extraction, evaluation, next steps |
| MCP        | StreamableHTTP transport for Prompt Opinion integration           |
| Storage    | File-based JSON with versioning (no database)                     |
| Deployment | Vercel (frontend) + Railway (backend)                             |

**MCP Tools exposed (17 total):**
`list-policies`, `get-policy-summary`, `compare-drug`, `ask-policy-question`, `get-drug-coverage`, `get-prior-auth`, `check-patient-readiness`, `upload-policy`, `parse-policy`, `diff-policies`, `get-policy-evidence`, `search-policy-rules`, `extract-patient-facts`, `evaluate-patient`, `generate-next-steps`, `get-case-summary`, `list-policy-versions`

---

## Challenges

**Data standardization** — Every payer writes policy differently. Built a normalization layer that resolves drug aliases (bevacizumab → Avastin/biosimilars), maps PA criteria to a canonical schema, and flags ambiguous fields for manual review.

**Hallucination risk in healthcare** — Every AI answer must be traceable. Implemented hybrid Q&A: deterministic lookup first, LLM only for synthesis, every claim linked back to source policy + page number.

**Change classification** — Diffs between policy versions aren't equal. Built a classifier to tag changes as cosmetic (formatting), operational (workflow), or clinical (PA/step therapy/tier changes) so staff know what actually matters.

---

## What's Next

- Expand to 50+ payers (currently: BCBS NC, Cigna, Aetna, UHC with synthetic data)
- EHR integration for automatic coverage checks at point of care
- Predictive denial risk scoring
- Real-time payer policy feed ingestion

---

## Team

| Name | Links |
| --- | --- |
| Tanmay Bhuskute | [GitHub](https://github.com/tanmaybhuskute) |
| Tejas Shah | [GitHub](https://github.com/Hero4440) |

---

## Hackathon

**Event:** Anthropic x Prompt Opinion Healthcare AI Hackathon  
**Track:** Healthcare Policy Intelligence  
**Submission:** [DevPost](https://devpost.com/software/policy-direct)

---

## Run Locally

**Prerequisites:** Node.js 18+, npm, Claude API key

```bash
git clone https://github.com/your-org/policy-intelligence-lab
cd policy-intelligence-lab
npm install

# Set env vars
cp .env.example .env
# Edit .env — add ANTHROPIC_API_KEY

# Start backend (port 3000)
npm run dev:server

# Start frontend (port 4173) — in a second terminal
npm run dev
```

Open `http://localhost:4173`

Backend health check: `GET http://localhost:3000/api/health`  
MCP endpoint: `http://localhost:3000/mcp` (StreamableHTTP)

---

## Deployment

### Frontend → [Vercel](https://policy-intelligence-peach.vercel.app/)

- Vercel auto-detects Vite config, deploys on push to `main`
- Set `VITE_API_URL=https://<your-app>.railway.app` in Vercel environment variables

### Backend → Railway

- Railway detects `Dockerfile`, builds and deploys the Express + MCP server
- Set `ANTHROPIC_API_KEY`, `NODE_ENV=production`, `PORT=3000` in Railway variables
- Persistent volume mounts at `/data` for file-based policy storage across restarts
- Public URLs auto-generated: `https://<your-app>.railway.app`

```bash
# Health check
GET https://<your-app>.railway.app/api/health

# MCP endpoint (for Prompt Opinion)
https://<your-app>.railway.app/mcp
```
