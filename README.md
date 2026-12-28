## Hi there 👋
-->
# Vinoth — Forward Deployed AI Engineer

**AI Consultant · AI Builder · AI Architect · AI Engineer**

I take enterprise AI workflows from ambiguous business problem to **governed, observable, evaluated, cost-bounded production systems**—not fragile prompt demos.

**Focus:** Agentic AI · Hybrid/Multimodal RAG · Agent Harnesses · ADLC · MCP & Tool Calling · OpenTelemetry · Evals · AI Governance (PII, Prompt-Injection, HITL, Budget Guards)

---

### Live Storefront
- **AgenticHub Public Studio:** [studio-two-kappa-61.vercel.app](https://studio-two-kappa-61.vercel.app)

---

### 4 Flagship Reference Systems

| System | Problem Solved | Key Engineering Proof | Stack |
| :--- | :--- | :--- | :--- |
| **[`agentichub`](https://github.com/vinailead/agentichub)** | Unified FDE & ADLC platform across 5 regulated verticals (`banking`, `telecom`, `insurance`, `retail`, `marketing`) | Two-Pass LangGraph `interrupt()` Discovery, `StateGraphHarness` + pluggable `WorkflowRuntime`, 3-track routing (BYOK + caching), NHI RBAC, `TIER_2` HITL locks, hybrid BM25+dense RRF, OTel/OTLP, governed RSI | Python 3.12 · FastAPI · Next.js 16 · SQLAlchemy · Postgres |
| **[`telecom-call-intelligence`](https://github.com/vinailead/telecom-call-intelligence)** | Automates 100% contact-center call QA instead of 2–5% manual sampling | 7-node LangGraph multi-agent pipeline (ReAct extraction + 3-pass self-reflection insights), in-loop + cross-batch `BudgetGuard`, semantic memory, `DecisionLogger`, `PRD`/`ARCHITECTURE`/`SECURITY`/CI | Python · LangGraph · Claude / NVIDIA NIM · FastAPI · Streamlit |
| **[`adk-production-cookbook`](https://github.com/vinailead/adk-production-cookbook)** | 10-recipe production Google ADK arc + dual-runtime compliance blueprint (`Aegis`: ADK + LangGraph) | Multi-provider failover (`Gemini` → `Claude` → `OpenAI`/`Ollama`), chaos failover headers, ADK guardrail callbacks, MCP HITL approvals, OTel/Phoenix, `$0` offline CI eval gate | Python · Google ADK · LiteLlm · LangGraph · FastAPI · Next.js |
| **[`multimodalrag`](https://github.com/vinailead/multimodalrag)** | Structure-aware RAG over complex Indian Insurance (IRDAI) policy PDFs & tables | 9-section IRDAI parser, cross-ref graph (`Excl01`–`Excl18`), Gemini 2.5 Vision table crops, Qdrant + BM25 RRF, `<0.70` abstention, DPDP Act 2023 PII redaction, USD/INR FinOps | Python 3.12 · Gemini 2.5 · Qdrant · BM25 · FastAPI · TypeScript M3 |

---

### Engineering Principles
- **Claims = Evidence:** Benchmarks and test results trace directly to committed artifacts—including raw baseline packs still needing tuning.
- **Deterministic Controls Over Prompt Wishes:** PII redaction, prompt-injection screening, monetary math (`Decimal`), budget circuit breakers, and `TIER_2` HITL locks live in code, not system prompts.
- **Offline Reproducibility (`$0` CI):** Every flagship repo runs lint, type-check, security, and test gates offline with zero paid API spend.
