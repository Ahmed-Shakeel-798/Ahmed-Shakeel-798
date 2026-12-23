### Hi, I'm Ahmed

Senior software engineer with 5+ years in backend and AI systems. Day to day that's distributed systems,
event-driven microservices, LLM agents, RAG and MCP tooling, plus the DevOps and cloud engineering
to ship and run it all on Azure.

Outside work it's side projects that start with "I wonder if..." and small tools that fix my own annoyances, from software to home decor.

**Interests:** classic literature, mechanical keyboards, D&D, The Witcher 3

---

## Personal Projects

**[Wiki Search Engine](https://github.com/Ahmed-Shakeel-798/wiki-search-engine)** - A Wikipedia search engine built entirely inside PostgreSQL: BM25 keyword search over 240K+ articles, semantic search over all of them with sentence embeddings and an HNSW vector index, and hybrid ranking with weighted Reciprocal Rank Fusion plus optional cross-encoder reranking, served through a FastAPI API and a small search page. Evaluated on a hand-labelled query set: reranking lifts MRR@10 from 0.51 to 0.73 over plain hybrid search, and embedding the full corpus instead of the 25K longest articles lifts long-tail Hit@10 from 0.55 to 0.85.\
`Embeddings` `pgvector` `Hybrid Search` `Reranking` `PostgreSQL` `Python` `FastAPI` `Docker` `GitHub Actions` · *Nov 2026 – Dec 2026*

**[Crypt Brawl](https://github.com/Ahmed-Shakeel-798/crypt-brawl)** - An original real-time multiplayer card game for 2–4 players in the browser ([play it here](https://crypt-brawl-daln.onrender.com)), with four heroes, 120 cards and custom card art, designed and built from scratch. A centralized Node.js server runs a pure, deterministic TypeScript rules engine over WebSockets, and every match is event-sourced into PostgreSQL as it's played, so games survive server restarts and can be replayed move by move. Balanced with a 60,000-match simulator and covered by 300+ tests plus Playwright browser tests that play full matches in CI.\
`TypeScript` `React` `Node.js` `Socket.IO` `PostgreSQL` `Event Sourcing` `Game Design` `Playwright` `Docker` `GitHub Actions` · *Dec 2026*

**[Six Degrees of Wikipedia](https://github.com/Ahmed-Shakeel-798/six_degrees_of_wikipedia)** - Horizontally scalable distributed search that finds the shortest path between any two Wikipedia articles. A pool of Node workers coordinates through Redis using hand-written atomic Lua scripts for frontier claiming, a sorted-set priority frontier, and pub/sub for cross-worker cancellation, streaming live progress to a React client over SSE.\
`Distributed Systems` `Graph Search` `Concurrency` `Node.js` `Redis` `Lua` `SQLite` `React` `Docker` · *Jan 2026*

**[Hourly](https://github.com/Ahmed-Shakeel-798/hourly)** - A minimalist Android screen-time tracker that nudges you hourly to log what you're doing, then sums it into a clean daily report. 100% on-device.\
`Flutter` `Dart` `Kotlin` `Android` · *Jun 2026*

**[LLM vs LLM: Connect Four](https://github.com/Ahmed-Shakeel-798/llm_vs_llm_connect_four)** - Competing LLMs in a game of Connect Four.\
`LLMs` `Python` · *Mar 2026 – Apr 2026*

**[YouTube Tweaks](https://github.com/Ahmed-Shakeel-798/youtube-tweaks)** - A lightweight Chrome extension that lets you choose how many videos YouTube shows per row and recolour it with custom themes, all from a cute slider popup.\
`JavaScript` `Chrome Extension` · *Nov 2026*

**[LeetCode Solutions](https://github.com/Ahmed-Shakeel-798/LeetCode)** - My LeetCode solutions.\
`JavaScript` `Algorithms` · *2022 – 2025*
