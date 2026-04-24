# Cursor Prompts — Live Demo Script

**How to use this file:**
This is your teleprompter. Open Cursor on the projector, keep this file on your second monitor, and paste these prompts **in order**. Narrate each prompt *before* you paste it — that's the teaching. The code generation is the reward.

> **Pro tip:** Before every prompt, ask the class: *"What do you think this prompt will do?"* → 10 seconds of silence → paste. When Cursor produces something close to the guess, they feel like wizards.

All prompts assume **Cursor Composer / Agent mode** with access to the full repo.

---

## §0 — Bootstrap (do this before class on your laptop; repeat live only briefly)

Show once, don't labor it:

```bash
mkdir clinic-app && cd clinic-app
# Frontend
npx create-next-app@latest frontend --ts --tailwind --app --eslint --src-dir=false --import-alias "@/*"
# Backend
mkdir backend && cd backend && python -m venv .venv && source .venv/bin/activate
pip install fastapi uvicorn[standard] sqlalchemy alembic "python-jose[cryptography]" "passlib[bcrypt]" twilio apscheduler pydantic-settings python-multipart
pip freeze > requirements.txt
```

Commit empty repo. **Now open Cursor.**

---

## §A — Frontend Day 1 (UI skeleton, no backend yet)

### §A1 — Landing page
> *Say:* "We want a friendly homepage for Dr. Rao's clinic. Big hero, a Book button, and a short about section."

**Prompt:**
```
In frontend/app/page.tsx, build a clean landing page for a single-doctor clinic called "Sunrise Clinic — Dr. Meera Rao, General Physician". Include:
- A hero section with the doctor's name, specialty, and a big primary "Book Appointment" button that links to /book
- An "About the doctor" section (3 short paragraphs, use placeholder text)
- A "Clinic hours" section (Mon–Sat 9–1 and 5–8, Sun closed)
- Footer with phone and address placeholder
Use Tailwind, make it mobile-friendly, use a calm blue/white palette. No backend calls yet.
```

### §A2 — Shared layout and header
**Prompt:**
```
Create a shared header component in frontend/components/Header.tsx with the clinic name on the left and links "Home", "Book", "Login" on the right. Use it in frontend/app/layout.tsx so it shows on every page. Style with Tailwind.
```

### §A3 — Booking page UI (no real slots yet)
**Prompt:**
```
Create frontend/app/book/page.tsx with a multi-step booking form:
Step 1: date picker (use a simple <input type="date">)
Step 2: time slot grid — for now show HARDCODED slots every 30 min from 9:00 to 12:30 and 17:00 to 19:30
Step 3: a form for full name, phone (E.164 format), and reason for visit
Step 4: confirmation screen
Keep state in a single useState. Use Tailwind. Validate phone starts with + and has at least 10 digits.
On submit, log the payload to console for now.
```

### §A4 — Success page
**Prompt:**
```
Create frontend/app/book/success/page.tsx that shows a big green check, "Appointment booked!" and "We've sent a WhatsApp confirmation to your phone. See you soon." with a link back to Home.
```

### §A5 — Install shadcn/ui for polish (optional, time-permitting)
**Prompt:**
```
Set up shadcn/ui in the frontend project and refactor the Book Appointment button and the booking form to use shadcn Button, Input, and Card components.
```

### §A6 — Patients page (hardcoded, no backend yet)
**Prompt:**
```
Create frontend/app/patients/page.tsx with a table of 8 hardcoded dummy patients (name, phone, last visit, action column with a "View" button). Add a search input at the top that filters the table client-side by name or phone. Use Tailwind.
```

### §A7 — Patient detail page (hardcoded)
**Prompt:**
```
Create frontend/app/patients/[id]/page.tsx showing a single hardcoded patient's profile (name, phone, DOB, gender), a list of past visits (3 fake entries), and a textarea + "Add note" button. Clicking the button just console.logs for now.
```

### §A8 — Dashboard (today's schedule, hardcoded)
**Prompt:**
```
Create frontend/app/dashboard/page.tsx showing today's schedule as a grid of appointment cards. Each card shows time, patient name, reason, status badge, and 3 buttons: "Arrived", "Completed", "No-show". Clicking buttons just updates local state for now. Use hardcoded data for 6 appointments.
```

**End of Day 1 live build.**

---

## §B — Backend Day 2 (FastAPI + DB)

