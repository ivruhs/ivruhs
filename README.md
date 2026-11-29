<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./card-dark.svg">
  <img alt="Shubham Prasad (ivruhs): Maths & Computing at DA-IICT, part-time engineer at wundr.fun, LeetCode Knight" src="./card-light.svg" width="100%">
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

### 🌟 [Zenoryx](https://github.com/ivruhs/Zenoryx) · AI code assistant · [live ↗](https://zenoryx.vercel.app/)

> Chat with any GitHub repository and understand a large codebase in minutes.

- **Repo-scale RAG:** code is split by its syntax tree with Tree-sitter, so every chunk is a whole function or class
- **Semantic search** over those chunks with pgvector embeddings
- **Background indexing** on BullMQ + Redis, so big repos never block the chat
- AI explanations and repo insights from Gemini

<sub>Next.js 15 · Express · BullMQ · Redis · Tree-sitter · pgvector · Gemini</sub>

### 🎯 [JobVector](https://github.com/ivruhs/JobVector) · resume vs job matcher · [live ↗](https://job-vector.vercel.app/)

> Read your resume against a job posting, requirement by requirement.

- **Requirement-to-evidence matching:** Gemini splits the posting into single requirements, and each one is matched to the resume line that proves it, using retrieval embeddings and cosine similarity
- **Calibrated, not guessed:** I compared four embedding setups on hand-labelled requirements and picked the one that separated real matches perfectly (AUC 1.0, vs 0.95 for plain similarity)
- **Built to survive the free tier:** a fallback chain across three Gemini models and a shared retry budget keep every analysis inside the serverless time limit, about 5 seconds in a typical run
- **Secure by default:** httpOnly JWT sessions with token versioning, a CSRF guard, zod validation and ownership-scoped data, covered by 34 tests

<sub>React 19 · Redux Toolkit Query · Express 5 · MongoDB · Gemini embeddings · Vercel</sub>

### 📊 [LeetCode Post-Mortem](https://github.com/ivruhs/lc_postmortem) · contest analytics · [live ↗](https://lc-postmortem.vercel.app/)

> Replay your contest minute by minute and see exactly where the rank went.

- Processes **40,000+ submissions** into a rank trajectory in **O(N)**
- A **"what if" rank simulator** on a binary-search analytics engine
- A custom gzip pipeline that cut serverless costs by **85%**

<sub>Next.js · TypeScript · Upstash Redis</sub>

### 🗄️ [CONCOURS](https://github.com/ivruhs/dbms_project_concours) · tournament management system

> A sports tournament system where the database itself enforces the rules.

- **23 BCNF-compliant tables**, designed from scratch
- Business rules held by **stored procedures, functions and triggers**, not app code
- **Natural language → SQL**: ask a question in plain English, get the query back
- Automated tournament scheduling

<sub>PostgreSQL · PL/pgSQL · Next.js · AI</sub>

## 🎮 Part-time at [wundr.fun](https://wundr.fun)

Wundr is a mobile feed of tiny interactive games, each one leaving a single idea behind. The anti-doomscroll feed.

- **Games:** I've made 30+ for the feed, like [Slice](https://wundr.fun/w/slice), [Galla](https://wundr.fun/w/galla), [Sikku](https://wundr.fun/w/sikku) and a [Diwali set](https://wundr.fun/c/diwali), some in real-time 3D with three.js
- **Backend:** the system that ships new games without an app update (Postgres + a CDN, with versions and rollback), and work on the feed's recommendation engine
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
| 🏆 | **Google Big Code**, Round 2 qualifier (top 1500 in India) |
| ⭐ | **LeetCode Knight**: 1850+ rating, 600+ problems solved |
| 👨‍💻 | **Core member**, Microsoft Student Technical Club (MSTC) |
| 🎯 | **JEE Main** AIR 8,668 · **JEE Advanced** AIR 13,830 |

## 🌱 Right now

- 📚 **Learning:** AI agents and multi-agent systems, system design, distributed systems, high-performance databases
- 🎬 **Off the clock:** a good TV series, reading about AI, and one more side project

## 📫 Find me

<a href="https://shubham-prasad.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit%20Website-ff9f43?style=flat-square&logo=vercel&logoColor=white" /></a>
<a href="https://linkedin.com/in/shubham-prasad-ivruhs"><img src="https://img.shields.io/badge/LinkedIn-ff9f43?style=flat-square&logo=linkedin&logoColor=white" /></a>
<a href="mailto:radhakrishn0181@gmail.com"><img src="https://img.shields.io/badge/Email-ff9f43?style=flat-square&logo=gmail&logoColor=white" /></a>
<a href="https://wundr.fun/@ivruhs"><img src="https://img.shields.io/badge/wundr-@ivruhs-ff9f43?style=flat-square&labelColor=0d1117" /></a>
