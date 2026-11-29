# GenAI Learning Lab

**Simple, beginner-friendly lab for RAG, agents, multi-agent, and MCP.**

---

## Start Here

**[ROADMAP.md](ROADMAP.md)** — Full roadmap with concepts, must-do projects, interview questions, and links for every stage.

Then:
1. [CONCEPTS.md](CONCEPTS.md) — Embeddings, RAG pipeline, agents, multi-agent, MCP (with diagrams)
2. [INTERVIEW-QUESTIONS.md](INTERVIEW-QUESTIONS.md) — Practice these

Work the modules below after reading the roadmap.

---

## Learning Path

```mermaid
graph LR
    A[1 Foundations] --> B[2 Vector DBs]
    B --> C[3 RAG]
    C --> D[4 Agents]
    D --> E[5 Multi-Agent]
    E --> F[6 MCP]
    F --> G[7 Projects]
```

| Stage | Module | Focus |
|-------|--------|-------|
| 1 | [01-foundations](01-foundations) | LLM calls, parameters, prompts |
| 2 | [02-vector-databases](02-vector-databases) | Chroma, embeddings, filtering |
| 3 | [03-rag-systems](03-rag-systems) | Loaders, splitters, full RAG |
| 4 | [04-agents-and-tools](04-agents-and-tools) | Tool calling, routers, SQL agents |
| 5 | [05-multi-agent](05-multi-agent) | CrewAI crews |
| 6 | [06-mcp](06-mcp) | MCP servers and clients |
| 7 | [07-projects](07-projects) | Real Estate, E-commerce, Leave Management, Finance |
| 8 | [08-fine-tuning](08-fine-tuning) | Fine-tuning exercises |

Each module has a README with objectives, concepts, and links to code.

---

## Key Projects

1. Real Estate Research Tool (URL → RAG + Streamlit)
2. E-commerce Chatbot (semantic router + SQL)
3. Leave Management MCP Server
4. CrewAI Marketing / Email Agents
5. Finance Data Extractor

Details under `07-projects`.

---

## Setup

```bash
uv init my-project
uv add langchain langchain-groq chromadb streamlit
```

Or:
```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Use `.env` for API keys (GROQ_API_KEY, etc.). Never commit secrets.

---

**Next step:** Open [ROADMAP.md](ROADMAP.md).

Companion deep path: [agentic-ai-learning-path](https://github.com/yash9614/agentic-ai-learning-path) → [ROADMAP](https://github.com/yash9614/agentic-ai-learning-path/blob/main/ROADMAP.md).
