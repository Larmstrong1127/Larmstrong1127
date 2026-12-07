<div align="center">

# Landon Armstrong

**Software Engineer · Web Apps · Backend Services · Automation**

Issaquah, WA · M.S. & B.S. Computer Science, Saint Martin's University · Dean's List 2019–2024

[![Portfolio](https://img.shields.io/badge/Portfolio-larmstrong1127.github.io-6366f1?style=for-the-badge&logo=github&logoColor=white)](https://larmstrong1127.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-landon--armstrong-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/landon-armstrong)
[![Email](https://img.shields.io/badge/Email-la.armstrong19@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:la.armstrong19@gmail.com)

</div>

I build full-stack web apps in React and Node.js, backend services in C#/.NET and Python, and automation that runs on its own. By day I'm a Patient Care Coordinator at 425 Dental, where I prepare monthly KPI reports for leadership and wrote the office's protocols for KPI pulls and lab-case tracking. That job is where my main project came from. I'm looking for entry-level software engineering roles in the Seattle area or remote.

---

## 🦷 DentaVision *(demo-only by design: treatment plans are PHI, so it runs on synthetic data)*

A dental treatment-planning web app, built from a problem I saw firsthand at work. A clinic uploads a scan or photo of a printed treatment plan; **Claude Vision** extracts the CDT codes, tooth numbers and procedure notes; patients see their procedures grouped by visit on an interactive SVG tooth chart, with an AI chat assistant. Two-role JWT auth, a Stripe subscription integration (webhook-driven status sync, subscription gating in auth middleware) wired but never processing live payments, and 20 Jest tests gating deploys through GitHub Actions.

`React 18` · `Node.js/Express` · `MongoDB Atlas` · `Claude Vision` · `Stripe` · `Vercel + Render`

[![Source](https://img.shields.io/badge/Source%20%26%20screenshots-Larmstrong1127/DentaVision-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Larmstrong1127/DentaVision)

---

## 🎖️ WAVets2Tech *(team lead, university client project)*

A veteran-to-tech career platform for Saint Martin's University. I led a team of four from requirements through client delivery. The delivered work is an ASP.NET Core Web API over SQL Server with Entity Framework Core: six controllers and thirteen EF Core entities covering job listings, veteran profiles and an employer directory. The included React client was never developed past a scaffold.

`C#` · `ASP.NET Core Web API` · `Entity Framework Core` · `SQL Server`

[![Source](https://img.shields.io/badge/Source-Larmstrong1127/WAVets2Tech-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Larmstrong1127/WAVets2Tech)

---

## 🎮 Echoed Nights *(published on Steam)*

My M.S. capstone: a first-person horror game I built solo in Unity and C# and took all the way through Steam's publishing review. In the release build, the enemy patrols hand-placed NavMesh waypoints and switches to chasing the player within a 20-unit radius. I originally scoped the enemy AI as reinforcement learning and cut it when stable policies proved out of reach on available compute; the 18-page capstone report in the repo documents that decision. The Unity source is not in the repo.

[![Steam](https://img.shields.io/badge/Steam-Echoed%20Nights-1b2838?style=for-the-badge&logo=steam&logoColor=white)](https://store.steampowered.com/app/4340810/Echoed_Nights/)
[![Repo](https://img.shields.io/badge/Report%20%26%20Docs-Echoed--Nights--Video--Game-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Larmstrong1127/Echoed-Nights-Video-Game)

---

## 🔧 Open source: Omnigent

Pull requests to [omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent), an open-source AI agent platform, each reviewed by its maintainers:

- [#8886](https://github.com/omnigent-ai/omnigent/pull/8886) **(merged)**: the live `/openapi.json` referenced a `ServerStreamEvent` schema it never defined. It now does, through one shared schema builder, with tests that check every reference resolves.
- [#8784](https://github.com/omnigent-ai/omnigent/pull/8784) **(merged)**: documents the two request bodies that `POST /v1/sessions` accepts in the OpenAPI spec.
- [#8887](https://github.com/omnigent-ai/omnigent/pull/8887), [#8781](https://github.com/omnigent-ai/omnigent/pull/8781) (in review): a typed `HostList` response for `GET /v1/hosts`, and a `--policies` CLI flag.

---

## 🎬 Shorts Factory *(runs every week on my own machine)*

An automated short-video pipeline in Python. A local LLM (Ollama) writes the script, a neural voice narrates it line by line, captions are timed to the measured voice length, and FFmpeg renders a 1080x1920 video. A Flask dashboard is where I review each video, edit its title and tags, and approve or reject it. A SQLite job queue and a machine-wide lock run GPU jobs one at a time so they don't fight for memory, and approved videos upload through the YouTube Data API into booked per-channel slots.

`Python` · `Flask` · `FFmpeg` · `Ollama` · `SQLite` · `YouTube Data API`

[![Architecture](https://img.shields.io/badge/Architecture-Larmstrong1127/shorts--factory-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Larmstrong1127/shorts-factory)

---

## ☁️ MedInsight API

A clinical document backend: a LangGraph ReAct agent with four tools over an encrypted document store, Fernet encryption at rest, and an append-only audit trail. Its AWS footprint (ECS Fargate, ECR, S3, DynamoDB) is **defined in four Terraform modules** and deployed by a GitHub Actions pipeline that authenticates over OIDC, with no long-lived keys. To be exact: the infrastructure and pipeline are written but have never been run against a live AWS account; the S3, DynamoDB and KMS paths were exercised against LocalStack instead. Its 40 pytest tests cover auth, encryption and the audit trail end to end.

[![Source](https://img.shields.io/badge/Source-Larmstrong1127/medinsight--api-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Larmstrong1127/medinsight-api)

---

## 🔬 Deeper dives: AI evaluation and measurement

How I test whether AI models hold up on data they haven't seen.

**[EvalForge](https://github.com/Larmstrong1127/evalforge)**: an LLM evaluation platform with an async FastAPI runner, pluggable provider and judge interfaces, a blind A/B rating room for human preference data, and run-vs-run comparison behind a Next.js dashboard. I trained and published a preference reward model ([on Hugging Face](https://huggingface.co/DantheMan124/deberta-preference-reward)) that scores 0.7026 pairwise accuracy against 0.6009 for a public model 2.4× its size, on the same held-out split (N=1,987). The honest caveat: that split is in-distribution for my model and not for the baseline, and on the official RewardBench 2 (25% random floor) mine averages 25.3 against the baseline's 32.0. Both results are published with full protocol on the model card.

**[asset-provenance](https://github.com/Larmstrong1127/asset-provenance)** + **[comfy-workflow-pack](https://github.com/Larmstrong1127/comfy-workflow-pack)**: a content-addressed registry for AI-generated media (SHA-256 identity, derivation lineage, OpenUSD export) and a tool that packages ComfyUI graphs as versioned workflow packs. Run against 1,943 real files, the registry recorded 1,791 assets and 934 derivations in 110 seconds, and found that none of them had a recoverable model because generation parameters were never saved per file. The two projects have 144 and 118 tests.

---

## 🛠 Tech Stack

**Languages**: C# · Python · TypeScript / JavaScript · SQL · R

**Web & backend**: React · Next.js · Node.js / Express · ASP.NET Core · Entity Framework Core · FastAPI · Flask · Prisma

**Data & infrastructure**: SQL Server · PostgreSQL · MongoDB · SQLite · Docker · GitHub Actions CI/CD (OIDC) · Terraform · Vercel · Render · AWS services written in Terraform and run against LocalStack, not a live account

**AI**: Claude / OpenAI / Gemini APIs · LLM evaluation · RAG · PyTorch · Hugging Face · Ollama

---

## 📂 More Projects

| Project | Stack | |
|---|---|---|
| **WristFeed**: a Wear OS tile app and a small JSON feed spec, with a 60-case conformance suite shared by the Python and Kotlin parsers | Kotlin, Wear OS, Python | [→](https://github.com/Larmstrong1127/wristfeed) |
| **AgentForge**: multi-LLM agent builder with tool calling and SSE streaming | TypeScript, Next.js 16, Prisma | [→](https://github.com/Larmstrong1127/agentforge) |
| **TechCon Convention Site**: exhibitor and booth management | ASP.NET Core MVC, EF Core, SQLite | [→](https://github.com/Larmstrong1127/TechCon-Convention-Site) |
| **DocuChat**: RAG document Q&A with cited answers | FastAPI, ChromaDB, Sentence Transformers | [→](https://github.com/Larmstrong1127/DocuChat) |
| **A\* Pathfinding**: heuristic search with a 10-case xUnit suite | C# | [→](https://github.com/Larmstrong1127/A-Star-Algorithm) |

---

<div align="center">
<sub>Software engineer in Issaquah, WA · open to entry-level software engineering roles in the Seattle area or remote</sub>
</div>
