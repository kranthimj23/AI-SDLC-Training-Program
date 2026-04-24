# 24-Week Master Schedule — Fullstack AI-Native Bootcamp

**Audience:** Freshers and career-switchers (DevOps, doctors, QA, analysts, PMs). No coding background required.
**Duration:** 24 weeks × 6 days/week = 144 sessions.
**Capstone:** A production-grade app deployed to the cloud, observability-instrumented, with an LLM agent, built on camera by each student.

---

## Trainer roster (and their scope)

| Trainer | Scope |
|---------|-------|
| **Rajan** | Main trainer. Writes prompts, generates code via Cursor/Windsurf, onboards apps locally and to the cloud, runs weekly Day-1 "full app in 3 hours" demo. |
| **Madhu** | Frontend deep (HTML, CSS, JS, React, Next.js, UX, accessibility); also teaches backend concepts early weeks. |
| **Malikarjun** | Databases (SQL + NoSQL), data analytics, LLM fundamentals, math for ML, AI agents, RAG, vector DBs. |
| **Kranthi** | System design, Kubernetes, cloud concepts (AWS/GCP/Azure), DevOps, SRE, prompt frameworks. |
| **Chandrashekar** | Observability (logs, metrics, traces), monitoring, Datadog/Grafana/Prometheus, data analytics dashboards. |
| **All trainers** | Day-4 hands-on session together — each student gets the week's app running on their own laptop. |

---

## Weekly rhythm (applies to every week 1–24)

| Day | Duration | Trainer | Purpose |
|-----|----------|---------|---------|
| **Day 1** | 2–3 h | **Rajan** | **Demo + onboard.** Show the finished week-app. Run Cursor/Windsurf prompts live. Pull code to local. Walk through concept PPT. Upload all videos + docs + prompts + code to LMS/Git by EOD. |
| **Day 2** | 2 h | Theme trainer | Concept lecture #1 for the week's theme (frontend / backend / DB / cloud / etc.). |
| **Day 3** | 2 h | Theme trainer | Concept lecture #2 — deeper dive or adjacent concept. |
| **Day 4 — Part A** | 2 h | Theme trainer / Malikarjun / etc. | Concept lecture #3 OR database/data angle. |
| **Day 4 — Part B** | 3 h | **All trainers** | **Hands-on lab.** Every student runs / deploys / extends the app on their own laptop. Trainers walk around. |
| **Day 5** | 2 h | **Kranthi** | **Prompt frameworks** — how to ask Cursor/Windsurf to do this week's work well. Reusable templates. |
| **Day 6** | 2–3 h | Students (trainer-on-call) | **Revision session.** Students present one thing they learned + one confusion. Pop quiz. Optional homework review. |

**Total per week:** ~13–14 hours structured + 4–6 hours self-practice. Feasible alongside a day job.

---

## 24-week roadmap (theme table)

| Wk | Theme | Week-app / project | Lead concept owner |
|----|-------|---------------------|--------------------|
| 1 | **Fullstack sprint + Cloud deploy** | Doctor's Clinic (booking + WhatsApp reminders) — **containerized and deployed to GCP Cloud Run by end of week** | Rajan + Madhu + Kranthi |
| 2 | HTML & CSS deep | Restaurant landing page + menu | Madhu |
| 3 | Responsive & UX | Personal portfolio site | Madhu |
| 4 | JavaScript & DOM | Interactive quiz app | Madhu |
| 5 | React & components | Task manager (Kanban) | Madhu |
| 6 | Next.js & routing | Grocery store storefront | Madhu |
| 7 | APIs & async | Weather + News aggregator | Madhu + Rajan |
| 8 | Python & FastAPI | Blog platform (backend focus) | Madhu |
| 9 | SQL & schemas | Attendance & leave system | Malikarjun |
| 10 | Auth & RBAC | Multi-tenant todo SaaS | Rajan + Malikarjun |
| 11 | OAuth & IAM | Job portal (SSO, Google login) | Kranthi |
| 12 | NoSQL & realtime | Chat app (Firebase/Mongo + WebSockets) | Malikarjun |
| 13 | Docker | Containerize every prior app | Kranthi |
| 14 | Cloud basics (deep) | Re-architect the Week-1 GCP deploy: autoscaling tuning, VPC connectors, custom domains, Cloud Armor, multi-region. Introduce AWS equivalents. | Kranthi + Rajan |
| 15 | CI/CD | GitHub Actions → auto-deploy pipeline | Kranthi |
| 16 | Kubernetes | Run the chat app on K8s | Kranthi |
| 17 | System design I | URL shortener + caching | Kranthi |
| 18 | System design II | Rate limiter + message queues | Kranthi |
| 19 | Observability | Instrument the clinic app (logs/metrics/traces) | Chandrashekar |
| 20 | Data analytics | Clinic analytics dashboard | Chandrashekar + Malikarjun |
| 21 | LLM fundamentals | AI clinic assistant chatbot | Malikarjun |
| 22 | Agents & RAG | Multi-step AI agent (book appointments, summarize charts) | Malikarjun |
| 23 | **Capstone sprint I** | Students pick their own app; build with mentors | All |
| 24 | **Capstone sprint II + Demo Day + Interviews** | Finish + present + mock interviews | All |

