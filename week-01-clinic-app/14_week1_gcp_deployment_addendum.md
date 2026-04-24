# Week 1 — GCP Deployment Addendum

> **Purpose:** Extend Week 1 so that after students watch the Clinic App built locally, they also watch it **containerized** and **deployed to Google Cloud Platform**. By Friday each student should be able to open a public `https://…run.app` URL and book a real appointment.

This addendum complements — doesn't replace — the existing Week 1 files. Use it alongside `01_week1_day_by_day_plan.md` and `03_cursor_prompts_live_demo.md`.

---

## 1. Why GCP Cloud Run (for Week 1)

| Need | Why Cloud Run wins for a Week-1 demo |
|------|--------------------------------------|
| Simple for beginners | `gcloud run deploy` → URL in 2 min |
| No cluster to manage | Serverless containers |
| Free tier | 2M requests / month free |
| HTTPS free | Auto-provisioned TLS |
| Scales to zero | No idle cost on weekends |
| Matches the "container mental model" we'll expand to K8s in Week 16 | |

Alternative mention only: **App Engine** (too opinionated), **GKE** (too advanced for W1), **Compute Engine** (too manual).

---

## 2. Target deployment architecture (Week 1 edition)

```
   Browser / Phone
        │
        │ HTTPS
        ▼
 ┌─────────────────────┐
 │  Cloud Run: frontend│  (Next.js container)
 └──────────┬──────────┘
            │ fetch()
            ▼
 ┌─────────────────────┐
 │  Cloud Run: backend │  (FastAPI container)
 └──┬──────┬───────────┘
    │      │
    │      └────► Secret Manager  (Twilio + JWT secrets)
    ▼
 ┌──────────────────────┐
 │  Cloud SQL: Postgres │  (managed DB)
 └──────────────────────┘

  Artifact Registry  ◄── Docker images pushed here
```

Four managed GCP services:
1. **Artifact Registry** — private Docker image registry
2. **Cloud Run (frontend)** — stateless container, public
3. **Cloud Run (backend)** — stateless container, public (can be restricted later)
4. **Cloud SQL (Postgres)** — managed DB (replaces SQLite for prod)
5. **Secret Manager** — Twilio creds + JWT secret

---

## 3. What changes vs the local build

| Layer | Local (Day 1–3) | Cloud (Day 4) |
|-------|------------------|----------------|
| DB | SQLite file | Cloud SQL Postgres |
| Secrets | `.env` file | Secret Manager |
| Hosting | `uvicorn` + `next dev` | Two Cloud Run services |
| HTTPS | no | yes, auto |
| WhatsApp | Twilio sandbox (same) | Twilio sandbox (same) |
| Scheduler | APScheduler in-process | **Cloud Scheduler** hitting a `/cron/run-reminders` endpoint |

> ⚠ Cloud Run scales to zero, so an **in-process** APScheduler won't fire when the container is asleep. Switch to **Cloud Scheduler** + a cron endpoint. This is also a beautiful teaching moment: *"Your scheduler can't live inside a serverless container. That's a tradeoff."*

---

## 4. Prerequisites the trainer needs (one-time, before class)

1. GCP account + billing enabled (free tier is fine; course-long budget < $10).
2. `gcloud` CLI installed + logged in: `gcloud auth login && gcloud auth configure-docker`
3. A GCP project: `gcloud projects create clinic-week1-<uniq> --set-as-default`
4. Enable APIs (one command):
   ```bash
   gcloud services enable \
     run.googleapis.com artifactregistry.googleapis.com sqladmin.googleapis.com \
     secretmanager.googleapis.com cloudscheduler.googleapis.com cloudbuild.googleapis.com
   ```
5. Create Artifact Registry repo:
   ```bash
   gcloud artifacts repositories create clinic --repository-format=docker \
     --location=asia-south1 --description="Week 1 clinic app"
   ```
