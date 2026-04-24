# Weeks 13–24 — Detailed Day-by-Day Plan

> Second half of the bootcamp. Students already have a fullstack toolkit (Weeks 1–12). Now we take their apps to production, observe them, add AI, and interview-prep.
> Same 6-day rhythm as before. Day 1 is always Rajan; Day 5 is always Kranthi ("Prompt Frameworks"); Day 4 Part B is always all-trainers hands-on.

---

## Week 13 — Docker & Containers :: "Containerize Everything"

**Theme:** "Works on my machine" → "Works everywhere."
**Lead owner:** Kranthi
**Outcomes:** Student can write a Dockerfile, compose a multi-container app, push to a registry.

- **Day 1 — Rajan (2h):** Live-prompt Dockerfiles for the Clinic App (backend) and storefront (frontend) from Week 1 and 6. Add `docker-compose.yml`. One command: `docker compose up`.
- **Day 2 — Kranthi (2h):** Containers vs VMs (revisited), images vs containers, layers, build cache, multi-stage builds.
- **Day 3 — Kranthi (2h):** `docker-compose` for multi-service apps (API + Postgres + Redis + frontend), networks, volumes.
- **Day 4 A — Kranthi (2h):** Image hygiene — smallest base image (`python:3.11-slim` etc.), security scanning, registries (Docker Hub, ECR, GHCR).
- **Day 4 B — All (3h):** Every student dockerizes at least two of their past weekly apps and pushes to GHCR.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Containerization Prompting."** Give Cursor: language + package manager + ports + dependencies → get a production-ready multi-stage Dockerfile.
- **Day 6 — Students (2h):** Quiz: read 5 Dockerfiles; identify bugs & improvements.

---

## Week 14 — Cloud Basics :: "Deploy Clinic App to AWS/GCP"

**Theme:** Take the app off your laptop, put it on the internet.
**Lead owner:** Kranthi + Rajan
**Outcomes:** Student has a public URL for their clinic app.

- **Day 1 — Rajan (2h):** Live-deploy the Clinic App to a cloud (AWS ECS or GCP Cloud Run). Public URL. Students book appointments on *your* hosted version.
- **Day 2 — Kranthi (2h):** Cloud 101 — regions, AZs, compute (EC2/Lambda/Cloud Run), storage (S3/GCS), managed DB (RDS/Cloud SQL), networking (VPC).
- **Day 3 — Kranthi (2h):** Choosing where to run: VM vs container service vs serverless — cost, scale, complexity.
- **Day 4 A — Rajan (2h):** Domains + HTTPS — Route53/Cloud DNS, ACM/Let's Encrypt, Cloudflare in front.
- **Day 4 B — All (3h):** Every student deploys their **own** Clinic App to their own cloud account on a free tier. Walk-throughs by trainers.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Infra-as-Code Prompting."** Describe desired infra in English → Cursor produces Terraform / AWS CDK. Budget-aware prompts.
- **Day 6 — Students (2h):** Cloud cost audit — each student estimates and shares their monthly bill.

---

## Week 15 — CI/CD :: "GitHub Actions Auto-Deploy Pipeline"

**Theme:** Robots that test and ship your code.
**Lead owner:** Kranthi
**Outcomes:** Student has a green CI pipeline that auto-deploys on merge to `main`.

- **Day 1 — Rajan (2h):** Prompt a GitHub Actions workflow for the Clinic App: lint → test → build → Docker push → deploy to cloud. Push a trivial change; watch it ship.
- **Day 2 — Kranthi (2h):** Git deep — branches, merge vs rebase, PRs, code review etiquette, squash vs merge commits.
- **Day 3 — Kranthi (2h):** CI concepts — stages, parallel jobs, caching, secrets in CI. CircleCI / GitLab CI / Jenkins briefly compared.
- **Day 4 A — Kranthi (2h):** CD concepts — environments (dev/stage/prod), deployment strategies (blue-green, canary, rolling), rollbacks, feature flags.
- **Day 4 B — All (3h):** Students wire GH Actions into their cloud deployment. Must include: PR preview deploy, auto-revert on failed healthcheck.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Pipeline Prompting."** Describe stages + triggers + artifacts in English → Cursor generates the YAML. Always include cache, lint, typecheck, test, build, deploy.
- **Day 6 — Students (2h):** Break-a-pipeline game — each student plants a bug; another must find it from CI logs alone.