---

## Progression philosophy

1. **Every week ships something runnable.** No week is "pure theory."
2. **Day 1 is always a wow moment.** Rajan runs a finished app before anyone opens a file.
3. **Prompts > typing.** Students learn to direct Cursor, not memorize syntax.
4. **Reuse the clinic app.** Many weeks extend it (auth in W10, cloud deploy in W14, observability in W19) — so students feel ownership.
5. **Add one new pillar per week.** Stack builds like Lego: UI → API → DB → Auth → Cloud → K8s → SRE → AI.
6. **Week 6 checkpoint, Week 12 mid-term, Week 18 pre-capstone.** Don't let anyone drift silently.
7. **Capstones are personal.** Week 23–24 lets students build what *they* want, with mentors.

---

## What goes to LMS / Git each week (Rajan's Day-1 EOD checklist)

- [ ] `week_XX_demo.mp4` — 30 s of the finished app running
- [ ] `week_XX_slides.pptx` — concept presentation
- [ ] `week_XX_prompts.md` — every Cursor/Windsurf prompt used, in order
- [ ] `week_XX_code/` — Git repo / branch of the week's code
- [ ] `week_XX_lab.md` — Day-4 hands-on lab instructions
- [ ] `week_XX_quiz.md` — Day-6 revision quiz
- [ ] `week_XX_cheatsheet.pdf` — 1-page concept cheat sheet
- [ ] Video recordings of all 6 days

### Week-1 additional deliverables (due to GCP extension)

- [ ] `Dockerfile` (backend) + `Dockerfile` (frontend) + `docker-compose.yml` — in repo root
- [ ] `cloudbuild.yaml` — single-file Cloud Build pipeline for both services
- [ ] `scripts/deploy_gcp.sh` — idempotent one-command deploy
- [ ] `scripts/bootstrap_secrets.sh` — Secret Manager seeding
- [ ] `docs/gcp_deploy_walkthrough.md` — student-facing version of the GCP lab
- [ ] Screenshot of each student's `gcloud run services list` showing 2 live services
- [ ] Each student's public Cloud Run URL, posted in the cohort Slack/Discord channel
- [ ] Proof of $5 billing alert (screenshot) per student

---

## Student outcomes by milestone

| After Week… | Student can… |
|-------------|--------------|
| 4 | Build a static, interactive website with Cursor |
| 8 | Build a frontend that talks to a real backend API |
| 12 | Build a multi-user app with login and roles |
| 16 | Deploy an app to AWS / GCP with CI/CD on Kubernetes |
| 20 | Debug production issues with logs + dashboards |
| 24 | Ship an AI-powered fullstack app, explain every layer, pass a mid-level interview |

---

## Reading order of the detailed files

- `11_weeks_01_12_detailed.md` — full day-by-day plan for Weeks 1–12 (foundations → cloud-ready)
- `12_weeks_13_24_detailed.md` — full day-by-day plan for Weeks 13–24 (cloud → AI → capstone)

Each week in those files follows the same template:
```
## Week NN — <theme> : "<week-app>"

Theme · Lead owner · Learning outcomes
Day 1 (Rajan, 2–3h) — ...
Day 2 (trainer, 2h) — ...
Day 3 (trainer, 2h) — ...
Day 4 Part A (trainer, 2h) — ...
Day 4 Part B (ALL, 3h, hands-on) — ...
Day 5 (Kranthi, 2h) — Prompt Frameworks
Day 6 (Students + on-call trainer, 2–3h) — Revision
LMS/Git deliverables by Day 1 EOD:
  - week_NN_demo.mp4
  - week_NN_slides.pptx
  - week_NN_prompts.md
  - week_NN_code/
  - week_NN_lab.md
  - week_NN_quiz.md
```
