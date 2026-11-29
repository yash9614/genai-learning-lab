# GenAI Learning Lab — Roadmap

**Practical, hands-on path.** Concepts, must-do projects, interview questions, and links for every stage.

Companion deep path: [agentic-ai-learning-path ROADMAP](https://github.com/yash9614/agentic-ai-learning-path/blob/main/ROADMAP.md)

---

## Stage 1 — Foundations

**Concepts to know**
- LLM call basics, temperature, max tokens
- Prompt engineering fundamentals
- Structured output (JSON / Pydantic)

**Must-do**
- Make a simple LLM call with different temperatures
- Extract structured data with a Pydantic model

**Interview questions**
- What is temperature and when do you change it?
- Difference between embedding and LLM?

**Links**
- [01-foundations](01-foundations)
- [CONCEPTS.md](CONCEPTS.md)

---

## Stage 2 — Vector Databases

**Concepts to know**
- Embeddings
- Vector similarity search
- Metadata filtering
- ChromaDB basics

**Must-do**
- Create embeddings and store them in Chroma
- Query with metadata filters

**Interview questions**
- What is a vector database?
- Why use metadata filters?

**Links**
- [02-vector-databases](02-vector-databases)

---

## Stage 3 — RAG Systems

**Concepts to know**
- Document loaders and text splitters (with overlap)
- Full RAG pipeline: load → chunk → embed → retrieve → generate
- Basic evaluation ideas (relevance, faithfulness)

**Must-do**
- Build a complete RAG pipeline over your own documents
- Compare different chunk sizes

**Interview questions**
- Walk through a basic RAG pipeline.
- Why chunk with overlap?
- How do you evaluate RAG?

**Links**
- [03-rag-systems](03-rag-systems)
- [agentic path Production RAG Pipeline](https://github.com/yash9614/agentic-ai-learning-path/blob/main/reference/PRODUCTION-RAG-PIPELINE.md)

---

## Stage 4 — Agents and Tools

**Concepts to know**
- Tool / function calling
- Semantic router
- SQL agent pattern

**Must-do**
- Tool-calling agent or semantic router that chooses between FAQ and SQL

**Interview questions**
- What is tool calling?
- When use a router vs a full agent?

**Links**
- [04-agents-and-tools](04-agents-and-tools)

---

## Stage 5 — Multi-Agent (CrewAI)

**Concepts to know**
- Role-based agents
- Sequential vs hierarchical crews
- Task collaboration

**Must-do**
- Simple CrewAI crew (e.g. marketing or email agents)

**Interview questions**
- Sequential vs hierarchical multi-agent?
- When use CrewAI vs LangGraph?

**Links**
- [05-multi-agent](05-multi-agent)

---

## Stage 6 — MCP

**Concepts to know**
- Model Context Protocol
- MCP server vs client
- Exposing tools via MCP

**Must-do**
- Leave Management MCP Server (or equivalent)

**Interview questions**
- What is MCP?
- Why use MCP instead of hard-coded tools?

**Links**
- [06-mcp](06-mcp)

---

## Stage 7 — Projects

**Must-do (priority order)**
1. Real Estate Research Tool — URL → RAG + Streamlit
2. E-commerce Chatbot — semantic router for FAQ + SQL product queries
3. Leave Management MCP Server
4. CrewAI Marketing / Email Agents
5. Finance Data Extractor

**Links**
- [07-projects](07-projects)

---

## Stage 8 — Fine-tuning (optional)

**Concepts to know**
- When to fine-tune vs use RAG or prompting
- Basic fine-tuning workflow

**Links**
- [08-fine-tuning](08-fine-tuning)

---

## Full Interview Practice

- [INTERVIEW-QUESTIONS.md](INTERVIEW-QUESTIONS.md)
- Deeper bank: [agentic-ai-learning-path INTERVIEW-QUESTIONS](https://github.com/yash9614/agentic-ai-learning-path/blob/main/INTERVIEW-QUESTIONS.md)

---

## How to Use This Roadmap

1. Start at Stage 1.
2. Read the module README, do the must-do, answer the interview questions.
3. Move to the next stage only after the must-do is working.
4. After Stage 7, continue to the [agentic roadmap](https://github.com/yash9614/agentic-ai-learning-path/blob/main/ROADMAP.md) for LangGraph, Agentic RAG, HITL, and advanced multi-agent patterns.

**Next step:** Open [CONCEPTS.md](CONCEPTS.md) then begin Stage 1.
