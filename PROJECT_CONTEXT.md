# Project Context Template

Use this to capture project details once. Feed to Claude/ChatGPT with job description to generate tailored resume bullets.

---

## Project Identity
- **Name**: 
- **Duration**: (start date – end date or "ongoing")
- **Your Role**: (e.g., founder, lead engineer, data scientist, full-stack)
- **Team Size**: (solo / X people)

---

## Problem & Impact
- **Problem Solved**: (what was broken/missing?)
- **Your Solution**: (what did you build?)
- **Impact/Outcomes**: 
  - Quantified metrics (users, %improvement, time saved, cost reduction)
  - Qualitative wins (user feedback, adoption, recognition)

---

## Technology Stack
- **Languages**: 
- **Frameworks/Libraries**: 
- **Databases**: 
- **Infrastructure/Tools**: 
- **Architecture Pattern**: (e.g., microservices, monolith, serverless)

---

## Key Responsibilities & Achievements
List 5-7 bullets covering:
- What you designed/built
- Technical decisions made & why
- Challenges solved
- Processes/systems you created

**Format for each:**
```
[Action verb] [what] [using tech/approach] [to achieve result]
```

Example:
- Architected real-time data pipeline using Kafka & PostgreSQL, reducing latency from 30s to 2s for 50K daily users
- Led API redesign from REST to GraphQL, cutting client code by 40% and reducing network payload by 60%

---

## Challenges & Solutions
- **Challenge 1**: [problem] → **Solution**: [how you fixed it] → **Learning**: [what you learned]
- **Challenge 2**: ...

---

## Why It Matters (Context for Interviewer)
- **Industry/Domain**: 
- **Competitive Advantage**: 
- **What You'd Do Differently Next Time**: 

---

## Usage Instructions

### Step 1: Fill This Out
Complete all sections honestly. Include failed experiments — they show judgment.

### Step 2: Feed to Claude
**Prompt format:**
```
Here's my project context:

[paste filled-out template]

---

I'm applying for a [job title] role at [company/domain].

Job description focuses on: [key skills from JD]

Generate 4 resume bullets tailored to this role. Each bullet should:
- Use keywords from the job description
- Quantify impact where possible
- Highlight the skill they're hiring for
- Be concise (one line, fit in resume)

Format: [Verb] [accomplishment] [impact/result]
```

### Step 3: Iterate
- Try different job descriptions
- Swap keywords to match roles
- Keep best bullets in master resume

---

## Example (Filled Out)

### Project Identity
- **Name**: PolicyPilot
- **Duration**: Jan 2024 – Present
- **Your Role**: Full-stack founder
- **Team Size**: Solo

### Problem & Impact
- **Problem Solved**: Insurance policy documents are 50+ pages of legal jargon; users can't extract key terms
- **Your Solution**: Built AI-powered policy analyzer using Claude API; extracts deductibles, coverage limits, exclusions in 30 seconds
- **Impact/Outcomes**: 
  - 500 users in beta, 4.8★ rating
  - Average time-to-decision reduced from 2 hours to 5 minutes
  - Reduces customer support requests by 35%

### Technology Stack
- **Languages**: Python, TypeScript
- **Frameworks/Libraries**: Next.js, FastAPI, Claude SDK
- **Databases**: PostgreSQL, Redis
- **Infrastructure**: Docker, AWS Lambda, S3
- **Architecture**: Serverless microservices + React frontend

### Key Responsibilities & Achievements
- Designed end-to-end PDF parsing pipeline using Claude's vision capability, enabling instant extraction of policy terms from images (50+ page documents processed in <2s)
- Built React frontend with real-time streaming responses, reducing perceived latency from 30s to <5s perception of processing
- Implemented Redis caching layer, cutting API calls by 65% and reducing costs from $0.12 to $0.04 per document
- Architected secure multi-tenant document storage using AWS S3 + presigned URLs, enabling HIPAA compliance
- Optimized Claude API prompts through systematic testing, achieving 98% accuracy on key term extraction vs. 72% baseline

### Challenges & Solutions
- **Challenge**: Claude API rate limits during beta surge → **Solution**: Implemented queue system with async processing → **Learning**: Async jobs better for document processing than sync APIs
- **Challenge**: Users confused by extracted terms format → **Solution**: Built visual UI with color-coded sections → **Learning**: Same data, different presentation = 3x better UX

### Why It Matters
- **Industry**: InsurTech — $300B market with massive UX friction
- **Competitive Advantage**: Fastest policy reading tool on market (competitors take 2-5 min)
- **Next Time**: Would invest earlier in user research; built first 3 months before talking to customers