6. Create Cloud SQL Postgres (smallest tier — free $ on trial):
   ```bash
   gcloud sql instances create clinic-db --database-version=POSTGRES_15 \
     --tier=db-f1-micro --region=asia-south1 --storage-size=10GB
   gcloud sql databases create clinic --instance=clinic-db
   gcloud sql users create clinic --instance=clinic-db --password=<set-a-password>
   ```
7. Put Twilio creds + JWT secret + DB URL into Secret Manager:
   ```bash
   printf "$TWILIO_ACCOUNT_SID" | gcloud secrets create TWILIO_ACCOUNT_SID --data-file=-
   printf "$TWILIO_AUTH_TOKEN"  | gcloud secrets create TWILIO_AUTH_TOKEN  --data-file=-
   printf "$TWILIO_WHATSAPP_FROM" | gcloud secrets create TWILIO_WHATSAPP_FROM --data-file=-
   printf "$SECRET_KEY" | gcloud secrets create SECRET_KEY --data-file=-
   printf "postgresql+psycopg://clinic:<pwd>@/clinic?host=/cloudsql/<project>:asia-south1:clinic-db" \
     | gcloud secrets create DATABASE_URL --data-file=-
   ```

---

## 5. Dockerfiles

### `backend/Dockerfile`
```dockerfile
FROM python:3.11-slim AS base
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1
WORKDIR /app

FROM base AS deps
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM deps AS runtime
COPY app ./app
# Cloud Run expects the container to listen on $PORT
ENV PORT=8080
EXPOSE 8080
CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port ${PORT}"]
```

### `frontend/Dockerfile` (Next.js standalone output)

Make sure `next.config.js` has `output: "standalone"`.

```dockerfile
# ---- deps
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json pnpm-lock.yaml* package-lock.json* yarn.lock* ./
RUN corepack enable && pnpm install --frozen-lockfile || npm ci

# ---- build
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ARG NEXT_PUBLIC_API_URL
ENV NEXT_PUBLIC_API_URL=$NEXT_PUBLIC_API_URL
RUN corepack enable && pnpm build || npm run build

# ---- runtime (slim)
FROM node:20-alpine AS runtime
WORKDIR /app
ENV NODE_ENV=production PORT=8080
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 8080
CMD ["node", "server.js"]
```

### `docker-compose.yml` (local dev, 1 command)
```yaml
services:
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: clinic
      POSTGRES_USER: clinic
      POSTGRES_PASSWORD: clinic
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  backend:
    build: ./backend
    environment:
      DATABASE_URL: postgresql+psycopg://clinic:clinic@db:5432/clinic
      SECRET_KEY: dev-secret
      TWILIO_ACCOUNT_SID: ${TWILIO_ACCOUNT_SID}
      TWILIO_AUTH_TOKEN: ${TWILIO_AUTH_TOKEN}
      TWILIO_WHATSAPP_FROM: ${TWILIO_WHATSAPP_FROM}
    ports: ["8000:8080"]
    depends_on: [db]

  frontend:
    build:
      context: ./frontend
      args:
        NEXT_PUBLIC_API_URL: http://localhost:8000/api
    ports: ["3000:8080"]
    depends_on: [backend]

volumes:
  pgdata:
```

One command to run the whole app locally:
```bash
docker compose up --build
```

Teaching moment: *"You just ran 3 services with 1 command. Welcome to containers."*

---

## 6. Code change — switch SQLite → Postgres

In `backend/app/db.py`:
```python
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from .settings import settings

engine = create_engine(settings.DATABASE_URL, pool_pre_ping=True)
SessionLocal = sessionmaker(bind=engine, autoflush=False)
```

Where `settings.DATABASE_URL` reads from env / Secret Manager (see §4).

Alembic migration to create tables (one time):
```bash
alembic revision --autogenerate -m "init"
alembic upgrade head
```

---

## 7. Scheduler change (Cloud Run friendly)

Remove APScheduler startup hook. Add a public-only-to-Cloud-Scheduler endpoint:

