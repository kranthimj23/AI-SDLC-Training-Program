# AI-SDLC Training Program

A 24-week fullstack bootcamp for freshers and career-switchers (DevOps, doctors, QA, analysts, PMs). No prior coding background required. Each week ships a runnable app built live in Cursor/Windsurf.

## Trainer roster

| Trainer | Scope |
|---------|-------|
| **Rajan** | Lead. Writes prompts, generates code, onboards apps locally and to the cloud. Runs every Day-1 live demo. |
| **Madhu** | Frontend (HTML, CSS, JS, React, Next.js, UX, accessibility). |
| **Malikarjun** | Databases (SQL + NoSQL), data analytics, LLM fundamentals, math for ML, AI agents, RAG. |
| **Kranthi** | System design, Kubernetes, cloud (GCP/AWS/Azure), DevOps, SRE. Owns every Day-5 "Prompt Frameworks" session. |
| **Chandrashekar** | Observability, monitoring, data analytics dashboards. |

## Weekly rhythm

| Day | Duration | Trainer | Purpose |
|-----|----------|---------|---------|
| Day 1 | 2–3 h | Rajan | Live-prompt the week's app, push to Git/LMS, walk through concept deck |
| Day 2 | 2 h | Theme trainer | Concept lecture #1 |
| Day 3 | 2 h | Theme trainer | Concept lecture #2 |
| Day 4 A | 2 h | Theme trainer | Concept lecture #3 / data angle |
| Day 4 B | 3 h | All trainers | Hands-on lab — every student runs the app |
| Day 5 | 2 h | Kranthi | Prompt Frameworks |
| Day 6 | 2–3 h | Students (trainer on-call) | Revision, quiz, show-and-tell |

## Repository layout

```
week-01-clinic-app/            # Doctor's Clinic App + GCP Cloud Run deploy
  00_README.md                 # Start here
  01_week1_day_by_day_plan.md
  02_clinic_app_implementation_plan.md
  03_cursor_prompts_live_demo.md
  04_core_concepts_presentation.md
  ...
  14_week1_gcp_deployment_addendum.md
  WeekOne_DoctorClinic_Deck.pptx

docs/                          # Shared program-level docs
  00_24_week_master_schedule.md
  01_weeks_01_12_detailed.md
  02_weeks_13_24_detailed.md
  03_trainer_assignment_matrix.md
```

## 24-week roadmap (overview)

| Wk | Theme | Week-app | Lead |
|----|-------|----------|------|
| 1  | Fullstack sprint + Cloud deploy | Doctor's Clinic on GCP | Rajan + Madhu + Kranthi |
| 2  | HTML & CSS | Restaurant landing page | Madhu |
| 3  | Responsive & UX | Portfolio site | Madhu |
| 4  | JavaScript & DOM | Quiz app | Madhu |
| 5  | React & components | Kanban | Madhu |
| 6  | Next.js & routing | Grocery storefront | Madhu |
| 7  | APIs & async | Weather + News aggregator | Madhu + Rajan |
| 8  | Python FastAPI | Blog backend | Madhu |
| 9  | SQL & schemas | Attendance system | Malikarjun |
| 10 | Auth & RBAC | Multi-tenant Todo SaaS | Rajan + Malikarjun |
| 11 | OAuth & IAM | Job portal | Kranthi |
| 12 | NoSQL & realtime | Chat app | Malikarjun |
| 13 | Docker | Containerize everything | Kranthi |
| 14 | Cloud (deep) | Re-architect Week-1 deploy, autoscaling, VPC, Cloud Armor | Kranthi + Rajan |
| 15 | CI/CD | GitHub Actions auto-deploy | Kranthi |
| 16 | Kubernetes | Chat app on K8s | Kranthi |
| 17 | System design I | URL shortener + caching | Kranthi |
| 18 | System design II | Rate limiter + queues | Kranthi |
| 19 | Observability | Instrument Clinic App | Chandrashekar |
| 20 | Data analytics | Clinic analytics dashboard | Chandrashekar + Malikarjun |
| 21 | LLM fundamentals | AI clinic assistant | Malikarjun |
| 22 | Agents & RAG | Multi-step AI agent | Malikarjun |
| 23 | Capstone sprint I | Student-pick app | All |
| 24 | Capstone sprint II + Demo Day | Finish + present + interviews | All |

See [`docs/00_24_week_master_schedule.md`](docs/00_24_week_master_schedule.md) for the full plan.

## Getting started as a trainer

1. Read [`week-01-clinic-app/00_README.md`](week-01-clinic-app/00_README.md).
2. Open the Day-by-Day plan: [`week-01-clinic-app/01_week1_day_by_day_plan.md`](week-01-clinic-app/01_week1_day_by_day_plan.md).
3. Block 3 hours this weekend and dry-run the prompts in [`week-01-clinic-app/03_cursor_prompts_live_demo.md`](week-01-clinic-app/03_cursor_prompts_live_demo.md).
4. For the GCP deploy, follow [`week-01-clinic-app/14_week1_gcp_deployment_addendum.md`](week-01-clinic-app/14_week1_gcp_deployment_addendum.md).
5. Trainer checklists are in [`week-01-clinic-app/08_trainer_checklist.md`](week-01-clinic-app/08_trainer_checklist.md).
