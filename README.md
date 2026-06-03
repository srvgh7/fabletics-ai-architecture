# Fabletics Enterprise AI Architecture
### Private On-Prem AI Infrastructure Proposal
*Data Analytics Team — 2026*

---

## Table of Contents
1. [Why On-Prem AI?](#why-on-prem-ai)
2. [What It Can Do](#what-it-can-do)
3. [Architecture](#architecture)
4. [Hardware Options](#hardware-options)
5. [Software Stack](#software-stack)
6. [Cost Breakdown](#cost-breakdown)
7. [ROI Comparison vs Cloud](#roi-comparison-vs-cloud)
8. [Recommendation](#recommendation)

---

## Why On-Prem AI?

Most companies default to ChatGPT, Claude, or Copilot. Those tools are powerful — but they come with a fundamental problem for a company like Fabletics:

> **Every prompt you send leaves your network.**

That means customer PII, margin data, unreleased product plans, vendor contracts, and financial forecasts all flow through a third-party server.

On-prem AI keeps everything inside your walls — with the same conversational interface your team already expects.

### On-Prem vs Cloud AI: Honest Comparison

| Capability | Claude / GPT-4o | On-Prem (Llama 3.1) |
|---|---|---|
| Raw intelligence | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| Code quality | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐ |
| Reasoning | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ |
| **Data privacy** | ❌ Data leaves network | ✅ Fully internal |
| **Cost at scale** | $$$ per token | $ electricity only |
| **Customization** | Limited | Full fine-tuning |
| **No rate limits** | ❌ | ✅ |

**Bottom line:** Cloud models are smarter today. On-prem wins on privacy, cost at scale, and customization. The right answer is **both** — routed intelligently.

---

## What It Can Do

### Data & Analytics
- **Talk to Snowflake in plain English** — "Show me top 10 SKUs by return rate last quarter" → generates and runs SQL
- Summarize dashboard exports into written narratives
- Anomaly detection commentary — explain *why* a metric moved
- Ad-hoc analysis across categories, regions, channels
- Forecast commentary wrapping model outputs in plain English

### Software Engineering
- Write Python, SQL, dbt models, Airflow DAGs
- Debug errors from stack traces
- Build frontend components (React/TypeScript)
- Code review, test generation, internal tooling

### Writing & Communication
- Draft and refine emails, adjust tone (exec vs casual)
- Summarize Slack threads, generate meeting notes from transcripts
- Write presentation outlines and talking points
- Auto-generate status updates from project notes

### Marketing & Merchandising
- Generate hundreds of SKU product descriptions with brand voice
- Email campaign copy and A/B variants
- Trend analysis from returns data, social signals, search trends
- Seasonal planning narratives from historical data

### Operations & Customer Service
- Internal knowledge base Q&A ("What's our VIP return policy?")
- Customer service reply suggestions from past resolutions
- Policy and process lookup for any employee
- Vendor contract key term extraction

### Killer Workflow Example
```
You ask (in Slack or chat UI):
"Why did activewear returns spike in March in the Southwest?"

AI does:
  1. Writes SQL → queries Snowflake
  2. Pulls return reasons, SKUs, region breakdown
  3. Cross-references internal docs/notes
  4. Returns: plain-English answer + SQL used + findings table

Time: 30 seconds vs 2–4 hours manually
```

---

## Architecture

### System Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        USER LAYER                            │
│  Web UI (Open WebUI)  │  Slack Bot  │  Python SDK  │  API   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    GATEWAY / ORCHESTRATION                    │
│  LiteLLM Proxy  ←→  SSO/LDAP Auth  ←→  Rate Limiting        │
│  Routes to right model based on task + data sensitivity      │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    INFERENCE LAYER                            │
│  vLLM (primary)  │  Ollama (dev/test)                        │
│                                                              │
│  Models:                                                     │
│  • Llama 3.1 70B  → general queries, writing, analysis       │
│  • Llama 3.1 405B → complex reasoning, strategy              │
│  • CodeLlama 34B  → SQL, Python, data work                   │
│  • BGE-M3         → embeddings for RAG search                │
│  • Whisper Large  → meeting/call transcription               │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│                    DATA / CONTEXT LAYER                       │
│  RAG Pipeline:                                               │
│  • Qdrant / pgvector  → vector store                         │
│  • Internal docs, runbooks, product catalog, policies        │
│  • Ingestion pipeline (Airflow) — keeps data current         │
│                                                              │
│  Structured Data:                                            │
│  • Text-to-SQL agent → Snowflake / data warehouse            │
│  • Product catalog search                                    │
└─────────────────────────────────────────────────────────────┘
```

### Hybrid Routing (On-Prem + Cloud)

```
                    LiteLLM Gateway
                         │
          ┌──────────────┴──────────────┐
          │                             │
   On-Prem AI                     Cloud API (Claude)
          │                             │
  • Sensitive data             • Complex reasoning
  • Customer PII               • Non-sensitive tasks
  • High-volume routine        • Overflow capacity
  • Snowflake queries          • Latest capabilities
```

---

## Hardware Options

### Option A: Starter / Pilot
**Target: 50–100 active users | Data & Analytics team**

| Component | Spec | Cost |
|---|---|---|
| AI Server | Dell PowerEdge R750 | $35,000 |
| GPUs | 2× NVIDIA A100 80GB | $25,000 |
| RAM | 512GB DDR4 | $5,000 |
| Storage | 8TB NVMe | $3,000 |
| Networking | 25GbE + switch | $3,000 |
| Infrastructure | Rack, UPS, cabling | $4,000 |
| **Total** | | **~$75,000** |

Runs: Llama 3.1 70B + CodeLlama + embedding model simultaneously

---

### Option B: Mid-Scale ⭐ Recommended
**Target: 200–400 active users | Org-wide rollout**

| Component | Spec | Cost |
|---|---|---|
| AI Servers | 2× Dell/HP servers | $70,000 |
| GPUs | 4× NVIDIA A100 80GB | $50,000 |
| RAM | 1TB total | $15,000 |
| Storage | 20TB NVMe | $12,000 |
| Networking | 100GbE + managed switch | $8,000 |
| Infrastructure | Rack buildout + UPS | $10,000 |
| **Total** | | **~$165,000** |

Runs: Llama 3.1 405B + multiple concurrent models + fine-tuned Fabletics model

---

### Option C: Full Enterprise
**Target: 500–2,000 users | Every department**

| Component | Spec | Cost |
|---|---|---|
| AI Servers | 4× enterprise servers | $140,000 |
| GPUs | 8× NVIDIA H100 80GB | $280,000 |
| RAM | 2TB total | $30,000 |
| Storage | 50TB cluster | $25,000 |
| Networking | InfiniBand high-speed | $20,000 |
| Data center buildout | Rack, power, cooling | $25,000 |
| **Total** | | **~$520,000** |

---

## Software Stack

| Tool | Purpose | Cost |
|---|---|---|
| **vLLM** | Inference server — highest throughput, OpenAI-compatible API | Free |
| **LiteLLM** | API gateway — routing, auth, usage tracking, cloud fallback | Free / $12k/yr enterprise |
| **Open WebUI** | ChatGPT-like interface for all employees | Free |
| **Qdrant** | Vector database for RAG (search over internal docs) | Free |
| **Airflow** | Data ingestion pipelines — keeps knowledge base current | Free |
| **Authentik** | SSO — employees use existing login credentials | Free |
| **Grafana + Prometheus** | Monitoring — GPU utilization, latency, usage per team | Free |

**Total software cost: $0–12,000/yr** (vs $0 on-prem + $144k+/yr for cloud seats)

---

## Cost Breakdown

### Option A — Full Annual Cost

| Category | Year 1 | Year 2+ |
|---|---|---|
| Hardware (one-time) | $75,000 | — |
| Personnel (0.5× engineer) | $75,000 | $75,000 |
| Electricity + maintenance | $13,000 | $13,000 |
| Cloud API fallback | $10,000 | $10,000 |
| **Total** | **$173,000** | **$98,000/yr** |

---

### Option B — Full Annual Cost

| Category | Year 1 | Year 2+ |
|---|---|---|
| Hardware (one-time) | $165,000 | — |
| Personnel (1× AI engineer + 0.25× DevOps) | $190,000 | $190,000 |
| Software (LiteLLM Enterprise) | $12,000 | $12,000 |
| Electricity + maintenance | $25,000 | $25,000 |
| Cloud API fallback | $20,000 | $20,000 |
| **Total** | **$412,000** | **$247,000/yr** |

---

### Option C — Full Annual Cost

| Category | Year 1 | Year 2+ |
|---|---|---|
| Hardware (one-time) | $520,000 | — |
| Personnel (2.5× engineers) | $390,000 | $390,000 |
| Software + ops | $85,000 | $85,000 |
| **Total** | **$995,000** | **$475,000/yr** |

---

### Hidden / One-Time Costs to Budget

| Item | Estimated Cost |
|---|---|
| RAG setup (ingesting internal docs) | $15,000–30,000 |
| Snowflake connector + text-to-SQL agent | $20,000–40,000 |
| Employee training + change management | $5,000–10,000 |
| Security audit (PII handling) | $10,000–20,000 |
| Model fine-tuning on Fabletics data | $20,000–50,000 |

---

## ROI Comparison vs Cloud

### What Cloud AI Costs at Fabletics Scale
*(400 active users, heavy data workloads)*

| Item | Annual Cost |
|---|---|
| Claude Team / GPT-4o seats (400 × $30/mo) | $144,000 |
| API usage for Snowflake / data workloads | $80,000–200,000 |
| GitHub Copilot (50 devs × $19/mo) | $11,400 |
| **Cloud Total** | **$235,000–355,000/yr** |

---

### 3-Year Total Cost of Ownership

```
                    Year 1      Year 2      Year 3      3-Year Total
─────────────────────────────────────────────────────────────────────
Cloud API only      $295,000    $295,000    $295,000    $885,000

Option A (pilot)    $173,000    $98,000     $98,000     $369,000  ✅
Option B (mid)      $412,000    $247,000    $247,000    $906,000  ≈ even
Option C (full)     $995,000    $475,000    $475,000    $1,945,000
```

**Option A saves $516,000 over 3 years vs cloud-only.**
**Option B breaks even by Year 2–3 and gives full data privacy.**

---

## Recommendation

### Phased Rollout for Fabletics

```
Phase 1 — Pilot (Months 1–3)         ~$173k
─────────────────────────────────────────────
  • Deploy Option A hardware
  • Data & Analytics team only (20–30 users)
  • Use cases: Snowflake text-to-SQL, report summaries
  • Success metric: analyst hours saved per week

Phase 2 — Org-Wide (Months 4–9)      ~$239k additional
─────────────────────────────────────────────────────────
  • Upgrade to Option B (add 2nd server + GPUs)
  • Hire 1 dedicated AI engineer
  • Roll out: Marketing, Merchandising, Customer Service
  • Add RAG over internal docs, Slack bot, SSO

Phase 3 — Optimization (Year 2)      ongoing
─────────────────────────────────────────────
  • Fine-tune model on Fabletics brand voice + catalog
  • Evaluate Option C based on actual adoption data
  • Build Snowflake-native agents for automated reporting
```

### Decision Criteria for Option C
Only invest in full enterprise infrastructure if:
- Phase 2 adoption exceeds 400 active daily users
- Cloud API costs exceed $300k/year
- Compliance/legal requires strict data residency
- Fine-tuned models show measurable business lift

---

## Open Source Models Referenced

| Model | Parameters | Best For |
|---|---|---|
| Llama 3.1 70B | 70 billion | General tasks, writing, analysis |
| Llama 3.1 405B | 405 billion | Complex reasoning, strategy |
| CodeLlama 34B | 34 billion | SQL, Python, code generation |
| Mistral 7B | 7 billion | Fast, lightweight tasks |
| BGE-M3 | — | Embeddings, semantic search |
| Whisper Large | — | Audio transcription |

All models are open-source, free to use commercially, and can be fine-tuned on proprietary data.

---

## Questions This Proposal Answers

- Can we run AI without our data leaving the building? **Yes.**
- Is it as good as ChatGPT? **Close — and improving every 6 months.**
- What does it cost? **$173k Year 1 for pilot, $98k/yr ongoing.**
- How long until ROI? **Option A pays back in under 18 months.**
- Who manages it? **0.5–1 engineer, existing DevOps can absorb pilot phase.**
- Can we still use Claude/GPT when needed? **Yes — hybrid routing handles this.**

---

*Prepared by: Data Analytics Team, Fabletics*
*For internal use only*
