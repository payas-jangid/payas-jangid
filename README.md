### Payas Jangid

B.Tech CSE undergraduate at **BIT Mesra** (2024–2028) and **Software Engineer Intern** at Digit Micro India. I build backend systems, full-stack web apps, and solve algorithmic problems.

[LinkedIn](https://www.linkedin.com/in/payas-jangid-1b6a85167/) · [LeetCode](https://leetcode.com/u/PAYAS_GOD/) · [Codeforces](https://codeforces.com/profile/CHARGINGCABY) · [CodeChef](https://www.codechef.com/users/pj_max) · [Email](mailto:jangidpayas@gmail.com)

---

#### Experience

**Software Engineer Intern** · Digit Micro India Private Limited *(Remote · Oct 2026 – Present)*  
`FastAPI` `PostgreSQL` `React` `TypeScript` `Redis` `SQLAlchemy` `Alembic` `Docker`

- Multi-tenant OPD records platform enforcing clinic isolation with JWT scoping, Postgres RLS, 4-tier RBAC, and Alembic migrations.
- Async Redis worker (with local fallback) using Tesseract OCR and Claude heuristics to extract vitals, auto-match patient scans, and detect SHA-256/text duplicates.
- Voice-to-Prescription dictation (Web Speech API to signed Rx), Pre-Visit Briefs flagging critical lab trends (e.g., HbA1c spikes), and natural-language clinical search.
- DPDP compliance controls with a time-boxed consent ledger, soft-delete/restore archiving, immutable JSON-diff audit trail, and a Super Admin clinic console.
- WhatsApp/SMS patient delivery (Meta Cloud API / Twilio with consent blocking), containerized with Docker, Nginx, and CI.

---

#### Projects

**[Spoiled](https://github.com/payas-jangid/Spoiled)** · [Live](https://spoiled-lake.vercel.app/)  
`Python` `FastAPI` `PostgreSQL` `pgvector` `Redis` `React` `TypeScript` `WebSockets` `Docker`

Spoiler-safe companion for shows, movies, and books that locks vector and keyword search in SQL so future plots never leak. Indexes subtitles and notes via a Redis worker (SHA-256 dedup), streams cached SSE answers with episode citations, and ships a React/TypeScript UI with Redis Pub/Sub WebSocket watch rooms, a timeline character graph, gated trivia, and pgvector recommendations.  
`0%` spoiler leakage · `96.9%` Recall@5 (50 eval queries) · `678 req/s` cached (`22.9ms` median, k6) · Vercel / Render / Neon

**[lookOut](https://github.com/payas-jangid/lookOut)** · [Live](https://lookout-six-pi.vercel.app/)  
`Node.js` `TypeScript` `Express.js` `PostgreSQL` `Prisma` `Redis` `BullMQ` `WebSockets` `React` `Docker`

Feed tracker unifying Reddit (`.rss`), Hacker News, and GitHub (`.atom`) with BullMQ pollers (`ETag`/`304` backoff), URL canonicalization, SHA-256, and Bloom filters. Groups cross-posted stories using MinHash/LSH, 64-bit SimHash, and Union-Find (`2,000 → 500` clusters at `601 docs/s`), and matches rules in linear time with Aho-Corasick (`500` rules over `1,000` docs in `10.5ms`), pushing live alerts over WebSockets via Redis Pub/Sub.  
`1,204 req/s` local benchmark (`23.99ms` p95) · Lua sliding-window rate limits · Docker

---

#### Technical Skills

- **Languages:** C++, Java, Python, JavaScript, TypeScript, SQL, Bash
- **Frameworks:** React, FastAPI, Node.js, Express.js, SQLAlchemy, Alembic, Zustand
- **Databases & Tools:** PostgreSQL (`pgvector`), Redis, BullMQ, Prisma, WebSockets, Docker, Nginx, GitHub Actions, k6, Git

---

#### Achievements

- **CodeChef:** 3-Star (`1611`) — Global Rank `258` in Starters 229 (Rated)
- **LeetCode:** Knight (`1861`) — Rank `1825` out of `28,000+` in Weekly Contest 483
- **Codeforces:** Pupil (`1337`) — Global Rank `1704` in Round 1097 (Div. 2)
- **Flipkart GRiD 8.0:** Semi-finalist
- **DSA:** Solved `1,000+` problems across multiple platforms

---

#### Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/stats-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/stats-light.svg" />
  <img src="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/stats-dark.svg" alt="GitHub Stats" height="155" />
</picture>
&nbsp;
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/streak-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/streak-light.svg" />
  <img src="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/streak-dark.svg" alt="GitHub Streak" height="155" />
</picture>
