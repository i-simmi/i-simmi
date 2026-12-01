# Hi, I'm Simmi

I'm a full-stack developer based in India. I work mostly in TypeScript, with React on the front end and Node.js on the back end, and in Python on AI back-end work.

Lately I have been building the AI features teams keep asking for, and trying to build them the way they would have to run for real: with tests, a cap on what they can spend, and a person in the loop where a wrong answer would matter.

## What I've been building

- **[shop-assistant-mcp](https://github.com/i-simmi/shop-assistant-mcp)**: a small store with an assistant that searches products and edits the cart through tool calls. The same tools are exposed by an MCP server, so Claude Desktop or any other MCP client can shop in it.
- **[docs-support-widget](https://github.com/i-simmi/docs-support-widget)**: a chat widget a site adds with one script tag. It answers from the site's own docs, links every answer to its source, and hands off to a person when the docs don't cover the question.
- **[rag-eval-dashboard](https://github.com/i-simmi/rag-eval-dashboard)**: runs a question set against a RAG assistant, scores the answers and citations, and shows whether a change made it better or worse. It can fail a CI job on a regression.
- **[document-extractor](https://github.com/i-simmi/document-extractor)**: turns invoices, receipts and CVs into validated records that a person reviews, approves and exports.

I also contribute to [ai-solution-accelerator](https://github.com/vinit-dev-repo/ai-solution-accelerator), a Python framework of reusable modules for building AI assistants a business can trust (cited answers, strict data separation, swappable models). I work on modules, package docs, the diagram tooling and browser tests there.

## What I work with

| Area | Tools |
|---|---|
| AI | Claude API (tool use, structured outputs, streaming), Model Context Protocol (MCP) servers, RAG with BM25 and embeddings, agents with tool calling, evals and LLM judges, prompt-injection guards |
| Python | Python 3, uv, pytest, PostgreSQL with pgvector |
| TypeScript | Node.js, Hono, React, Vite, Vitest, Zod, SQLite |
| Containers | Docker with multi-stage builds, non-root images and health checks; Docker Compose for the full stack |
| CI/CD | GitHub Actions pipelines for lint, type checks, tests and builds; an eval gate that fails the build when answer quality drops |
| Testing | Vitest, Testing Library, pytest, Playwright |

## What I'm working on next

- Measuring retrieval quality on real questions instead of my own sample documents.
- Prompt caching, to cut the cost of the repeated part of each request.
- Deploying the projects above to the cloud, with the infrastructure defined in code and a deploy step in the pipeline.

## Get in touch

I'm open to full-time roles and freelance work: [i.simmi@outlook.com](mailto:i.simmi@outlook.com)
