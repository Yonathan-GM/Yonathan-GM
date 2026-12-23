# Hi, I'm Yonathan Girma 👋

**AI Engineer** building LLM applications: RAG systems, AI agents, and the backends that run them.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/yonathan-girma1)

- 🔭 **Now:** in 10 Academy's 12-week TRP2 program, building and evaluating agent systems
- 🧠 **Focus:** retrieval, agent orchestration, model routing, evaluation

---

## Featured projects

### 🤖 [Delivery Harness](https://github.com/Yonathan-GM/delivery-harness)
An AI "software factory". It takes an order from a client it has never seen, interviews the client's staff, has a coding agent build the product, and tests it before release.
- A different model from the builder writes the checks that gate each release
- If a build fails its checks, a safe fallback version is served instead
- New versions go live while traffic keeps flowing

`Python` `MCP` `Claude Code` `Starlette` `SQLite`

### 🔀 [Routed Harness](https://github.com/Yonathan-GM/trp2-week1-routed-harness)
A plugin for the Pi coding agent that picks the right model for each step, using rules a non-engineer can read.
- **63% lower estimated cost** than always using the strong model, on 5 held-out coding tasks
- The trade-off: it solved 1 of 5 tasks, against 2 of 5 for the strong model
- Every routing decision is logged with its reason and cost

`TypeScript` `Python` `Docker` `Harbor` `SWE-rebench`

### 🩺 [Health Knowledge Assistant](https://github.com/Yonathan-GM/health-knowledge-assistant)
A full-stack app for asking questions about public health PDFs. Answers come only from the uploaded documents and cite the pages used.
- Says "I could not find this" when the documents don't cover the question
- User accounts, private documents per user, and automated tests in CI

`Next.js` `TypeScript` `FastAPI` `PostgreSQL + pgvector` `Gemini` `Docker`

### 💼 [DealPilot](https://github.com/Yonathan-GM/dealpilot)
An AI sales assistant API for a B2B distributor. It answers product questions with sources and remembers key facts about each customer.
- Hybrid search that combines meaning and exact keywords, useful for product codes
- Customer memory extracted from past interactions
- 52 automated tests

`Python` `FastAPI` `Supabase` `Gemini`

---

## Tech stack

| Area | Tools |
|---|---|
| **AI / LLM** | RAG, AI agents, MCP, embeddings, hybrid search, Gemini API, LangChain |
| **Backend** | Python, FastAPI, SQLAlchemy, Pydantic |
| **Data** | PostgreSQL, pgvector, Supabase, Pinecone, SQLite |
| **Frontend** | TypeScript, React, Next.js, Tailwind CSS |
| **Tools** | Docker, GitHub Actions, pytest, Git |