```python
# backend/app/routers/cron.py
@router.post("/cron/run-reminders")
def run_reminders(x_cloudscheduler: str = Header(None)):
    # simple guard — Cloud Scheduler sends this header
    if x_cloudscheduler != "true":
        raise HTTPException(403, "forbidden")
    return reminders.fire_due()
```

Create the Cloud Scheduler job (runs every 5 minutes):
```bash
gcloud scheduler jobs create http clinic-reminders \
  --schedule "*/5 * * * *" \
  --uri "https://<BACKEND_RUN_URL>/api/cron/run-reminders" \
  --http-method POST \
  --headers "X-CloudScheduler=true" \
  --location asia-south1
```

Teaching moment: *"In serverless, the scheduler lives outside your app."*

---

## 8. Build & deploy (live commands Rajan runs on Day 1)

Set once at the top of your shell:
```bash
export PROJECT_ID=$(gcloud config get-value project)
export REGION=asia-south1
export REPO=clinic
export BACKEND_IMG=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/backend:v1
export FRONTEND_IMG=$REGION-docker.pkg.dev/$PROJECT_ID/$REPO/frontend:v1
```

### 8.1 Build & push backend
```bash
cd backend
gcloud builds submit --tag $BACKEND_IMG .
```

### 8.2 Deploy backend to Cloud Run
```bash
gcloud run deploy clinic-backend \
  --image $BACKEND_IMG \
  --region $REGION \
  --platform managed \
  --allow-unauthenticated \
  --add-cloudsql-instances $PROJECT_ID:$REGION:clinic-db \
  --set-secrets "DATABASE_URL=DATABASE_URL:latest,SECRET_KEY=SECRET_KEY:latest,TWILIO_ACCOUNT_SID=TWILIO_ACCOUNT_SID:latest,TWILIO_AUTH_TOKEN=TWILIO_AUTH_TOKEN:latest,TWILIO_WHATSAPP_FROM=TWILIO_WHATSAPP_FROM:latest" \
  --memory 512Mi --cpu 1 --min-instances 0 --max-instances 3
```

Note the printed URL, e.g.:
```
Service URL: https://clinic-backend-abc123-el.a.run.app
```

Export it:
```bash
export BACKEND_URL=$(gcloud run services describe clinic-backend --region $REGION --format='value(status.url)')
```

### 8.3 Run migrations (one-off job)
```bash
gcloud run jobs create clinic-migrate \
  --image $BACKEND_IMG --region $REGION \
  --add-cloudsql-instances $PROJECT_ID:$REGION:clinic-db \
  --set-secrets "DATABASE_URL=DATABASE_URL:latest" \
  --command alembic --args "upgrade,head"
gcloud run jobs execute clinic-migrate --region $REGION --wait
```

### 8.4 Build & push frontend (pointing at the backend URL)
```bash
cd ../frontend
gcloud builds submit \
  --tag $FRONTEND_IMG \
  --substitutions=_API_URL="${BACKEND_URL}/api" \
  .
```

*(If using `gcloud builds` substitutions feels fiddly, bake `NEXT_PUBLIC_API_URL` as a Docker build-arg via `cloudbuild.yaml`.)*

### 8.5 Deploy frontend
```bash
gcloud run deploy clinic-frontend \
  --image $FRONTEND_IMG \
  --region $REGION \
  --platform managed \
  --allow-unauthenticated \
  --memory 256Mi --cpu 1 --min-instances 0 --max-instances 3
```

### 8.6 Smoke-test live
```bash
curl -s $(gcloud run services describe clinic-frontend --region $REGION --format='value(status.url)')
```
Then open the URL on your phone. Book. WhatsApp pings.

🎉 *This is the Day-1 "applause moment".*

---

## 9. `cloudbuild.yaml` (optional, recommended)

Replaces the manual `gcloud builds submit` for each service with one declarative file.