---

## Week 16 — Kubernetes :: "Run the Chat App on K8s"

**Theme:** Orchestrating many containers.
**Lead owner:** Kranthi
**Outcomes:** Student can deploy a multi-service app to K8s, scale it, read logs.

- **Day 1 — Rajan (2h):** Prompt manifests (Deployment, Service, Ingress, ConfigMap, Secret, HPA) for the chat app (W12). Deploy to a managed K8s (EKS/GKE/AKS) or local kind/minikube.
- **Day 2 — Kranthi (2h):** K8s building blocks — pod, deployment, service, ingress, namespace. The kubelet-control-plane mental model.
- **Day 3 — Kranthi (2h):** Scaling (HPA/VPA/cluster autoscaler), rolling updates, readiness/liveness probes, PDBs.
- **Day 4 A — Kranthi (2h):** ConfigMaps vs Secrets, RBAC in K8s, service accounts, ServiceMesh (Istio/Linkerd) in one slide.
- **Day 4 B — All (3h):** Students deploy the chat app to their cluster, load-test it with `k6`, watch HPA kick in.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Manifest Prompting."** "Give me a minimal, safe, production-leaning K8s manifest set for [app] with [N] replicas, [these probes], [this resource ask]. Explain each field."
- **Day 6 — Students (2h):** "What breaks first?" group exercise — simulate a failing pod / a node death / a bad deploy; watch recovery.

---

## Week 17 — System Design I :: "URL Shortener + Caching"

**Theme:** Think about scale before you code.
**Lead owner:** Kranthi
**Outcomes:** Student can whiteboard a URL shortener handling 10k req/sec.

- **Day 1 — Rajan (2h):** Prompt a URL shortener end-to-end (Next.js + FastAPI + Postgres + Redis cache). Show cache hit vs miss in logs.
- **Day 2 — Kranthi (2h):** System design fundamentals — scalability (vertical/horizontal), availability, latency, throughput, consistency. Back-of-the-envelope math.
- **Day 3 — Kranthi (2h):** Caching — cache-aside, read-through, write-through, TTLs, cache invalidation (the hard problem). Redis patterns.
- **Day 4 A — Kranthi (2h):** Load balancing — L4 vs L7, round-robin vs least-connections, sticky sessions, health checks.
- **Day 4 B — All (3h):** Load-test the URL shortener with `k6` — measure p50/p95/p99. Tune cache, measure again.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Design-doc Prompting."** Use a template: problem → functional req → non-functional req → back-of-envelope → API → schema → architecture → risks. Fill it with Cursor's help.
- **Day 6 — Students (2h):** Whiteboard challenge — design a Paste-bin or an Instagram-Stories-lite in 30 min.

---

## Week 18 — System Design II :: "Rate Limiter + Queues"

**Theme:** Backpressure, fairness, and async workflows.
**Lead owner:** Kranthi
**Outcomes:** Student can add rate limiting and offload long work to workers.

- **Day 1 — Rajan (2h):** Prompt a rate-limited job-processing service: accept jobs via API → push to Redis queue → workers process → notify via WebSocket.
- **Day 2 — Kranthi (2h):** Rate limiting algorithms — fixed window, sliding window, token bucket, leaky bucket. Where to enforce (edge/API/DB).
- **Day 3 — Kranthi (2h):** Message queues — Kafka, SQS, RabbitMQ, Redis Streams. At-least-once vs exactly-once. Dead-letter queues.
- **Day 4 A — Kranthi (2h):** Background workers — Celery (Python), BullMQ (Node), Sidekiq (Ruby). Idempotency, retries, exponential backoff.
- **Day 4 B — All (3h):** Students add a rate limiter to their job portal (W11) — 10 applications/min per IP. Add an email queue (mock).
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Pre-mortem Prompting."** "Before implementing this feature, list 10 ways it could fail at 100× traffic. Propose mitigations. Then implement."
- **Day 6 — Students (2h):** **Pre-capstone checkpoint.** Panel of trainers reviews each student's progress; assigns capstone mentor.

