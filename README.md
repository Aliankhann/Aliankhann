# Hi, I'm Alian 👋

I build backend-heavy, full-stack software and care about the boring parts that make it trustworthy: idempotency, retries, reconciliation, and tests that try to break things on purpose.

Right now I'm building on **Shopify's Next Gen Events**, and I'm looking for software engineering internships.

---

### 🛠️ Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| 🧾 **[Receipts](https://github.com/Aliankhann/Receipts)** | A Shopify app that keeps a catalog change log built on Next Gen Events. It handles duplicate, out-of-order and missed deliveries, shows the evidence behind every row, and ships a failure suite that causes each problem on purpose (6/6 passing). | TypeScript · React Router · Prisma · App Bridge · Admin GraphQL |
| 📒 **[Ledgerline](https://github.com/Aliankhann/ledgerline)** | An event-sourced double-entry ledger with a streaming Canadian adjusted-cost-base engine. Replays 60k events at ~396k events/s and reconciles with zero drift. | Kotlin · Ktor · Postgres · Redpanda · React |
| 📬 **[Application Tracker](https://github.com/Aliankhann/ApplicationTrackerAI)** | Connects Gmail and tracks every internship application on a status board, with follow-up drafts and a daily digest. It never stores email bodies. | Python · FastAPI · Postgres · React · TypeScript |
| 🛡️ **[DepGuard](https://github.com/Aliankhann/DepGuardAi)** | A multi-agent AI pipeline that checks whether a vulnerable dependency is actually exploitable in *your* code, not just whether a CVE exists. Built at Hack Canada. | Python · FastAPI · React · Auth0 · OSV.dev |
| 🎲 **[MCP Trivia Server](https://github.com/Aliankhann/mcp-trivia-server)** | A containerized API that generates trivia questions on any topic with Google Gemini. | TypeScript · Express · Docker |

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