### §B1 — Bootstrap FastAPI app
**Prompt:**
```
In backend/app/main.py, create a FastAPI app with CORS enabled for http://localhost:3000, a GET /health that returns {"ok": true}, and include an empty APIRouter for appointments, patients, slots, auth, admin. Wire them all under /api. Also add a /docs line comment.
```

### §B2 — DB and models
**Prompt:**
```
Create backend/app/db.py with SQLAlchemy engine + SessionLocal pointing to sqlite:///./clinic.db.
Create backend/app/models.py with SQLAlchemy models for: User (id, email unique, password_hash, full_name, role), Patient (id, full_name, phone, dob, gender, notes), Slot (id, start_time, end_time, is_blocked), Appointment (id, patient_id FK, slot_id FK, reason, status, reminder_sent default False, created_at), VisitNote (id, appointment_id FK, author_user_id FK, body, created_at).
Add Base.metadata.create_all(engine) call in main.py startup for dev.
```

### §B3 — Pydantic schemas
**Prompt:**
```
Create backend/app/schemas.py with Pydantic v2 models:
- PatientCreate, PatientOut
- SlotOut
- AppointmentCreate (patient_full_name, patient_phone, slot_id, reason), AppointmentOut
- UserRegister, UserLogin, UserOut, Token
- VisitNoteCreate, VisitNoteOut
Use field validation: phone must start with +, email must be valid.
```

### §B4 — Slots router
**Prompt:**
```
In backend/app/routers/slots.py, add GET /slots?date=YYYY-MM-DD that returns all non-blocked, not-yet-booked slots for that date, sorted by start_time. Include a POST /admin/slots/bulk that takes a date range and generates 30-min slots during clinic hours (Mon-Sat 9-13 and 17-20). Skip existing.
```

### §B5 — Appointments router
**Prompt:**
```
In backend/app/routers/appointments.py:
- POST /appointments: public endpoint. Accept AppointmentCreate, find-or-create Patient by phone, ensure slot is free, create Appointment with status 'booked'. After commit, call whatsapp.send_confirmation(patient, appointment, slot).
- GET /appointments?date=YYYY-MM-DD: requires logged-in staff. Return today's appointments with patient and slot joined.
- PATCH /appointments/{id}: requires logged-in staff. Update status to one of arrived/completed/no_show/cancelled.
Use transactions and return clear 400/409 on conflicts.
```

### §B6 — Patients router
**Prompt:**
```
In backend/app/routers/patients.py:
- GET /patients: doctor only. List with optional ?q= search on name or phone.
- GET /patients/{id}: doctor only. Return patient + list of their appointments + list of visit notes.
- POST /patients/{id}/notes: doctor only. Create VisitNote tied to latest completed appointment.
```

**Test it live at http://localhost:8000/docs — audible gasp guaranteed.**

---

## §C — Connect Frontend to Backend Day 2 afternoon

### §C1 — fetch wrapper
**Prompt:**
```
Create frontend/lib/api.ts with a typed apiFetch() helper that reads NEXT_PUBLIC_API_URL from env (default http://localhost:8000/api), adds Content-Type application/json, and throws on non-2xx with the JSON error message. Export typed helpers getSlots(date), bookAppointment(payload), listAppointments(date), updateAppointmentStatus(id, status), listPatients(q), getPatient(id), addPatientNote(id, body).
```

### §C2 — Real slots in booking page
**Prompt:**
```
Update frontend/app/book/page.tsx: when the date changes, call getSlots(date) from api.ts and render the returned slots instead of the hardcoded ones. Disable slots that are already booked. Show a loading spinner while fetching.
```

### §C3 — Real submission
**Prompt:**
```
In frontend/app/book/page.tsx, on final submit call bookAppointment() and on success router.push('/book/success?id=' + returned id). On error show a toast.
```

### §C4 — Dashboard from API
**Prompt:**
```
Update frontend/app/dashboard/page.tsx to fetch today's appointments from listAppointments('today') on mount. Wire the Arrived / Completed / No-show buttons to call updateAppointmentStatus(). Show a loading skeleton while fetching.
```

---

## §D — Auth & RBAC Day 3

### §D1 — Password hashing + JWT helpers
**Prompt:**
```
Create backend/app/auth.py with:
- hash_password(plain) and verify_password(plain, hash) using passlib bcrypt
- create_access_token(data: dict, expires_minutes=60) using python-jose HS256
- decode_access_token(token) that raises on invalid/expired
Store SECRET_KEY in a settings class backed by pydantic-settings reading from .env.
```