```yaml
# cloudbuild.yaml (repo root)
substitutions:
  _REGION: asia-south1
  _REPO: clinic
  _API_URL: "https://clinic-backend-xxx.a.run.app/api"

steps:
  # backend
  - name: gcr.io/cloud-builders/docker
    args: ['build','-t','${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/backend:$SHORT_SHA','./backend']
  - name: gcr.io/cloud-builders/docker
    args: ['push','${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/backend:$SHORT_SHA']

  # frontend
  - name: gcr.io/cloud-builders/docker
    args:
      - build
      - --build-arg
      - NEXT_PUBLIC_API_URL=${_API_URL}
      - -t
      - ${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/frontend:$SHORT_SHA
      - ./frontend
  - name: gcr.io/cloud-builders/docker
    args: ['push','${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/frontend:$SHORT_SHA']

  # deploy both
  - name: gcr.io/google.com/cloudsdktool/cloud-sdk
    entrypoint: gcloud
    args:
      - run
      - deploy
      - clinic-backend
      - --image=${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/backend:$SHORT_SHA
      - --region=${_REGION}
      - --allow-unauthenticated
      - --add-cloudsql-instances=$PROJECT_ID:${_REGION}:clinic-db
      - --set-secrets=DATABASE_URL=DATABASE_URL:latest,SECRET_KEY=SECRET_KEY:latest,TWILIO_ACCOUNT_SID=TWILIO_ACCOUNT_SID:latest,TWILIO_AUTH_TOKEN=TWILIO_AUTH_TOKEN:latest,TWILIO_WHATSAPP_FROM=TWILIO_WHATSAPP_FROM:latest
  - name: gcr.io/google.com/cloudsdktool/cloud-sdk
    entrypoint: gcloud
    args:
      - run
      - deploy
      - clinic-frontend
      - --image=${_REGION}-docker.pkg.dev/$PROJECT_ID/${_REPO}/frontend:$SHORT_SHA
      - --region=${_REGION}
      - --allow-unauthenticated

options:
  logging: CLOUD_LOGGING_ONLY
```

One-liner to run it:
```bash
gcloud builds submit --config cloudbuild.yaml .
```

---

## 10. Budget & safety

- Free tier: Cloud Run 2M req/mo, Cloud SQL `db-f1-micro` ~$9/mo.
- **Set a billing alert at $5, $10, $25.** GCP Console → Billing → Budgets & alerts.
- Stop everything at end of course:
  ```bash
  gcloud run services delete clinic-backend --region $REGION -q
  gcloud run services delete clinic-frontend --region $REGION -q
  gcloud sql instances delete clinic-db -q
  ```
- Never commit `.env` or service-account JSONs. Use Secret Manager.
- Service-account minimum permissions: `roles/run.invoker`, `roles/cloudsql.client`, `roles/secretmanager.secretAccessor`.

---

## 11. Updated Week-1 day plan (Docker + GCP baked in)

Replace the afternoon of Day 4 and the end of Day 1 in `01_week1_day_by_day_plan.md` with this:

| Day | Slot | Trainer | What changes |
|-----|------|---------|--------------|
| Day 1 | 0–2h | Rajan | Build Clinic App in Cursor (as before) |
| Day 1 | 2–3h | **Rajan + Kranthi** | **New: live-demo the deploy.** Dockerize, push to Artifact Registry, deploy both Cloud Run services. End with the public URL on the projector; ask the class to book on their phones. |
| Day 2 | | Madhu | Frontend concepts (as before) |
| Day 3 | | Madhu | Backend concepts (as before) |
| Day 4A | 0–2h | Malikarjun | DB concepts — but now use Postgres examples (not just SQLite). Add one slide "why managed DB in the cloud?". |
| Day 4B | 2–5h | **All + Kranthi** | **Hands-on: every student deploys their own copy to their own GCP project.** Use the Cursor prompts §H + §I below. |
| Day 5 | 0–2h | Kranthi | Prompt Frameworks — adds one reusable template: "Cloud Deployment Prompting" (see §12 below). |
| Day 6 | | Students | Revision — now includes "what broke during my deploy?" roundtable. |

