# Core Concepts — GenAI Learning Lab

Start here before the modules.

## LLM Basics

- Prompt → model → response.
- Parameters: temperature (creativity), top_p, max tokens.
- Structured output: force JSON via Pydantic or response format.

## Embeddings & Vector Search

Text → embedding vector → store in vector DB (Chroma) → similarity search for relevant chunks.

```mermaid
graph LR
    A[Documents] --> B[Chunk]
    B --> C[Embed]
    C --> D[Vector DB]
    E[Query] --> F[Embed]
    F --> D
    D --> G[Top-k chunks]
```

## RAG Pipeline

1. Load documents
2. Split (with overlap)
3. Embed and store
4. Retrieve top-k for a query
5. Stuff chunks into prompt
6. Generate answer

Production upgrades: hybrid search, reranking, query rewrite, citations, evaluation (RAGAS).

## Agents & Tools

Model decides to call a tool → tool runs → result returned → model continues or answers.

## Multi-Agent (CrewAI)

Multiple agents with roles and tasks. Sequential or hierarchical.

## MCP

Model Context Protocol — standard way to expose tools to agents.

---

**Next:** [INTERVIEW-QUESTIONS.md](INTERVIEW-QUESTIONS.md) then the modules in the main README.
