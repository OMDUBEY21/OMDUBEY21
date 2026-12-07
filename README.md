# 👋 Hey there, I'm Om Dubey!

### 🤖 AI Engineer | Generative AI | Agentic AI | Backend Engineering

**I build intelligent systems that turn complex workflows into automated, scalable solutions.**

AI Engineer at **Saint-Gobain**, working at the intersection of Generative AI, LLMs, RAG architectures, multi-agent systems and backend engineering.

I enjoy taking AI ideas from architecture to implementation — building systems that solve real-world problems, automate engineering workflows and make knowledge more accessible.

📍 Mumbai, India  
💼 AI Engineer @ Saint-Gobain (Group IT)  
🎓 B.Tech Computer Engineering (Data Science) | CGPA: 9.09  
🏆 SPARK Award 2025–2026

---

## 🚀 What I'm Building

- 🧠 **Enterprise RAG Systems** — Designing intelligent knowledge platforms with hybrid retrieval, semantic search, reranking and evaluation.
- 🤖 **Agentic AI Systems** — Building multi-agent workflows using LangGraph, LangChain and LLM-powered tools.
- ⚙️ **AI Engineering Automation** — Connecting Jira, GitLab and SonarQube to automate software development workflows, from task discovery to merge requests.
- 🌐 **AI-Powered Applications** — Building intelligent applications with Python, FastAPI, Django, React and Next.js.
- 🔬 **Exploring What's Next** — MCP, GraphRAG, Knowledge Graphs, AI evaluation and autonomous agents.

## ⭐ Featured Projects

### 🧠 Enterprise Knowledge Platform (RAG)

*Enterprise RAG | Python | FastAPI | LangChain | Qdrant | BGE-M3 | BM25 | Weighted RRF | Cross-Encoder Reranking | OpenAI API | Redis*

**Purpose:** Organizational knowledge is scattered across documents and difficult to search. This platform enables users to ask natural-language questions and receive context-grounded answers with source citations while reducing hallucinations through retrieval confidence validation.

**How it delivers:**

- **Ingestion:** Multi-format document processing with metadata enrichment, structure-aware parent-child chunking (~700 tokens, 120-token overlap), BGE-M3 embeddings, Qdrant indexing, content-hash deduplication, and document versioning.
- **Hybrid Retrieval:** Combines Qdrant dense vector search and BM25 sparse retrieval using Weighted Reciprocal Rank Fusion (RRF), followed by Cross-Encoder Reranking for improved relevance.
- **Grounded Answers:** Confidence-based retrieval validation with automatic relaxed-filter retries and company-scoped web-search fallback when internal knowledge is insufficient.
- **Traceability:** Every generated answer includes chunk-level source citations for transparent and verifiable responses.

**Evaluation Results (100 Queries):**

| Metric | Result |
|:---|:---:|
| Recall@10 | **100%** |
| MRR@10 | **0.89** |
| Recall@5 | **98.1% → 100%** |
| nDCG@10 | **1.00** |

**Evaluation Methodology:**
- **Dataset:** 100 natural-language evaluation queries.
- **Retrieval:** Hybrid Dense Vector Search + BM25.
- **Ranking:** Weighted Reciprocal Rank Fusion + Cross-Encoder Reranking.
- **Metrics:** Recall@K, MRR@K, and nDCG@K to evaluate retrieval coverage and ranking effectiveness.
- **Optimization:** Baseline versus optimized retrieval performance.

[Project overview with screenshots](https://github.com/OMDUBEY21/Enterprise-Knowledge-Platform-public)

---

### 🤖 AI Engineering Workflow Orchestrator (DevOrbit)
*Agentic AI | LangGraph | Claude Code | FastAPI | Next.js | PostgreSQL | Redis | Celery | Docker*

**Purpose:** Developers lose time switching between Jira, GitLab, SonarQube, Confluence and the terminal. DevOrbit replaces that with one conversation: a Supervisor routes each request to 8 specialist agents, and every write waits for human approval.

**How it delivers:**

- **Ticket to merge request:** Reads the Jira ticket, plans from the real code, implements in isolated Git worktrees, runs tests in Docker sandboxes, debugs failures within a bounded number of rounds, reviews the diff, then commits, pushes and opens a GitLab merge request.
- **Human in the loop:** Approval gates on every write, with PostgreSQL-checkpointed workflows that resume after failures.
- **Evaluation built in:** Static checks and LLM-based requirement checks on every diff, plus a dashboard for completion rate, per-agent latency and token cost.
- **Automation:** Celery Beat schedules recurring and event-triggered Jira and GitLab tasks with exactly-once execution.

**Usage and results (measured from the platform's own execution records):**

| Metric | Result |
|---|---|
| Workflows executed | **218**, with **89%** completion |
| Agent-step success | **94%** |
| Claude Code job success | **95%** |
| Code change sets / GitLab MRs | **53** / **26** |
| Agent-proposed actions approved | **90%** (37 approvals) |
| Time to analyze a ticket / implement it | **~1.2 min** / **~30 s** |
| LLM cost per call | **~$0.03** |
| Automated tests | **215** |

[Project walkthrough with screenshots](https://github.com/OMDUBEY21/devorbit-public)

### 🚀 WebGen AI
*Multi-Agent Systems | GPT-4o | Groq | Chainlit | Vercel*

An AI-powered platform that converts natural-language requirements into fully functional multi-page websites.

- Four-agent architecture: Planner, Coder, Reviewer and Deployer.
- Automated quality checks before deployment.
- Section-level editing without regenerating the entire website.
- Automated Vercel deployment.
- Approximately 90% generation accuracy across 50+ test websites.

---

## 🛠️ Tech Stack & Technologies

### Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

### Generative AI & Agentic AI
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge&logo=groq&logoColor=white)

### Backend & Frameworks
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)

### Databases & Retrieval
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white)

### Cloud, DevOps & Tools
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)

---

## 🏆 Achievements & Recognition

- 🥇 **SPARK Award (2025–2026)** — Recognized for outstanding performance and contributions to enterprise and AI innovation initiatives.
- 🏅 **Top 3 Finalist — Innovation Champion 2025** — Selected among 60+ teams for an AI-powered POC generator.
- 🏆 **1st Place — Inter-College Hackathon** — Led a team of 7 to victory at the TIAA India hackathon.

---

## 📊 GitHub Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=OMDUBEY21&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" height="165"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=OMDUBEY21&layout=compact&theme=tokyonight&hide_border=true" height="165"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=OMDUBEY21&theme=tokyonight&hide_border=true" width="70%"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=OMDUBEY21&theme=tokyo-night&hide_border=true" width="100%"/>
</p>

---

## 🤝 Let's Connect!

I'm always interested in discussing AI engineering, Generative AI, Agentic AI, backend architecture, innovative projects and opportunities to build something impactful.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](YOUR_LINKEDIN_URL)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/OMDUBEY21)
[![Email](https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:omrkd2002@gmail.com)

---

<p align="center">
  <b>⚡ Building. Learning. Automating. Innovating.</b>
  <br/>
  <i>"The future belongs to those who build it."</i>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=OMDUBEY21&style=flat-square&color=blueviolet" alt="Profile views"/>
</p>