### §D2 — Deps: current user and role gate
**Prompt:**
```
Create backend/app/deps.py:
- get_db(): yields a SQLAlchemy session
- get_current_user(token = Depends(oauth2_scheme), db = Depends(get_db)) -> User: decode JWT, load user, 401 on failure
- require_role(*allowed): returns a dep that 403s if current_user.role not in allowed
Wire OAuth2PasswordBearer with tokenUrl="/api/auth/login".
```

### §D3 — Auth router
**Prompt:**
```
In backend/app/routers/auth.py:
- POST /auth/register: dev-only, create user with hashed password (validate role in {doctor, receptionist, admin})
- POST /auth/login: accept OAuth2PasswordRequestForm, verify password, return {access_token, token_type: bearer}
- GET /me: return current user
Seed a default doctor account on startup if no users exist (email: doctor@clinic.local / password: drRao@123).
```

### §D4 — Protect endpoints
**Prompt:**
```
Add Depends(require_role('doctor','admin')) to GET /patients and POST /patients/{id}/notes. Add require_role('doctor','receptionist','admin') to GET /appointments and PATCH /appointments/{id}. Keep POST /appointments public. Keep /admin/slots/bulk admin-only.
```

### §D5 — Frontend login + auth context
**Prompt:**
```
Create frontend/app/login/page.tsx with email/password form. On success, store token in localStorage and redirect to /dashboard.
Update frontend/lib/api.ts to read token from localStorage and send Authorization: Bearer on every call (except /auth/login and /appointments POST).
Create a simple AuthContext in frontend/lib/auth.tsx that exposes {user, login(), logout()} and fetches /me on mount if a token exists.
Wrap the app layout with AuthProvider, and make /dashboard and /patients redirect to /login if not authenticated.
Add a "Logout" link in the header that appears when logged in.
```

---

## §E — Scheduler + WhatsApp Day 4

### §E1 — WhatsApp wrapper
**Prompt:**
```
Create backend/app/whatsapp.py:
- Read TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_WHATSAPP_FROM from settings.
- send_whatsapp(to_phone_e164: str, body: str) -> bool using Twilio REST client. Log and swallow errors so app never crashes on a failed send.
- send_confirmation(patient, appointment, slot): nice template including date/time in Asia/Kolkata.
- send_reminder(patient, appointment, slot): 1-hour-before template.
```

### §E2 — APScheduler setup
**Prompt:**
```
Create backend/app/scheduler.py:
- Build a BackgroundScheduler from apscheduler.
- Job 1: every 5 minutes, find Appointments with status='booked' AND reminder_sent=False AND slot.start_time between now+55m and now+65m. For each, send_reminder and mark reminder_sent=True.
- Job 2: daily at 00:05, generate tomorrow's slots via the same logic as /admin/slots/bulk.
Expose start_scheduler(app) and call it from main.py startup event. Stop it on shutdown.
```

### §E3 — Hook confirmation into the booking flow
**Prompt:**
```
In routers/appointments.py POST /appointments, after db.commit(), call whatsapp.send_confirmation in a BackgroundTasks so the HTTP response is not blocked.
```

### §E4 — Env var scaffolding
**Prompt:**
```
Create backend/.env.example with placeholders for DATABASE_URL, SECRET_KEY, TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_WHATSAPP_FROM, CLINIC_TIMEZONE (default Asia/Kolkata). Make the Settings class load from .env.
```

### §E5 — Manual test endpoint (teaching aid)
**Prompt:**
```
Add a protected POST /admin/test-whatsapp?phone=+91... endpoint that sends "Hello from Sunrise Clinic 👋" so students can see their own phones ping in class.
```

### §E6 — Cron-simulator dev helper (optional, fun)
**Prompt:**
```
Add a dev-only POST /admin/run-reminders-now that triggers the reminder job immediately, so we can demo in class without waiting for 5 minutes.
```

---

## §F — Polish Day 4 afternoon

### §F1 — Admin slot management UI
**Prompt:**
```
Create frontend/app/admin/slots/page.tsx: a date-range picker and a "Generate slots" button calling POST /admin/slots/bulk. Below, a list of the next 7 days' slots with a "Block" toggle per slot.
```

