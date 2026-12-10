<h1 align="center">Hi, I'm Yousef Ismail 👋</h1>

<p align="center">
  <b>Full Stack Engineer</b>: I build data-heavy web apps and offline-first mobile apps, end to end<br/>
  <sub>Deloitte · previously Lockheed Martin Space · Penn State</sub>
</p>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,angular,nodejs,dotnet,postgres,redis,python,fastapi,supabase,flutter,docker,vercel,aws&perline=15" />
</p>

---

### 🧭 About me

- 💼 Full-stack engineer at **Deloitte** (since 2024), building Angular and TypeScript front ends on .NET Core microservices
- 🛰️ Previously built software at **Lockheed Martin Space**
- 🧱 Outside work I take products from idea to production on my own: data pipelines, scoring engines, mobile apps and deploys
- 🕌 Many of them help Muslims memorize the Quran and stay consistent

---

### 🔨 What I'm working on

- 🪶 **Hudhud for iOS:** finishing the correctness milestone (progress never lost, double-counted or wrongly rewarded), then a dark "lamplight" design system on the way to the App Store
- 🏢 **AptRight, Phase 1:** adding tenant complaints, litigation, evictions and landlord portfolios to the building report
- 📖 **Lawh:** word-level AI recitation correction with Whisper and phonetic models

---

### 🚀 Featured work

#### 🪶 [Hudhud](https://github.com/yousefismail01/hudhud) · [website ↗](https://hudhudhifz.com) · *iOS app, in active development*
**Daily Hifz planner that protects what you've memorized before adding anything new.**
The reciter enters what they know and how much time they have each day. A plan engine and memory model then build each day's plan, putting revision ahead of new material, and reward consistency with streaks and surah emblems. It is fully offline with on-device SQLite and versioned migrations, to preserve progress across app restarts. The planning logic is pure and unit-tested, and a single store is the only code that writes progress.
- `React Native` `Expo SDK 58` `Expo Router` `SQLite` `Jest` `TypeScript` · iOS first, Android before public launch

#### 🏢 [AptRight](https://github.com/yousefismail01/aptright) · [live ↗](https://aptright.com)
**Enter a NYC address and get a sourced report on what city records say about the building.**
Geocodes the address to its BBL (borough-block-lot number), then classifies and weights HPD violation history, normalizes it per unit, and computes cure rates. It also lists nearby subway complexes and parks with walk times. Every figure links to its source record.
- **Data engineering:** a cold ETL bootstrap of NYC open data into Postgres, then a daily Vercel Cron that pulls only the ~1% of rows the city changed and rebuilds only the affected buildings (1.3s when nothing changed)
- **Architecture:** a pnpm monorepo containing a Next.js app, a **pure scoring engine** with no DB, network or clock, and shared zod contracts. Plain SQL migrations, Redis caching, and Docker for CI
- `TypeScript` `Next.js` `PostgreSQL` `Redis` `Python ETL` `zod` `Vercel Cron`

#### 📖 [Lawh](https://github.com/yousefismail01/Lawh)
**AI-powered Hifz app with a page-accurate 604-page Madinah Mushaf.**
It schedules review with SM-2+ spaced repetition and per-ayah strength scores, and guides daily sabaq / sabqi / dhor sessions. Data is offline-first in SQLite and syncs with Supabase. The schema already supports multiple riwayahs, and word-level AI recitation correction (Whisper on a GPU-backed FastAPI service) is in progress.
- `React Native` `Expo` `Supabase / Postgres + RLS` `FastAPI` `AWS EC2 GPU`

#### 🎯 [testmyhifdh](https://github.com/yousefismail01/testmyhifdh) · [live ↗](https://testmyhifdh.com)
**Test your memorization: get a random ayah from your range and recite what comes next.**
You pick a juz, surah or page range with drag-to-select and anchor fill. Hints get progressively stronger (first word, then an audio snippet, then the translation), there are 6 reciters, and a mutashabihat mode drills the ~2,500 ayahs that have similar verses.
- `TypeScript` `React` · shipped and in use

#### 🌸 [Hayaa](https://github.com/yousefismail01/hayaa)
**Privacy-first wellness app for Muslim women.** Cycle tracking feeds a purity-state engine that knows the rules of all four madhabs. That state drives prayer obligations, fiqh rulings and guided ghusl, and data is encrypted end to end.
- `Flutter` `Dart` `encrypted sync`

<sub>More: <a href="https://github.com/yousefismail01/deenbuddy">DeenBuddy</a> (Angular 18 + Supabase 40-day deen tracker, <a href="https://deenbuddy.net">live</a>) · <a href="https://github.com/yousefismail01/tawakkul">Tawakkul</a> (Flutter) · <a href="https://instagram.com/ayatunveiled">@ayatunveiled</a> (automated animated-Quran-reel pipeline)</sub>

---

### 🛠️ What I work with

| | |
|---|---|
| **Frontend** | React, Next.js (App Router), Angular, TypeScript (strict), Tailwind, charting and data-dense UIs |
| **Mobile** | React Native / Expo Router, Flutter, offline-first SQLite, Supabase sync |
| **Backend & data** | Node.js, .NET Core microservices, PostgreSQL (RLS, PL/pgSQL, tuning), Redis, Python ETL, FastAPI |
| **Infra** | Vercel (Cron), Supabase, AWS EC2, Docker, monorepos (pnpm workspaces), CI |
| **Practices** | Pure, testable domain logic · schema validation with zod · data you can trace to its source · privacy by design |

---

<p align="center">
  <a href="https://www.linkedin.com/in/yousefaismail/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:yismail3110@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white"/></a>
</p>