---

## Week 19 — Observability :: "Instrument the Clinic App"

**Theme:** When prod burns, you need to know why.
**Lead owner:** Chandrashekar
**Outcomes:** Student can add structured logs, metrics, and traces, and read a dashboard.

- **Day 1 — Rajan (2h):** Prompt full observability instrumentation for the Clinic App: structured JSON logs (Loguru/Winston), Prometheus metrics, OpenTelemetry traces. Dashboard in Grafana.
- **Day 2 — Chandrashekar (2h):** The three pillars — logs, metrics, traces. When each answers a different question.
- **Day 3 — Chandrashekar (2h):** Metrics deep — counters, gauges, histograms, SLIs/SLOs/SLAs, RED method, USE method, golden signals.
- **Day 4 A — Chandrashekar (2h):** Alerting & on-call — Alertmanager / PagerDuty, alert fatigue, runbooks, incident post-mortems (blameless).
- **Day 4 B — All (3h):** Students instrument their own W14 deployment; trigger a fake outage (e.g. kill a DB); walk the dashboard to diagnose.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Observability-first Prompting."** For every new endpoint, ask Cursor to add: structured log, metric, trace span, test assertion.
- **Day 6 — Students (2h):** "Debug-the-dashboard" — Chandrashekar projects a failing Grafana; teams race to identify root cause.

---

## Week 20 — Data Analytics :: "Clinic Analytics Dashboard"

**Theme:** Turn operational data into decisions.
**Lead owner:** Chandrashekar + Malikarjun
**Outcomes:** Student can build a dashboard that answers real business questions.

- **Day 1 — Rajan (2h):** Prompt a clinic analytics dashboard: DAU/MAU, no-show rate, peak hours, patient retention cohorts. Frontend with charts, backend with analytical queries.
- **Day 2 — Malikarjun (2h):** OLTP vs OLAP, data warehouses (Snowflake, BigQuery, Redshift), ETL vs ELT, dbt basics.
- **Day 3 — Chandrashekar (2h):** Dashboards & BI — Metabase/Superset/Looker. What makes a dashboard actionable vs decorative.
- **Day 4 A — Malikarjun (2h):** Basic statistics for product — averages, medians, percentiles, funnels, cohorts, A/B testing intuition.
- **Day 4 B — All (3h):** Students build a dashboard for their own app (portfolio pageviews, quiz completion rate, etc.).
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Question-first Prompting."** Write the business question in English → Cursor writes the SQL → Cursor writes the chart.
- **Day 6 — Students (2h):** Each student presents one insight from their dashboard in 2 minutes.

---

## Week 21 — LLM Fundamentals :: "AI Clinic Assistant Chatbot"

**Theme:** Add an LLM to a real app.
**Lead owner:** Malikarjun
**Outcomes:** Student can integrate an LLM safely into their app and understand its limits.

- **Day 1 — Rajan (2h):** Prompt an AI chatbot inside the Clinic App: patients can ask "when is my next appointment?", "do I need to fast?", "how do I reschedule?". Uses OpenAI/Anthropic API + tool-calling.
- **Day 2 — Malikarjun (2h):** LLM 101 — tokens, context window, temperature, top-p, embeddings (intuition only). Prompt engineering vs fine-tuning vs RAG.
- **Day 3 — Malikarjun (2h):** RAG — retrieval-augmented generation. Vector DBs (pgvector, Pinecone, Weaviate). Chunking, embedding, similarity search.
- **Day 4 A — Malikarjun (2h):** Safety & evaluation — hallucinations, prompt injection, PII redaction, eval frameworks, red-teaming.
- **Day 4 B — All (3h):** Students embed their own Markdown notes into pgvector and build a Q&A bot over them.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "System-prompt Engineering."** Structure: identity → capabilities → constraints → refusal rules → output format → examples. Use it for the clinic bot.
- **Day 6 — Students (2h):** "Jailbreak your classmate's bot" — safely find failure modes, share, harden.

---

## Week 22 — AI Agents & Tools :: "Multi-step Clinic Agent"

**Theme:** LLM as planner, tools as hands.
**Lead owner:** Malikarjun
**Outcomes:** Student builds an agent that can browse, plan, and call tools across steps.

