<div align="center">
  <img src="./assets/pixel-hero.svg" alt="PAYAS JANGID — Pixel Art Battle Arena" width="860" />
</div>

<p align="center">
  <a href="https://www.linkedin.com/in/payas-jangid-1b6a85167/"><img src="https://img.shields.io/badge/LINKEDIN-161B22?style=for-the-badge&color=0A66C2" alt="LinkedIn" height="28" /></a>
  &nbsp;
  <a href="https://leetcode.com/u/PAYAS_GOD/"><img src="https://img.shields.io/badge/LEETCODE-161B22?style=for-the-badge&logo=leetcode&logoColor=FACC15" alt="LeetCode" height="28" /></a>
  &nbsp;
  <a href="https://codeforces.com/profile/CHARGINGCABY"><img src="https://img.shields.io/badge/CODEFORCES-161B22?style=for-the-badge&logo=codeforces&logoColor=38BDF8" alt="Codeforces" height="28" /></a>
  &nbsp;
  <a href="https://www.codechef.com/users/pj_max"><img src="https://img.shields.io/badge/CODECHEF-161B22?style=for-the-badge&logo=codechef&logoColor=D4A373" alt="CodeChef" height="28" /></a>
  &nbsp;
  <a href="mailto:jangidpayas@gmail.com"><img src="https://img.shields.io/badge/EMAIL-161B22?style=for-the-badge&logo=gmail&logoColor=E63946" alt="Email" height="28" /></a>
</p>

<br />

<div align="center">
  <img src="./assets/pixel-patrol.svg" alt="Pixel art alt-mode highway patrol" width="860" />
</div>

### `// ACTIVE MISSION`

**Software Engineer Intern** · Digit Micro India Private Limited *(Remote · Oct 2026 – Present)*  
`FastAPI` · `PostgreSQL` · `React` · `TypeScript` · `Redis` · `SQLAlchemy` · `Alembic` · `Docker`

- Built a multi-tenant OPD records platform enforcing clinic isolation via JWT scoping, Postgres **RLS**, 4-tier RBAC, and Alembic migrations.
- Implemented an async **Redis** worker (with local fallback) using **Tesseract OCR** and Claude heuristics to extract vitals, auto-match patient scans, and detect SHA-256/text duplicates.
- Shipped **Voice-to-Prescription** dictation (Web Speech API → signed Rx), **Pre-Visit Briefs** flagging critical lab trends (e.g., HbA1c spikes), and natural-language clinical search.
- Added **DPDP compliance** controls (time-boxed consent ledger, soft-delete archiving, immutable JSON-diff audit trail), **WhatsApp/SMS** delivery (Meta/Twilio), Docker, Nginx, and CI.

### `// FEATURED BUILDS`

<table>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/payas-jangid/Spoiled">Spoiled</a></strong> &nbsp;·&nbsp; <a href="https://spoiled-lake.vercel.app/"><code>live ↗</code></a><br />
      <sub><code>Python</code> · <code>FastAPI</code> · <code>pgvector</code> · <code>Redis</code> · <code>React</code> · <code>Docker</code></sub><br /><br />
      Spoiler-safe companion for shows, movies, and books locking hybrid vector &amp; keyword search in SQL so future plots never leak. Async Redis ingestion (SHA-256 dedup), cached SSE citations, Redis Pub/Sub watch rooms, timeline character graph &amp; gated trivia.<br /><br />
      <code>0% leakage</code> · <code>96.9% Recall@5</code> · <code>678 req/s</code> · <code>22.9ms p50</code>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/payas-jangid/lookOut">lookOut</a></strong> &nbsp;·&nbsp; <a href="https://lookout-six-pi.vercel.app/"><code>live ↗</code></a><br />
      <sub><code>Node.js</code> · <code>TypeScript</code> · <code>Prisma</code> · <code>BullMQ</code> · <code>Redis</code> · <code>Docker</code></sub><br /><br />
      Feed tracker unifying Reddit (<code>.rss</code>), Hacker News &amp; GitHub (<code>.atom</code>) via BullMQ pollers (<code>ETag</code>/<code>304</code>), SHA-256 &amp; Bloom filters. Clusters stories with MinHash/LSH, SimHash &amp; Union-Find (<code>2,000 → 500</code> @ <code>601 docs/s</code>) and runs Aho-Corasick alerts over WebSockets.<br /><br />
      <code>1,204 req/s</code> · <code>23.99ms p95</code> · <code>10.5ms</code> rule match
    </td>
  </tr>
