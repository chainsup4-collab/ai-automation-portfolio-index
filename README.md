# AI Automation Specialist Portfolio

**Darren** — Building production-grade AI automation systems that deliver measurable business value.

[![GitHub](https://img.shields.io/badge/GitHub-chainsup4--collab-181717?logo=github)](https://github.com/chainsup4-collab)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?logo=linkedin)](https://linkedin.com)

---

## 🎯 What I Do

I design and implement **end-to-end AI automation pipelines** that transform unstructured business data into structured, actionable intelligence — with the reliability, observability, and governance required for production deployment.

**Core Competencies:**
- **LLM Application Architecture**: Prompt engineering, structured output, multi-model routing, evaluation
- **Document Intelligence**: Extraction, validation, OCR pipelines, ERP integration
- **Autonomous Agents**: Monitoring, change detection, significance scoring, human-in-the-loop
- **NLP at Scale**: Semantic clustering, deduplication, sentiment, business-weighted prioritization
- **Production Engineering**: Circuit breakers, idempotency, observability, cost optimization, security

---

## 📂 Portfolio Projects

### 1. Document Intelligent Processor (DIP)
**[github.com/chainsup4-collab/ai-automation-portfolio](https://github.com/chainsup4-collab/ai-automation-portfolio)**

> **Invoice-to-ERP automation** with mathematical validation, human review queues, and multi-ERP delivery.

| Aspect | Detail |
|--------|--------|
| **Problem** | Manual invoice data entry: 3 min/doc, 3-5% error rate, $2.50/doc labor |
| **Solution** | End-to-end pipeline: ingestion → OCR → LLM extraction → Pydantic validation → ERP delivery |
| **Key Innovation** | Cross-field math validation (line totals, subtotals, tax), confidence-tiered human review |
| **Business Impact** | 95% faster, 10x fewer errors, 98% cost reduction ($0.03 vs $2.50/doc) |
| **Tech Stack** | Anthropic Claude 3.5 Sonnet, OpenAI GPT-4o, Pydantic, pdfplumber, Azure DI, NetSuite/QuickBooks APIs |

**Architecture:**
```mermaid
flowchart LR
    A[Email/Drive/S3] --> B[Ingestion]
    B --> C[PDF/OCR]
    C --> D[LLM Extraction]
    D --> E[Schema + Math Validation]
    E -->|Valid| F[ERP/DB/Webhook]
    E -->|Invalid| G[Human Review Queue]
```

---

### 2. Competitive Intelligence Monitor (CIM)
**[github.com/chainsup4-collab/competitive-intelligence-monitor](https://github.com/chainsup4-collab/competitive-intelligence-monitor)**

> **Autonomous market intelligence** that tracks 50+ competitors across web, social, and reviews, delivering prioritized alerts and weekly briefings.

| Aspect | Detail |
|--------|--------|
| **Problem** | Manual competitor tracking: 10 hrs/week, 2-4 week detection lag, inconsistent coverage |
| **Solution** | Scheduled collection → diff detection → LLM intelligence extraction → significance scoring → tiered delivery |
| **Key Innovation** | Weighted significance model (Price 30%, Feature 30%, Strategic 25%, Urgency 15%) with auto-routing thresholds |
| **Business Impact** | 10x coverage, 50x faster detection, 90% analyst time reduction |
| **Tech Stack** | Playwright/BeautifulSoup, Jina Reader, sentence-transformers, HDBSCAN, Slack/Notion/Email delivery |

**Architecture:**
```mermaid
flowchart LR
    A[Competitor Config] --> B[Scheduler]
    B --> C[Web/Social/Reviews]
    C --> D[Diff Engine]
    D --> E[LLM Intelligence]
    E --> F[Significance Scoring]
    F -->|High| G[Immediate Slack]
    F -->|Med| H[Weekly Briefing]
```

---

### 3. Unified Customer Feedback Aggregator (UCFA)
**[github.com/chainsup4-collab/customer-feedback-aggregator](https://github.com/chainsup4-collab/customer-feedback-aggregator)**

> **Voice-of-Customer platform** that unifies 7+ feedback channels, discovers themes via semantic clustering, and prioritizes by ARR-weighted business impact.

| Aspect | Detail |
|--------|--------|
| **Problem** | Fragmented feedback (Intercom, G2, surveys, calls), biased manual tagging, 2-3 week latency |
| **Solution** | Multi-source ingestion → PII redaction → atomic theme extraction → HDBSCAN clustering → ARR-weighted scoring |
| **Key Innovation** | Business impact formula blending affected ARR, enterprise count, churn signals, and sentiment velocity |
| **Business Impact** | 25x feedback coverage, unbiased theme discovery, 50x faster insights, protects $2.3M+ ARR |
| **Tech Stack** | Presidio (PII), sentence-transformers, HDBSCAN, Intercom/G2/Gong APIs, Productboard/Linear sync |

**Architecture:**
```mermaid
flowchart LR
    A[7+ Sources] --> B[Normalize]
    B --> C[Dedup + PII Redact]
    C --> D[LLM Theme Extraction]
    D --> E[Embeddings + HDBSCAN]
    E --> F[Theme Consolidation]
    F --> G[ARR-Weighted Scoring]
    G -->|Critical| H[Slack Alert]
    G -->|High| I[Weekly Report + Roadmap Sync]
```

---

## 🛠 Technical Philosophy

| Principle | How I Apply It |
|-----------|----------------|
| **Reliability > Cleverness** | Circuit breakers, idempotency keys, dead-letter queues, validation-first design |
| **Human-in-the-Loop by Default** | Confidence thresholds, review queues, audit trails for every automated decision |
| **Cost Consciousness** | Diff-first pipelines, prompt caching, tiered model routing, local embeddings |
| **Security & Privacy** | PII redaction before LLM, secret managers, encryption, GDPR/CCPA deletion workflows |
| **Observability First** | Structured JSON logs, Prometheus metrics, OpenTelemetry traces, business KPI dashboards |
| **AI Transparency** | Every repo includes `AI_USAGE.md` disclosing human/AI collaboration methodology |

---

## 📫 Let's Connect

I'm actively seeking **AI Automation Specialist / Applied AI Engineer** roles where I can bring production-grade LLM pipelines to real business problems.

- **Email**: (available on request)
- **GitHub**: [github.com/chainsup4-collab](https://github.com/chainsup4-collab)
- **LinkedIn**: [linkedin.com/in/...](https://linkedin.com)

---

*All projects in this portfolio were architected and directed by me, with implementation accelerated using AI pair programming (Claude Code). Each repository includes an `AI_USAGE.md` detailing the human/AI collaboration methodology.*