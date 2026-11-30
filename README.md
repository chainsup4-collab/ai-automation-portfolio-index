# AI Automation Specialist Portfolio

**Darren Kyle G. Espino** — Mechanical Engineering Graduate designing AI automation systems.

[![GitHub](https://img.shields.io/badge/GitHub-chainsup4--collab-181717?logo=github)](https://github.com/chainsup4-collab)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin)](https://linkedin.com/in/your-profile)

---

## What I Do

I **design** end-to-end AI automation pipelines that transform unstructured business data into structured, actionable intelligence. My background in mechanical engineering gives me a systems-thinking approach: requirements & tolerances (GD&T → Pydantic schemas), failure mode analysis (FMEA → validation layers), inspection & quality control (SPC → confidence scoring), and documentation for the next engineer.

**Core Competencies (Design Level):**
- **LLM Application Architecture**: Prompt engineering, structured output, multi-model routing, evaluation design
- **Document Intelligence**: Extraction design, validation logic, OCR pipeline specs, ERP integration patterns
- **Autonomous Agents**: Monitoring design, change detection, significance scoring, human-in-the-loop design
- **NLP at Scale**: Semantic clustering specs, deduplication strategies, sentiment, business-weighted prioritization
- **Production Engineering Patterns**: Circuit breakers, idempotency, observability, cost optimization, security — as design patterns

---

## Portfolio Projects — Honest Status

### 1. Document Intelligent Processor (DIP) — **Architecture + Partial Implementation**
**[github.com/chainsup4-collab/ai-automation-portfolio](https://github.com/chainsup4-collab/ai-automation-portfolio)**

> **Invoice-to-ERP automation** with mathematical validation, human review queues, and multi-ERP delivery patterns.

| Aspect | Detail |
|--------|--------|
| **Problem** | Manual invoice data entry: ~3 min/doc, 3-5% error rate, ~$2.50/doc labor (industry estimates) |
| **Solution Design** | End-to-end pipeline: ingestion → OCR → LLM extraction → Pydantic validation → ERP delivery |
| **Key Innovation** | Cross-field math validation (line totals, subtotals, tax), confidence-tiered human review |
| **Status** | **Architecture complete. Pydantic schemas + tests implemented. Integration code AI-generated but untested.** |
| **Tech Stack (Design)** | Anthropic Claude 3.5 Sonnet, OpenAI GPT-4o, Pydantic, pdfplumber, Azure DI, NetSuite/QuickBooks APIs |

**What Works:** Schema validation tests pass. **What Doesn't:** Full integration not tested; `code/` folder has import conflicts; missing `email-validator`; no Dockerfile.

---

### 2. Competitive Intelligence Monitor (CIM) — **Design Concept Only**
**[github.com/chainsup4-collab/competitive-intelligence-monitor](https://github.com/chainsup4-collab/competitive-intelligence-monitor)**

> **Autonomous market intelligence** design for tracking competitors across web, social, and reviews.

| Aspect | Detail |
|--------|--------|
| **Problem** | Manual competitor tracking: ~10 hrs/week, 2-4 week detection lag, inconsistent coverage |
| **Solution Design** | Scheduled collection → diff detection → LLM intelligence extraction → significance scoring → tiered delivery |
| **Key Innovation** | Weighted significance model (Price 30%, Feature 30%, Strategic 25%, Urgency 15%) with auto-routing thresholds |
| **Status** | **Design concept only. No implementation code exists.** |
| **Tech Stack (Design)** | Playwright/BeautifulSoup, Jina Reader, sentence-transformers, HDBSCAN, Slack/Notion/Email delivery |

---

### 3. Unified Customer Feedback Aggregator (UCFA) — **Design Concept Only**
**[github.com/chainsup4-collab/customer-feedback-aggregator](https://github.com/chainsup4-collab/customer-feedback-aggregator)**

> **Voice-of-Customer platform** design unifying 7+ feedback channels with semantic clustering and ARR-weighted prioritization.

| Aspect | Detail |
|--------|--------|
| **Problem** | Fragmented feedback (Intercom, G2, surveys, calls), biased manual tagging, 2-3 week latency |
| **Solution Design** | Multi-source ingestion → PII redaction → atomic theme extraction → HDBSCAN clustering → ARR-weighted scoring |
| **Key Innovation** | Business impact formula blending affected ARR, enterprise count, churn signals, sentiment velocity |
| **Status** | **Design concept only. No implementation code exists.** |
| **Tech Stack (Design)** | Presidio (PII), sentence-transformers, HDBSCAN, Intercom/G2/Gong APIs, Productboard/Linear sync |

---

### 4. AI Support Triage Bot — **Full Implementation (Junior Level)**
**[github.com/chainsup4-collab/ai-support-triage-bot](https://github.com/chainsup4-collab/ai-support-triage-bot)**

> **Production-ready support ticket triage** with classification, entity extraction, KB search, confidence routing, and human review queue.

| Aspect | Detail |
|--------|--------|
| **Problem** | 50-100 tickets/day, 3-5 min manual triage, 15% misrouted |
| **Solution** | Webhook ingestion → LLM classification → KB search → confidence routing → Streamlit review UI |
| **Key Innovation** | Confidence-threshold routing (0.85 auto-route, <0.85 human review), feedback loop for continuous improvement |
| **Status** | **Full implementation with Docker, tests, CI/CD, evaluation harness. Junior-level production code.** |
| **Tech Stack** | FastAPI, PostgreSQL, Redis/RQ, Anthropic/OpenAI, sentence-transformers, Streamlit, Prometheus |

---

## Technical Philosophy (How I Think)

| Principle | How I Apply It |
|-----------|----------------|
| **Reliability > Cleverness** | Design for validation-first, circuit breakers, idempotency, dead-letter queues |
| **Human-in-the-Loop by Default** | Confidence thresholds, review queues, audit trails for every automated decision |
| **Cost Consciousness** | Diff-first pipelines, prompt caching, tiered model routing, local embeddings |
| **Security & Privacy** | PII redaction before LLM, secret managers, encryption, GDPR/CCPA deletion workflows |
| **Observability First** | Structured JSON logs, Prometheus metrics, OpenTelemetry traces, business KPI dashboards |
| **AI Transparency** | Every repo includes `AI_USAGE.md` with honest human/AI role breakdown |

---

## Let's Connect

I'm seeking **AI Automation Specialist / Applied AI Engineer** roles where I can bring systems-thinking to LLM pipeline design and implementation.

- **Email**: (available on request)
- **GitHub**: [github.com/chainsup4-collab](https://github.com/chainsup4-collab)
- **LinkedIn**: [linkedin.com/in/your-profile](https://linkedin.com/in/your-profile)

---

*Each repository includes an `AI_USAGE.md` with an honest breakdown of what I designed vs. what AI generated. The Document Processor has the most implementation; the other two are design concepts; the Triage Bot is a full junior-level implementation.*