</table>

<br />

<div align="center">
  <img src="./assets/pixel-duel.svg" alt="Pixel art Energon melee duel" width="860" />
</div>

<h3 align="center"><code>// TECH STACK</code></h3>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cpp,java,py,ts,js,bash,react,fastapi,nodejs,express,postgres,redis,prisma,docker,nginx,githubactions,git,linux&perline=9&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cpp,java,py,ts,js,bash,react,fastapi,nodejs,express,postgres,redis,prisma,docker,nginx,githubactions,git,linux&perline=9&theme=light" />
    <img src="https://skillicons.dev/icons?i=cpp,java,py,ts,js,bash,react,fastapi,nodejs,express,postgres,redis,prisma,docker,nginx,githubactions,git,linux&perline=9&theme=dark" alt="Tech Stack" />
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQLAlchemy-161B22?style=flat-square&logo=sqlalchemy&logoColor=E63946" alt="SQLAlchemy" height="25" />
  <img src="https://img.shields.io/badge/Alembic-161B22?style=flat-square&logo=python&logoColor=E6EDF3" alt="Alembic" height="25" />
  <img src="https://img.shields.io/badge/pgvector-161B22?style=flat-square&logo=postgresql&logoColor=38BDF8" alt="pgvector" height="25" />
  <img src="https://img.shields.io/badge/BullMQ-161B22?style=flat-square&logo=redis&logoColor=E63946" alt="BullMQ" height="25" />
  <img src="https://img.shields.io/badge/WebSockets-161B22?style=flat-square&logo=socketdotio&logoColor=E6EDF3" alt="WebSockets" height="25" />
  <img src="https://img.shields.io/badge/Zustand-161B22?style=flat-square&logo=react&logoColor=FACC15" alt="Zustand" height="25" />
  <img src="https://img.shields.io/badge/k6-161B22?style=flat-square&logo=k6&logoColor=C084FC" alt="k6" height="25" />
</p>

<br />

<h3 align="center"><code>// RANKED &amp; ACHIEVEMENTS</code></h3>

| Arena | Tier | Rating | Peak / Milestone |
| :--- | :--- | :---: | :--- |
| **CodeChef** · [pj_max](https://www.codechef.com/users/pj_max) | 3-Star | `1611` | Global Rank `258` · Starters 229 (Rated) |
| **LeetCode** · [PAYAS_GOD](https://leetcode.com/u/PAYAS_GOD/) | Knight | `1861` | Rank `1825 / 28,000+` · Weekly Contest 483 |
| **Codeforces** · [CHARGINGCABY](https://codeforces.com/profile/CHARGINGCABY) | Pupil | `1337` | Global Rank `1704` · Round 1097 (Div. 2) |
| **Flipkart GRiD 8.0** | Semi-finalist | — | National Track |
| **DSA** | — | `1,000+` | Problems solved across platforms |

<p align="center">
  <a href="https://leetcode.com/u/PAYAS_GOD/">
    <img src="https://leetcard.jacoblin.cool/PAYAS_GOD?theme=dark&ext=contest" alt="LeetCode Stats — PAYAS_GOD" height="255" />
  </a>
  &nbsp;
  <a href="https://codeforces.com/profile/CHARGINGCABY">
    <img src="https://codeforces-readme-stats.vercel.app/api/card?username=CHARGINGCABY&force_username=true&theme=github_dark&bg_color=0d1117&border_color=30363d" alt="Codeforces Stats — CHARGINGCABY" height="255" />
  </a>
</p>

<h3 align="center"><code>// TELEMETRY</code></h3>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/stats-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/stats-light.svg" />
    <img src="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/stats-dark.svg" alt="GitHub Stats" height="160" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/streak-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/streak-light.svg" />
    <img src="https://raw.githubusercontent.com/payas-jangid/payas-jangid/output/streak-dark.svg" alt="GitHub Streak" height="160" />
  </picture>
</p>

<br />

<div align="center">
  <img src="./assets/pixel-finale.svg" alt="Pixel art ending scene" width="860" />
</div>
