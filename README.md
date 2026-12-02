### Hi, I'm Ishay — I build software that lets AI touch real systems safely.

Full-stack and AI systems engineer in Tel Aviv. Most of my work sits between LLM agents and the databases, APIs and business systems they need to reach: guardrails, policy, audit, and the backend around them.

**Start here**

- **[mcpolyglot](https://github.com/ishay60/mcpolyglot)** — one MCP server for Postgres, MySQL, SQLite, MongoDB and OpenAPI REST APIs. Guardrails are enforced by the server, not requested of the model: per-table policy checked before a query runs, read-only unless writes are granted, redaction, per-agent tokens and an audit log. TypeScript, published on npm as `@mcpolyglot/cli`.
- **[secuserv](https://github.com/ishay60/secuServ)** — a command-line self-test for your own MCP server: connects, lists the tools, runs guardrail checks and prints a pass/fail report with evidence. Python.

**Backend and infrastructure**

- **[llm-gateway](https://github.com/ishay60/llm-gateway)** — LLM API gateway in Go: multiple providers, fallbacks, caching, rate limiting, cost tracking. The README lists what is not implemented yet.
- **[rustcache](https://github.com/ishay60/rustcache)** — Redis-compatible in-memory cache server in Rust. CI on Linux, macOS and Windows.
- **[neural-search](https://github.com/ishay60/neural-search)** — semantic search with FastAPI, sentence-transformers and FAISS: hybrid search and re-ranking.
- **[agentforge](https://github.com/ishay60/agentforge)** — build agents from your documents: answers with source citations, actions through HTTP and MCP tools. FastAPI, LangGraph, React.

**Products in Hebrew**

- **[maamar-musgar](https://github.com/ishay60/maamar-musgar)** — daily Hebrew (RTL) word puzzle built on nested-bracket clues. Next.js, TypeScript, Vitest.
- **[caspian](https://github.com/ishay60/caspian)** — harmonic analysis for Israeli song chord sheets: key detection, roman numerals, borrowed chords.

**Stack:** TypeScript · Python · Go · Rust · Node.js · React / Next.js · FastAPI · LangGraph · Postgres · MySQL · Redis · Docker · n8n

**Contact:** [ishayrosengarten.com](https://ishayrosengarten.com) · [LinkedIn](https://linkedin.com/in/ishay-rosengarten) · ishay60@gmail.com