### §F2 — Patient history view
**Prompt:**
```
Update frontend/app/patients/[id]/page.tsx to fetch getPatient(id) on mount and render the real profile, appointment history, and notes. Add-note button calls addPatientNote().
```

### §F3 — Status badges and empty states
**Prompt:**
```
Style appointment status badges: booked=blue, arrived=yellow, completed=green, no_show=red, cancelled=gray. Add empty-state illustrations or simple text for empty lists on /patients, /dashboard, and /admin/slots.
```

---

## §G — Friday polish (time-permitting)

### §G1 — Seed data
**Prompt:**
```
Create a backend/seed.py script that inserts a doctor, a receptionist, 5 patients, this week's slots, and 4 appointments for today in various statuses. Make it idempotent. Add a README section "Reset demo: python seed.py --reset".
```

### §G2 — README
**Prompt:**
```
Write a top-level README.md with: project description, architecture diagram (ASCII), prerequisites, setup steps for backend and frontend, env vars, how to run, default credentials, how to use Twilio sandbox, and a troubleshooting section.
```

### §G3 — .gitignore and simple CI
**Prompt:**
```
Add .gitignore for node_modules, .next, .venv, __pycache__, clinic.db, .env.
Add .github/workflows/ci.yml that on push runs `pnpm build` on frontend and `python -m compileall backend/app` plus a pytest placeholder.
```

---

## §H — Dockerize for cloud (Day 1 afternoon, Kranthi co-leads)

### §H1 — Backend Dockerfile
**Prompt:**
```
Create backend/Dockerfile for the FastAPI app using python:3.11-slim. Use a 2-stage build (deps + runtime). Final image must listen on $PORT (default 8080) because we're deploying to Cloud Run. Do not include dev dependencies. Keep final image under 300 MB. Add a .dockerignore that excludes .venv, __pycache__, *.db, .env.
```

### §H2 — Switch SQLite → Postgres (env-driven)
**Prompt:**
```
Refactor backend/app/db.py to read DATABASE_URL from settings and use SQLAlchemy create_engine with pool_pre_ping=True. Works with both sqlite:/// for local and postgresql+psycopg:// for Cloud SQL. Add psycopg[binary] to requirements.txt. Update backend/.env.example accordingly.
```

### §H3 — Alembic init + first migration
**Prompt:**
```
Initialize Alembic in backend/. Configure alembic/env.py to read DATABASE_URL from settings. Generate the first migration "init" from the current SQLAlchemy models. Do not rely on Base.metadata.create_all anymore; remove that from main.py.
```

### §H4 — Replace APScheduler with a cron endpoint
**Prompt:**
```
Because Cloud Run scales to zero, APScheduler running in-process won't fire reliably. Create a new router backend/app/routers/cron.py with POST /api/cron/run-reminders that:
- checks header X-CloudScheduler == "true" (else 403)
- runs the same reminder logic that APScheduler used (find booked appointments 55-65 min away, send WhatsApp, mark reminder_sent=True)
Remove the APScheduler startup hook from main.py. Keep the existing /admin/run-reminders-now dev endpoint working (no header check).
```

### §H5 — Frontend Dockerfile (Next.js standalone)
**Prompt:**
```
Update frontend/next.config.js to set output: "standalone".
Then create frontend/Dockerfile with 3 stages: deps (pnpm install), builder (next build with build-arg NEXT_PUBLIC_API_URL), runtime (node:20-alpine, copy .next/standalone + .next/static + public, CMD node server.js, listen on $PORT default 8080). Keep final stage < 200 MB.
```

### §H6 — docker-compose for local parity
**Prompt:**
```
Create docker-compose.yml at the repo root with 3 services: postgres:15-alpine (db with clinic/clinic/clinic), backend (build from ./backend, depends on db, maps 8000->8080), frontend (build from ./frontend with NEXT_PUBLIC_API_URL=http://localhost:8000/api, maps 3000->8080). Volumes for pgdata. Add a README snippet "docker compose up --build" that runs everything.
```

### §H7 — Run Alembic on startup of the backend container (dev only)
**Prompt:**
```
Add an entrypoint script backend/entrypoint.sh that runs `alembic upgrade head` then execs uvicorn. Update backend/Dockerfile to copy and use it as ENTRYPOINT. This keeps dev startup simple; in cloud we'll use a Cloud Run Job instead.
```

---