Two trainer impacts:
- **Kranthi joins Day 1 (last hour)** for the live deploy.
- **Kranthi joins Day 4 Part B** to co-teach the class deploy.

---

## 12. New "Prompt Frameworks 101" Day-5 template (for Kranthi)

### The "Cloud Deployment Prompting" template

```
ROLE: senior cloud engineer
GOAL: take <app> from local laptop to a public URL on <cloud>
INPUTS:
  - language / framework: <Python FastAPI | Next.js | ...>
  - database: <Postgres | SQLite | none>
  - secrets needed: <list>
  - target service: <Cloud Run | App Engine | ECS | ...>
  - region: <asia-south1 | ...>
  - budget ceiling: <$ / month>
OUTPUT (in order):
  1. A multi-stage Dockerfile (explain each stage)
  2. A docker-compose.yml for local-identical-to-prod testing
  3. A deploy script (gcloud / terraform) — idempotent
  4. The exact IAM / service-account role bindings required
  5. A rollback command
  6. A $-cost estimate per month at 1 req/s
CONSTRAINTS:
  - no hardcoded secrets; use Secret Manager
  - Dockerfile final image < 300 MB
  - must work for someone who doesn't know the cloud yet
  - explain every command in a one-liner comment
```

Students paste this into Cursor with their app, get a working deploy script. Reuse for Week 14.

---

## 13. Day-4 hands-on lab script (what students literally do)

Print this as a 1-pager and hand out in class.

1. `gcloud auth login`
2. `gcloud projects create clinic-<your-name>-<uniq> --set-as-default`
3. Link billing (trainer demoes, students follow).
4. `gcloud services enable run.googleapis.com artifactregistry.googleapis.com sqladmin.googleapis.com secretmanager.googleapis.com cloudbuild.googleapis.com`
5. `gcloud artifacts repositories create clinic --repository-format=docker --location=asia-south1`
6. Create Cloud SQL (trainer provides small free-tier script).
7. Put secrets in Secret Manager (Twilio sandbox still OK).
8. `cd backend && gcloud builds submit --tag ...`
9. `gcloud run deploy clinic-backend ...`
10. `cd ../frontend && gcloud builds submit --tag ...`
11. `gcloud run deploy clinic-frontend ...`
12. Open the printed URL on your phone. Book. Enjoy WhatsApp ping.
13. `gcloud run services list` — see both services.
14. Set a $5 billing alert.
15. **Celebrate.**

---

## 14. Common failures the trainer must pre-empt

| Symptom | Cause | Fix |
|---------|-------|-----|
| `The user does not have permission to act as the service account` | missing `roles/iam.serviceAccountUser` | `gcloud projects add-iam-policy-binding $PROJECT_ID --member=user:$USER --role=roles/iam.serviceAccountUser` |
| Cloud SQL connection refused from Cloud Run | forgot `--add-cloudsql-instances` | add it, redeploy |
| `PERMISSION_DENIED: Secret Manager` | run SA missing `secretmanager.secretAccessor` | grant on the secret |
| CORS block in browser | backend forgot to whitelist the frontend Cloud Run URL | add to CORS origins, redeploy |
| Reminder never fires | scheduler isn't running in serverless | use Cloud Scheduler (§7) |
| Cloud Run times out at 60s | default request timeout | `--timeout 300` |
| Free-tier blown | a student left `--min-instances 1` | always `--min-instances 0` for class |

---

## 15. At end of Week 1, every student can show the trainer…

- [ ] A public `https://…run.app` URL of their Clinic App
- [ ] A WhatsApp confirmation message from an appointment they booked on prod
- [ ] `gcloud run services list` output showing 2 services
- [ ] A billing alert email (proof they set one)
- [ ] A 60-second voice-memo answering: *"What's the difference between a container image and a running container?"*
