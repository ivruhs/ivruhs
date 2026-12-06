<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./card-dark.svg">
  <img alt="Shubham Prasad (ivruhs): Maths & Computing at DA-IICT, software engineer at wundr.fun, LeetCode Knight" src="./card-light.svg" width="100%">
</picture>

<br/>
<br/>


<p align="center">
  <a href="https://shubham-prasad.vercel.app/">
    <strong>🌐 Explore my portfolio ↗</strong>
  </a>
</p>

<br/>


I like turning hard ideas into things people can actually use: AI tools that read whole codebases, databases that enforce their own rules, and small games that teach you something in a few seconds. Most days you'll find me somewhere between a backend, a database and a LeetCode contest.

## 🚀 Featured projects

### 🌟 [Zenoryx](https://github.com/ivruhs/Zenoryx) · cited Q&A over any GitHub repo · [live ↗](https://zenoryx.vercel.app/)

> Ask a question about any GitHub repository and get an answer cited to the exact file and line.

- **Repo-scale RAG:** code is split by its syntax tree with Tree-sitter across 6 languages, so every chunk is a whole function or class
- **Hybrid retrieval:** pgvector cosine search over 3072-d Gemini embeddings, re-ranked for exact identifiers
- **Runs at $0:** a quota-aware pool of 7 free-tier LLMs with per-model token buckets and failover
- **No Redis:** a durable Postgres-backed job queue (atomic claims, exponential backoff, crash recovery) replaced BullMQ

<sub>Next.js 15 · Express 5 · Prisma · Postgres + pgvector · Tree-sitter · Gemini · Groq</sub>

### 🎯 [JobVector](https://github.com/ivruhs/JobVector) · resume vs job matcher · [live ↗](https://job-vector.vercel.app/)

> Read your resume against a job posting, requirement by requirement.

- **Requirement-to-evidence matching:** Gemini splits the posting into single requirements, and each one is matched to the resume line that proves it, using retrieval embeddings and cosine similarity
- **Calibrated, not guessed:** I compared four embedding setups on hand-labelled requirements and picked the one that separated real matches perfectly (AUC 1.0, vs 0.95 for plain similarity)
- **Built to survive the free tier:** a fallback chain across three Gemini models and a shared retry budget keep every analysis inside the serverless time limit, about 5 seconds in a typical run
- **Secure by default:** httpOnly JWT sessions with token versioning, a CSRF guard, zod validation and ownership-scoped data, covered by 34 tests

<sub>React 19 · Redux Toolkit Query · Express 5 · MongoDB · Gemini embeddings · Vercel</sub>

### 📊 [LeetCode Post-Mortem](https://github.com/ivruhs/lc_postmortem) · contest autopsy · [live ↗](https://lc-postmortem.vercel.app/)

> Replay your contest minute by minute and see exactly where the rank went.

- **Exact ranks:** pulls the full leaderboard (~33,000 contestants) with a concurrent, resumable scraper, and reproduces all **20,587** scoring ranks of Weekly Contest 526 exactly
- **Every mistake, priced:** each wrong answer and slow solve ranked by the exact places it cost
- **Live what-if ranks** in the browser: a binary search over finish times sorted per score, O(log n) per scenario, which cut the payload from 1.4 MB to a few KB
- **$0 hosting**

<sub>Next.js 16 · React 19 · TypeScript · Tailwind CSS · Vitest</sub>

### 🗄️ [CONCOURS](https://github.com/ivruhs/dbms_project_concours) · sports fest management system · [live ↗](https://dbms-demo.vercel.app/)

> A sports fest system where the database itself enforces the rules.

- **23-table PostgreSQL schema normalized to BCNF**, designed from interviews with the DA-IICT sports committee
- Role-based permissions, roster locks, a draft-to-published match workflow and audit trails on every match and score
- Rules held by **PL/pgSQL triggers, functions and procedures**, not app code
- **Natural language → SQL**: ask a question in plain English, get the query and the answer back

<sub>PostgreSQL 15 · PL/pgSQL · Next.js · AI</sub>

## 🎮 Software engineer at [wundr.fun](https://wundr.fun)

Wundr is a mobile feed of tiny interactive games, each one leaving a single idea behind. The anti-doomscroll feed.

- **One Door:** the content pipeline that moved every game card out of the app repo into Postgres and a CDN, with versioning, review, go-live, rollback and a post-deploy smoke test, so cards ship without a web or app release
- **Feed recommender:** ordered the feed on launch day. New users start with a curated set of top games, then the feed adapts to how each person plays; one ranking engine shared by the web app, API and a simulator
- **Sign-in and onboarding:** Google sign-in in a retro game-cartridge theme, live as the default sign-in on wundr.fun, plus the pre-launch security pass
- **Games:** 30+ shipped to the live feed, like [Slice](https://wundr.fun/w/slice), [Galla](https://wundr.fun/w/galla), [Sikku](https://wundr.fun/w/sikku) and a [Diwali set](https://wundr.fun/c/diwali), some in real-time 3D with three.js. 60+ PRs merged
- **App and share:** an Expo / React Native upgrade, and share videos rebuilt on WebCodecs

<sub>TypeScript · React · Hono · Postgres · Expo · three.js · Playwright</sub>

## 🛠 Toolbox

<p align="left">
  <img src="https://skillicons.dev/icons?i=cpp,ts,js,py,react,nextjs,tailwind,nodejs,express,threejs&perline=10" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,supabase,prisma,vite,cloudflare,vercel,git,github&perline=10" />
</p>

<sub>Also: Gemini · OpenAI · RAG · pgvector · BullMQ · Tree-sitter · Drizzle · Expo</sub>

## 🏅 Highlights

| | |
|:-:|---|
| 🏆 | **Google Big Code**, Round 2 qualifier (top 1,500 nationwide) |
| 🥈 | **Flipkart GRiD 8.0**, national semi-finalist |
| ⭐ | **LeetCode Knight**: 1900+ rating (top 5%), 900+ problems solved |
| 👨‍💻 | **Core member**, Microsoft Student Technical Club (MSTC) |
| 🎯 | **JEE Main** AIR 8,668 · **JEE Advanced** AIR 13,830 |

## 🌱 Right now

- 📚 **Learning:** AI agents and multi-agent systems, system design, distributed systems, high-performance databases
- 🎬 **Off the clock:** a good TV series, reading about AI, and one more side project

## 📫 Find me

<a href="https://shubham-prasad.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit%20Website-ff9f43?style=flat-square&logo=vercel&logoColor=white" /></a>
<a href="https://linkedin.com/in/shubham-prasad-ivruhs"><img src="https://img.shields.io/badge/LinkedIn-ff9f43?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:shubhamprasad819@gmail.com"><img src="https://img.shields.io/badge/Email-ff9f43?style=flat-square&logo=gmail&logoColor=white" /></a>
<a href="https://wundr.fun/@ivruhs"><img src="https://img.shields.io/badge/wundr-@ivruhs-ff9f43?style=flat-square&labelColor=0d1117" /></a>
