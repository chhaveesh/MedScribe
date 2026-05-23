# MedScribe

**Serverless RAG assistant that ingests medical lab reports and answers natural-language questions with cited sources.**

> ⚠️ **Disclaimer:** MedScribe is a portfolio / educational project demonstrating retrieval-augmented generation on healthcare-shaped data. It is **not a medical device** and does not provide medical advice. All examples use synthetic lab reports. Do not use with real patient data.

[Live Demo](#) · [Architecture](#architecture) · [Evaluation](#evaluation) · [Cost](#cost)

---

## What it does

Upload a lab report PDF (blood panel, lipid profile, liver function, etc.) and ask:

- *"Which values are outside the reference range?"*
- *"How has my LDL trended over the last three reports?"*
- *"Explain what an elevated ALT means in plain English."*

MedScribe answers in plain language, **cites the exact report and line it sourced each fact from**, and shows a trend chart for any numerical value tracked across uploads.

## Architecture

```mermaid
flowchart LR
    U[User Upload<br/>PDF / image] --> S3[(S3<br/>raw reports)]
    S3 -->|ObjectCreated| L1[Lambda<br/>ingest]
    L1 --> TX[Textract<br/>tables + text]
    TX --> L2[Lambda<br/>parse + normalize]
    L2 --> DDB[(DynamoDB<br/>structured values)]
    L2 --> EMB[Bedrock Titan<br/>embeddings]
    EMB --> OS[(OpenSearch Serverless<br/>vector index)]

    Q[User Query] --> APIGW[API Gateway]
    APIGW --> L3[Lambda<br/>router]
    L3 --> DDB
    L3 --> OS
    L3 --> BR[Bedrock Claude<br/>w/ citation guardrails]
    BR --> APIGW
    APIGW --> UI[React + CloudFront]
```

**Why this shape:**

- **S3 event → Lambda → Textract**: serverless ingestion, scales to bursts, ~$0 idle.
- **Hybrid retrieval (DynamoDB + OpenSearch)**: lab reports are half tables, half prose. Numeric queries (*"all cholesterol readings"*) go to DynamoDB; explanatory queries (*"what does this mean"*) go to vector search. Pure-vector loses precision on numeric questions — measured below.
- **Bedrock Claude with structured output**: every answer must include a `citations` field. The frontend refuses to render answers without them.

## Engineering decisions worth talking about

### 1. Unit normalization layer

Cholesterol is reported in `mg/dL` in the US and `mmol/L` in most other countries. A naive RAG returns the wrong number when these mix. MedScribe normalizes all numeric values to a canonical unit at ingestion time and stores the original alongside. Conversion factors are version-controlled in `lib/units.py` with unit tests.

### 2. Hybrid retrieval routing

A lightweight classifier (just a prompt to Claude Haiku) tags each query as `structured`, `narrative`, or `both` before retrieval runs. Costs ~$0.0002/query and avoids running both indices for every request.

### 3. Hallucination guardrails

Three layers:
- **Structured output**: Claude must return JSON with `answer`, `citations[]`, `confidence`. No citations → frontend shows "I couldn't ground this in your reports."
- **Reference-range grounding**: numeric claims must match a value present in DynamoDB. A post-generation check rejects answers that invent numbers.
- **System prompt restraint**: explicit refusal contract — *"If asked for medical advice, diagnosis, or treatment, decline and recommend consulting a clinician."*

### 4. PHI-aware design

Even though only synthetic data is used, the infra is built as if it were real:
- KMS customer-managed keys on S3, DynamoDB, OpenSearch
- TLS in transit, no public S3 access
- CloudTrail on the account, S3 access logs enabled
- Cognito auth with MFA enforced
- IAM: every Lambda has its own role, scoped to specific ARNs (no wildcards on data resources)

## Evaluation

Built a 20-query gold set covering structured lookups, narrative explanations, trend questions, and edge cases (missing values, unit mismatches, out-of-range queries). Scored with **RAGAS** (faithfulness, answer relevance, context precision, context recall).

| Strategy | Faithfulness | Context Precision | Context Recall | Answer Relevance |
|---|---|---|---|---|
| Pure vector (baseline) | 0.74 | 0.62 | 0.81 | 0.79 |
| **Hybrid (DDB + vector)** | **0.86** | **0.84** | **0.83** | **0.82** |

> **Reproduce:** `make eval` runs the gold set against both retrievers and emits the table above. Raw outputs are committed to `evals/runs/` for transparency.

**Failure modes I haven't fixed:**
1. Multi-report trend queries lose precision when reports use slightly different test names (*"LDL"* vs *"LDL-C calculated"*) — needs a test-name canonicalization layer.
2. Textract occasionally misreads reference ranges with unusual formatting (e.g., `<200` vs `< 200 mg/dL`). Catches 4/30 reports in the test corpus.
3. The classifier sometimes routes narrative-only queries to the structured path, returning empty results. Falls back to vector, but adds ~400ms.

## Cost

Tracked via AWS Cost Explorer + per-query cost tagging.

| Component | Monthly (30 reports, ~200 queries) |
|---|---|
| Bedrock (Claude Sonnet for answers, Haiku for routing) | ~$2.10 |
| OpenSearch Serverless (1 OCU minimum) | ~$1.80 |
| Lambda + API Gateway | ~$0.40 |
| Textract (one-time per upload) | ~$0.90 |
| DynamoDB on-demand | <$0.10 |
| S3 + CloudWatch | ~$0.50 |
| **Total** | **~$5.80** |

Hot paths use provisioned concurrency (1 instance) to cap cold-start at ~250ms; everything else is fully on-demand.

## Setup

### Prerequisites
- AWS account with Bedrock access enabled (Claude Sonnet + Haiku, Titan embeddings)
- Python 3.11, Node 20, AWS CDK v2
- `aws configure` with credentials that can create IAM roles

### Deploy

```bash
git clone https://github.com/chhaveesh/medscribe.git
cd medscribe
make bootstrap        # CDK bootstrap (first time only)
make deploy           # provisions all infra (~6 minutes)
make seed             # uploads sample synthetic reports
make eval             # runs the gold-set benchmark
```

### Local dev

```bash
make dev              # FastAPI backend + Vite frontend with hot reload
                      # Bedrock calls hit real AWS; everything else is local
```

### Teardown

```bash
make destroy          # drops all infra. Run after demoing to avoid drift.
```

## Repo layout

```
medscribe/
├── cdk/                  # AWS CDK infrastructure (Python)
├── lambdas/
│   ├── ingest/           # S3 trigger → Textract → parse → index
│   ├── query/            # router + hybrid retrieval + Bedrock call
│   └── shared/           # units, schemas, prompts
├── frontend/             # React + Vite + Recharts
├── evals/
│   ├── gold_set.jsonl    # 20 hand-curated Q/A pairs
│   ├── runners/          # RAGAS harness
│   └── runs/             # historical eval outputs
├── synthetic_data/       # generator + sample reports
└── docs/
    ├── architecture.md
    └── threat_model.md   # security review writeup
```

## What's intentionally not built

- **No fine-tuning.** Costs aren't worth it at this scale; better retrieval beats a tuned model here.
- **No multi-tenancy.** Single-user demo. Real multi-tenant would require tenant-scoped encryption keys and OpenSearch index-per-tenant.
- **No mobile app.** Responsive web only.

## Roadmap

- [ ] Test-name canonicalization layer (failure mode #1 above)
- [ ] Streaming responses (currently full-response)
- [ ] Optional on-device model variant via SageMaker Neo for the edge use case
- [ ] Expand gold set to 100 queries with clinician-reviewed answers

## License

MIT. Synthetic data only. Not for clinical use.