- **Day 1 — Rajan (2h):** Prompt an agent for the clinic: "Reschedule my 3pm appointment to tomorrow morning, send me a confirmation, and summarize my last three visits." Uses function calling / tool use.
- **Day 2 — Malikarjun (2h):** Agent patterns — ReAct, Plan-Execute, Reflexion. When each is appropriate. Hallucination of tool calls.
- **Day 3 — Malikarjun (2h):** Tools — function calling, MCP, JSON-schema validation, idempotent tool design. Human-in-the-loop gates.
- **Day 4 A — Malikarjun (2h):** Memory — short-term (in-context), long-term (vector + episodic), scratchpad. Agent evaluation.
- **Day 4 B — All (3h):** Students design one custom tool and wire it to their W21 bot, turning it into a 2-step agent.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Agent-loop Prompting."** Template: goal → available tools → stop conditions → format for each turn → reflection step.
- **Day 6 — Students (2h):** Agent demo day — each student's agent does one real task. Judge for reliability, not flashiness.

---

## Week 23 — Capstone Sprint I

**Theme:** Pick your own app. Build it for real.
**Lead owner:** All trainers (each student picks a mentor)
**Outcomes:** Capstone MVP is deployed, observable, and demo-able.

- **Day 1 — Rajan (2h):** Capstone kickoff. Each student presents a 1-page spec (problem, users, features, stack, risks). Get trainer feedback. Assign mentor.
- **Day 2 — Mentor 1:1 (2h):** Mentor + student work session. Scope, schema, prompts, milestones for the week.
- **Day 3 — Mentor 1:1 (2h):** Build session. Ship the MVP backend + frontend skeleton.
- **Day 4 A — Mentor 1:1 (2h):** Integrate the "new pillar" of the student's choice (auth, payments, AI, realtime, etc.).
- **Day 4 B — All (3h):** Open studio — trainers rotate between students. Pair programming.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Capstone Prompt Library."** Students assemble their personal reusable prompt pack for their capstone (scaffold, feature, test, deploy, polish).
- **Day 6 — Students (2h):** Peer demo rehearsal. Feedback round. Identify the one thing each student must fix before Week 24 demo day.

---

## Week 24 — Capstone Sprint II + Demo Day + Interview Prep

**Theme:** Land the plane.
**Lead owner:** All trainers
**Outcomes:** Student ships, presents, and is interview-ready.

- **Day 1 — Rajan (2h):** Deploy-or-perish day. Every capstone app goes live (cloud URL). Observability + CI/CD wired. Friction-log review.
- **Day 2 — Chandrashekar (2h):** Resumes & portfolios — how to talk about what you built. One-page project README template. GitHub profile polish.
- **Day 3 — Kranthi (2h):** Interview prep I — system design interview structure. Mock: URL shortener, chat app, booking system. 45-min timed.
- **Day 4 A — Malikarjun (2h):** Interview prep II — DSA 101 for bootcamp grads. Focus on reading code + explaining tradeoffs, not LeetCode grind.
- **Day 4 B — All (3h):** Mock behavioral interviews — STAR format, telling the capstone story in 2 min.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "AI-assisted Interview Prep."** Use Cursor/Claude to rehearse — paste a JD → get likely questions → answer → get feedback.
- **Day 6 — ALL + Students (3h):** **Demo Day.** Public showcase. Each student: 5-min demo + 3-min Q&A. Industry guests invited. Certificates.

---

## Week-by-week Day-1 deliverables (trainer quick reference)

Rajan must push these to LMS + Git by **Day-1 EOD every week**:

```
week_NN_demo.mp4        # 30-90s finished-app video
week_NN_slides.pptx     # concept deck for the week
week_NN_prompts.md      # all Cursor/Windsurf prompts used on Day 1, in order
week_NN_code/           # full code repo or branch
week_NN_lab.md          # Day-4 Part B hands-on lab instructions
week_NN_quiz.md         # Day-6 revision quiz
week_NN_cheatsheet.pdf  # 1-page concept cheat sheet
recordings/             # video recordings of all 6 days
```

This discipline is how you scale training to 100 students without 100 trainer hours.
