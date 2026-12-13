# Hi, I'm Tomasz 👋

Computer Science graduate (M.Sc. and B.Eng. in Information Systems) from
Kielce University of Technology (Politechnika Świętokrzyska).

I'm looking for my first role as a **Junior Full-Stack Developer** or
**Junior Data Analyst / Data Scientist**. I build full-stack apps with
React/Next.js and Node.js or C#/.NET, and I work with data end to end — from
SQL and ETL to statistical analysis and ML models served over a REST API.

## What I work with

- **Frontend**: JavaScript (ES6+), TypeScript, React, Next.js, TanStack Query,
  Tailwind CSS, Vite
- **Backend**: Node.js (Express), C#/.NET (FastEndpoints), Python (FastAPI,
  Flask), REST API design, OOP, Clean Code, design patterns
- **Databases**: PostgreSQL, MS SQL Server, MySQL, Oracle, MongoDB, Redis;
  Prisma, Entity Framework Core, Mongoose; stored procedures, functions and
  triggers (PL/pgSQL)
- **Data & ML**: pandas, NumPy, Matplotlib, scikit-learn, CatBoost; ETL,
  star schema data warehousing, data validation, descriptive statistics,
  regression, classification, cross-validation, hyperparameter tuning
- **Testing**: Jest, Vitest, Supertest, React Testing Library, Cypress,
  Playwright
- **DevOps & tools**: Docker, Docker Compose, CI/CD basics, Git/GitHub,
  Postman, Linux CLI, Excel
- **AI tools**: Claude, Copilot, ChatGPT (code generation, refactoring,
  testing, debugging)

## Projects

**[Beatriz App](https://github.com/tomson218/beatriz-app)** — event ticketing platform (engineering thesis). Users pick numbered seats on an interactive venue map with live availability, then pay with Stripe Checkout or offline, with discount codes. PDF tickets with QR codes are sent by e-mail, and there are event forums and an admin panel. The REST API is documented with Swagger and secured with JWT refresh tokens, Helmet and rate limiting.<br>
`Node.js` `Express` `MongoDB (Mongoose)` `React` `TypeScript` `TanStack Query` `Tailwind CSS` `Stripe` `Jest` `Vitest`

**[Flighttale](https://github.com/tomson218/Flighttale)** — full-stack flight booking app (master's thesis). A Python microservice builds a time-expanded graph of flights and finds the best connections with layovers (Dijkstra, Bellman-Ford, A*). Users pick seats on interactive seat maps, pay with Stripe and get PDF tickets with QR codes. The app also adds the trip to Google Calendar and suggests attractions at the destination using an LLM.<br>
`Next.js` `TypeScript` `Python (Flask, NetworkX)` `PostgreSQL` `Prisma` `Redis` `Stripe` `Docker Compose` · *repository public from 01.2027*

**[VistaFlix](https://github.com/tomson218/vistaflix-app)** — cinema booking app with a live seat map and Stripe Checkout payments. Seats are held for 15 minutes during payment, and admins manage films and screenings in an admin panel. Security includes HttpOnly cookie tokens, CSRF protection and role-based access. The app has unit, integration (real PostgreSQL) and Cypress E2E tests, and runs in Docker with a GitHub Actions CI/CD pipeline.<br>
`C#` `.NET 10` `FastEndpoints` `EF Core` `PostgreSQL` `React` `TypeScript` `TanStack Query` `Tailwind CSS` `Docker` `GitHub Actions`

**[Football Analytics](https://github.com/tomson218/football-analytics)** — match outcome prediction from bookmaker odds, covering the whole data workflow. A Python ETL loads the data into a MySQL star-schema warehouse, followed by statistical analysis (correlation, regression, Elo ratings). A CatBoost classifier tuned with grid search and 5-fold cross-validation was reduced from 25 to 6 features with no loss in quality (AUC 0.716, accuracy 71.1%). The model is served by FastAPI with a React frontend.<br>
`Python (pandas, scikit-learn, CatBoost, FastAPI)` `MySQL` `React` `TypeScript` `Docker Compose`

**[Job Scraper](https://github.com/tomson218/job-scraper)** — self-hosted job offer aggregator that scrapes 13 Polish job boards into one local database. It merges duplicate offers across boards, sorts new offers with custom rules and matches them to your CV profiles. It also tracks applications, interviews and follow-ups, with statistics and a "market" view of in-demand skills. It supports multiple user accounts with JWT authentication.<br>
`Python (Flask, Playwright)` `SQLite` `Redis` `React` `TypeScript`

**[Vocab App](https://github.com/tomson218/vocab-app)** — flashcard app for learning English ↔ Polish vocabulary with spaced repetition. It runs on phones and in the browser and works offline. Words move automatically into sub-sets by level, and AI practice (powered by Claude) generates sentences to translate, writing tasks with feedback, and word sets on any topic. The repo is tested with Jest and Playwright E2E, and a GitHub Actions pipeline builds and publishes the Docker images.<br>
`React Native (Expo)` `TypeScript` `SQLite` `C#` `.NET 10` `FastEndpoints` `PostgreSQL` `Docker` `GitHub Actions` · *private repository*

## Certificates

- Data Fundamentals — IBM (2024)
- Building AI Solutions Using Advanced Algorithms and Open Source
  Frameworks — IBM (2024)
- Cloud Computing Fundamentals — IBM (2024)

## Languages

Polish (native) · English (B2) · German (B1)

## Get in touch

- 📧 tomasz.pstrowski.praca@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/in/tomasz-p-307a44222/)
