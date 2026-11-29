# Hi, I'm Alian 👋

Computer Science at Western University (graduating May 2028) and software developer intern at RBC, on Direct Investing.

I build backend-heavy, full-stack software and care about the parts that make it trustworthy: idempotency, retries, reconciliation, and tests that try to break things on purpose. I'm looking for software engineering internships for Summer 2027.

---

### 🛠️ Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| 📒 **[Ledgerline](https://github.com/Aliankhann/ledgerline)** | An event-sourced double-entry ledger with a streaming Canadian adjusted-cost-base engine, on synthetic data. Replayed 60k events at ~396k events/s in a local benchmark. | Kotlin · Ktor · Postgres · Redpanda · React |
| 📬 **[Application Tracker](https://github.com/Aliankhann/ApplicationTrackerAI)** | Connects Gmail to track internship applications, with follow-up drafts and a daily digest. Never stores email bodies. Not deployed yet. | Python · FastAPI · Postgres · React · TypeScript |
| 🧾 **[Receipts](https://github.com/Aliankhann/Receipts)** | In progress: a read-only Shopify catalog change log on Next Gen Events that handles duplicate, out-of-order and missed deliveries. Failure suite passes locally against a simulated Admin API; live store testing is next. | TypeScript · React Router · Prisma · Admin GraphQL |
| 🛡️ **[DepGuard](https://github.com/Aliankhann/DepGuard)** | Multi-agent AI pipeline that assesses whether a vulnerable dependency is a real risk in your code. I led the team at Hack Canada 2026: top 10, won the Canadian Founders Track. | Python · FastAPI · React · Auth0 · OSV.dev |
| 🎲 **[Trivia API](https://github.com/Aliankhann/mcp-trivia-server)** | A containerized API that generates trivia questions on any topic with Google Gemini. | TypeScript · Express · Docker |

---

### 🧰 Tech I use

- **Languages:** TypeScript · Python · Kotlin · SQL
- **Backend:** Node.js · React Router · FastAPI · Ktor · Express
- **Frontend:** React · Vite · Tailwind · TanStack Query
- **Data:** Postgres · SQLite · Prisma · SQLAlchemy · Kafka/Redpanda
- **Testing:** Vitest · pytest · Hypothesis · Playwright · property and chaos tests
- **Tooling:** Docker · GitHub Actions · Vercel · Shopify CLI

---

### 💡 How I like to build

- **Write the failure cases first.** Duplicates, crashes, stale data and bad signatures each get a test that causes them.
- **Prove claims with tests.** If a README says something works, there's a test that shows it.
- **Collect as little data as possible.** Least-privilege scopes, no stored secrets, and delete really means delete.

---

📫 Open an issue on any repo, or reach out through my profile.