## §I — GCP Cloud Run deploy (Day 1 afternoon continues, Day 4 full class does it)

### §I1 — cloudbuild.yaml for both services
**Prompt:**
```
Create a cloudbuild.yaml at the repo root that:
- builds backend image tagged $SHORT_SHA, pushes to Artifact Registry (asia-south1-docker.pkg.dev/$PROJECT_ID/clinic/backend)
- builds frontend image with build-arg NEXT_PUBLIC_API_URL=${_API_URL}, pushes similarly
- deploys clinic-backend to Cloud Run with --add-cloudsql-instances $PROJECT_ID:asia-south1:clinic-db and Secret Manager refs for DATABASE_URL, SECRET_KEY, TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_WHATSAPP_FROM
- deploys clinic-frontend to Cloud Run public
Use substitutions _REGION, _REPO, _API_URL. Use options: logging: CLOUD_LOGGING_ONLY.
```

### §I2 — One-shot deploy script for trainers
**Prompt:**
```
Create scripts/deploy_gcp.sh that:
1. Sets PROJECT_ID, REGION=asia-south1, REPO=clinic
2. Enables required APIs if not already enabled
3. Creates Artifact Registry repo if missing
4. Submits the cloudbuild.yaml
5. Prints both Cloud Run service URLs at the end
Make it idempotent and fail loudly with a clear message on any error.
```

### §I3 — Cloud Run Job for migrations
**Prompt:**
```
Add to scripts/deploy_gcp.sh: create or update a Cloud Run Job named clinic-migrate that uses the backend image, runs `alembic upgrade head`, attaches --add-cloudsql-instances and --set-secrets DATABASE_URL=DATABASE_URL:latest. After each deploy, execute the job and wait for completion before the backend service serves traffic.
```

### §I4 — Cloud Scheduler for reminders
**Prompt:**
```
Add to scripts/deploy_gcp.sh: create (or update) a Cloud Scheduler job "clinic-reminders" in asia-south1 that runs "*/5 * * * *", POSTs to ${BACKEND_URL}/api/cron/run-reminders, with header X-CloudScheduler: true. Bind it to a service account with run.invoker role on clinic-backend.
```

### §I5 — Secret Manager bootstrap
**Prompt:**
```
Add scripts/bootstrap_secrets.sh that reads values from a local .env.cloud file and creates or updates secrets in GCP Secret Manager: TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN, TWILIO_WHATSAPP_FROM, SECRET_KEY, DATABASE_URL. Use `gcloud secrets versions add` when the secret already exists. Grant roles/secretmanager.secretAccessor to the default Cloud Run service account.
```

### §I6 — CORS lockdown after deploy
**Prompt:**
```
Update backend/app/main.py CORS middleware to read an env var ALLOWED_ORIGINS (comma-separated). Default to http://localhost:3000 for local. In Cloud Run, we'll set it to the frontend Cloud Run URL.
```

### §I7 — Health probe + readiness
**Prompt:**
```
Add GET /healthz (liveness) and GET /readyz (readiness: pings DB with `SELECT 1`) to the backend. Cloud Run will use / by default, but these help us in Week 16 when we move to K8s.
```

### §I8 — Student deploy-lab (Day 4 Part B)
**Prompt (students type this themselves, with Cursor open):**
```
I have the clinic-app repo cloned. I'm logged in to gcloud as myself, project is clinic-<myname>-<uniq>. Walk me step-by-step to: enable APIs, create Artifact Registry, create Cloud SQL Postgres (db-f1-micro), put my Twilio creds + SECRET_KEY in Secret Manager, then run cloudbuild.yaml. After each step, tell me what command to run, wait for me to say "ok", and only then proceed. If anything fails, help me read the error and fix it.
```

This is where students start *prompting Cursor themselves* instead of watching Rajan. **This is the graduation moment of Week 1.**

---

## Trainer cheatsheet for prompting students

Teach these five Cursor habits — write them on the whiteboard Day 1:

1. **Name files explicitly.** *"In `frontend/app/book/page.tsx`, do X."*
2. **Say what, not how.** *"Add a login page that redirects to /dashboard on success"* — not *"use react-router."*
3. **Constraints first.** *"Mobile-first, Tailwind, no new dependencies."*
4. **Specify the error behavior.** *"On 400, show a toast; on 401, redirect to /login."*
5. **Ask it to explain before it changes.** *"Explain what this file does, then add logging."*
