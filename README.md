# Abdelrahman Al-Nammourah (`@911nxt`)

**AI Engineer | MCP, Hybrid RAG, LLM Security & Multi-Agent Systems**  
Amman, Jordan

[![GitHub](https://img.shields.io/badge/GitHub-911nxt-181717?logo=github&logoColor=white)](https://github.com/911nxt)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdulrahman--r--alnammoura-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdulrahman-r-alnammoura/)
[![Email](https://img.shields.io/badge/Email-abdulrahman.alnammoura%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:abdulrahman.alnammoura@gmail.com)
[![Location](https://img.shields.io/badge/Location-Amman%2C%20Jordan-0F766E)](#)

---

## About Me

- Building **production-grade AI systems** focused on safe tool execution (MCP), high-precision Hybrid RAG, low-latency LLM security firewalls, and automated multi-agent engineering workflows.
- **Co-founder & AI Specialist** at **AI Future X (Basma)** and **CCO** at **Tech Agent**, shipping applied AI solutions from prototype to deployment.
- **Technical Support, Lab Supervisor & Course Lecturer** at **Al-Zaytoonah University of Jordan**, bridging academic fundamentals with hands-on software and AI engineering.
- **AI Mentor** at **GDG on Campus ZUJ**, helping developers build, evaluate, and deploy reliable LLM applications.

---

## Featured AI Engineering Projects

| Project | Description | Engineering Highlights | CI |
| --- | --- | --- | --- |
| [`mcp-sql-analyst`](https://github.com/911nxt/mcp-sql-analyst) | Read-only **MCP server** for safe AI database analytics against SQLite & PostgreSQL. | `sqlglot` AST firewall, `mode=ro` & read-only transactions, automatic `LIMIT` clamping, query timeouts, 59 passing tests. | [![CI](https://github.com/911nxt/mcp-sql-analyst/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/mcp-sql-analyst/actions/workflows/ci.yml) |
| [`hybrid-rag-studio`](https://github.com/911nxt/hybrid-rag-studio) | Modular **Hybrid RAG** engine & evaluation workbench built with FastAPI. | BM25 + Dense Vector search via **RRF** & Min-Max fusion, reranking, verified `[n]` citations, ablation benchmark (`1.0000` Recall@3 / MRR / NDCG@3, `~1.2 ms` latency). | [![CI](https://github.com/911nxt/hybrid-rag-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/hybrid-rag-studio/actions/workflows/ci.yml) |
| [`prompt-guard-gateway`](https://github.com/911nxt/prompt-guard-gateway) | Drop-in OpenAI-compatible **LLM Security Firewall & PII Privacy Gateway**. | Unicode/Base64 normalizer, noisy-OR injection scorer, Luhn/Mod-97/entropy PII vault with safe rehydration, output guard, SHA-256-only audit logs (`0.056 ms` p50). | [![CI](https://github.com/911nxt/prompt-guard-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/prompt-guard-gateway/actions/workflows/ci.yml) |
| [`agentic-pr-reviewer`](https://github.com/911nxt/agentic-pr-reviewer) | Multi-agent **StateGraph PR Reviewer** for automated DevSecOps code review. | Python AST Security/Performance/Correctness agents + optional LLM reviewer, diff-scoped deduplication, GitHub inline reviews & **SARIF 2.1.0** output (`0.458 ms/PR`). | [![CI](https://github.com/911nxt/agentic-pr-reviewer/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/agentic-pr-reviewer/actions/workflows/ci.yml) |
| [`semantic-cache-proxy`](https://github.com/911nxt/semantic-cache-proxy) | OpenAI-compatible **Semantic Caching Proxy** with live cost-savings dashboard. | L1 SHA-256 + L2 NumPy cosine vector lookup, SQLite persistence, TTL/LRU eviction, `58.3%` hit rate / `55.3%` cost reduction / `2.38x` avg latency speedup (`0.00%` false hits). | [![CI](https://github.com/911nxt/semantic-cache-proxy/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/semantic-cache-proxy/actions/workflows/ci.yml) |
| [`llm-eval-harness`](https://github.com/911nxt/llm-eval-harness) | Declarative YAML **LLM Evaluation Platform** with CI regression gating & leaderboard dashboard. | 6 composable scorers (JSON Schema, Groundedness, Rubric Judge), async multi-model runner, SQLite run history, `exit 0/1` CI gate, self-contained SVG HTML leaderboard. | [![CI](https://github.com/911nxt/llm-eval-harness/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/llm-eval-harness/actions/workflows/ci.yml) |
| [`deep-research-swarm`](https://github.com/911nxt/deep-research-swarm) | Multi-agent **Deep Research & Fact-Verification Swarm** with SSE live streaming & Studio UI. | Orthogonal facet planner, parallel BM25/Tavily workers, cross-source contradiction verifier (`14` conflicts flagged), `100.0%` citation validity, `96.9%` topic coverage. | [![CI](https://github.com/911nxt/deep-research-swarm/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/deep-research-swarm/actions/workflows/ci.yml) |
| [`ai-ops-webhook-hub`](https://github.com/911nxt/ai-ops-webhook-hub) | Event-driven **AI Automation Hub** with HMAC webhooks, YAML DAG workflows & n8n integration. | Constant-time HMAC-SHA256 & idempotency guard, retries + SQLite **DLQ** with 1-click replay, WebCrypto Ops Console (`144.4 events/sec`, `100%` retry recovery & sig rejection). | [![CI](https://github.com/911nxt/ai-ops-webhook-hub/actions/workflows/ci.yml/badge.svg)](https://github.com/911nxt/ai-ops-webhook-hub/actions/workflows/ci.yml) |

---

## Core Tech Stack

**AI & Agents**  
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-FastMCP-111827)
![Hybrid RAG](https://img.shields.io/badge/RAG-BM25%20%2B%20Dense%20%2B%20RRF-0D9488)
![LLM Security](https://img.shields.io/badge/LLM%20Security-Guardrails%20%26%20PII%20Vault-DC2626)
![Multi-Agent](https://img.shields.io/badge/Orchestration-StateGraph%20Agents-4F46E5)
![LLMOps](https://img.shields.io/badge/LLMOps-Evals%20%26%20Semantic%20Cache-0F766E)

**Backend & Data**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic%20v2-E92063?logo=pydantic&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-SQLite%20%7C%20PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![sqlglot](https://img.shields.io/badge/AST-sqlglot%20%7C%20Python%20ast-334155)

**Cloud & DevSecOps**  
![Microsoft Azure](https://img.shields.io/badge/Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?logo=githubactions&logoColor=white)
![SARIF](https://img.shields.io/badge/SARIF-2.1.0-0969DA)
![Ruff](https://img.shields.io/badge/Ruff-Linting-D7FF64?logo=ruff&logoColor=black)
![Pytest](https://img.shields.io/badge/Pytest-Testing-0A9EDC?logo=pytest&logoColor=white)

**Automation & Workflows**  
![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71?logo=n8n&logoColor=white)
![REST APIs](https://img.shields.io/badge/APIs-OpenAI--Compatible%20%2F%20REST-1F2937)
![SSE](https://img.shields.io/badge/Streaming-SSE%20%26%20Webhooks-7C3AED)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

---

## Profile Snapshot

[![Followers](https://img.shields.io/github/followers/911nxt?label=Followers&style=social)](https://github.com/911nxt?tab=followers)
[![Stars](https://img.shields.io/github/stars/911nxt?affiliations=OWNER&style=social)](https://github.com/911nxt?tab=repositories)

> Always open to collaborating on AI engineering, agentic architectures, RAG evaluation, and LLM security. Reach out via [abdulrahman.alnammoura@gmail.com](mailto:abdulrahman.alnammoura@gmail.com).
