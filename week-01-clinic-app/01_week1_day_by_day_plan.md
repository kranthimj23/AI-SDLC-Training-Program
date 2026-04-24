# Week 1 — Day-by-Day Plan

> Each day = **4 hours of session + 1 hour self-practice**.
> Format: **30% concept + 60% live build with Cursor + 10% fun/activity**.
>
> **Week-1 scope (updated):** build the Clinic App locally **and** deploy it to GCP Cloud Run as a containerized app. Kranthi co-teaches Day 1 afternoon + Day 4 Part B. See `14_week1_gcp_deployment_addendum.md` for Dockerfiles, `cloudbuild.yaml`, `gcloud` commands, and the GCP hands-on lab.

---

## Day 1 (Monday) — "Wait, I just built an app??"

**Theme:** Demystify software. Show the finished app. Build the frontend skeleton together.

| Time | What happens | Trainer does | Student feels |
|------|--------------|--------------|---------------|
| 0:00–0:15 | Welcome + "Who are you?" round | Ask each person: name, background, one thing they wish a computer would do for them | Seen, safe |
| 0:15–0:35 | **Demo the finished clinic app** — book an appointment, get a WhatsApp message on your phone in front of them | Run `npm run dev` and `uvicorn` from your prepared copy. Let the WhatsApp message ping loudly. | "Whoa." |
| 0:35–1:10 | **Concept Slides 1–4:** What is software? What is frontend/backend/database? (see `04_core_concepts_presentation.md` §1-§4) | Use the restaurant analogy (see `05_analogies_and_jokes.md`) | Vocabulary forming |
| 1:10–1:25 | **Break + water** | — | — |
| 1:25–2:40 | **Live build — Frontend Part 1** (Next.js landing page + booking form UI) | Use Cursor prompts §A1→§A5 from `03_cursor_prompts_live_demo.md`. Think aloud: *"I want a simple homepage with a 'Book Appointment' button…"* | "It wrote the code??" |
| 2:40–2:55 | **Activity: Guess the Output** (see `07_activities…md` Activity 1) | Show 3 UI mockups, students vote which one matches a prompt | Laughter |
| 2:55–3:40 | **Live build — Frontend Part 2** (Patient list page, hardcoded data) | Prompts §A6→§A8 | Pattern recognition |
| 3:40–4:00 | **Wrap-up + homework** | Homework: "Open Cursor at home. Ask it to build a to-do list app. Break it. Screenshot the funniest bug." | Excited |
| 4:00–5:00 | **Kranthi joins — live "from laptop to internet"** | Use Cursor prompts §H1→§H6 + §I1→§I2 from `03_cursor_prompts_live_demo.md`. Write Dockerfiles, `docker compose up` once, then `gcloud builds submit` + `gcloud run deploy` for both services. End with a public `https://…run.app` URL on the projector. Have a student book an appointment on their phone. WhatsApp pings. Applause. | "The app is on the internet??" |

**Day 1 takeaways:**
*"A frontend is what you see. We built one in 90 minutes."*
*"A container is your app in a lunchbox. The cloud runs lunchboxes."*

---

## Day 2 (Tuesday) — "Where does the data live?"

**Theme:** Backend + Database. Appointments now get *saved*.

| Time | Block |
|------|-------|
| 0:00–0:10 | Homework share — show funniest bug screenshots on projector |
| 0:10–0:50 | **Concept Slides 5–9:** What is an API? REST? JSON? SQL vs NoSQL? Schemas? (§5-§9 of deck) — use the "waiter takes your order" analogy |
| 0:50–2:00 | **Live build — Backend with FastAPI** — Cursor prompts §B1→§B6. Create `/appointments`, `/patients` endpoints. Malikarjun runs Postgres locally via docker-compose (set up on Day 1 afternoon), so students see real Postgres, not SQLite. |
| 2:00–2:15 | **Break** |
| 2:15–2:30 | **Activity: Draw the data model on the whiteboard together** (see Activity 2). Let students shout out fields. |
| 2:30–3:30 | **Live build — Connect frontend to backend.** Prompts §C1→§C4. The booking form now actually saves. |
| 3:30–3:50 | **"Postman Party"** — every student installs Postman/Insomnia and hits the API themselves |
| 3:50–4:00 | Wrap + Homework: "Add a new field to the patient (blood group). See if you can do it in Cursor alone." |

**Day 2 takeaway:** *"Frontend asks. Backend answers. Database remembers."*

---

## Day 3 (Wednesday) — "Who are you, and what are you allowed to do?"

**Theme:** Authentication, Authorization, RBAC, IAM. The scary-sounding stuff made simple.

| Time | Block |
|------|-------|
| 0:00–0:40 | **Concept Slides 10–14:** Authentication vs Authorization (AuthN vs AuthZ), JWT, RBAC, IAM, OAuth (§10-§14). Use the "hotel keycard" analogy. |
| 0:40–2:00 | **Live build — Login for the doctor** (Cursor prompts §D1→§D5). Add roles: `doctor`, `receptionist`, `patient`. Protect `/patients` so only doctors see it. |
| 2:00–2:15 | Break |
| 2:15–2:50 | **Live demo: "Hack your classmate"** — try to hit protected endpoint without a token. Show the `401 Unauthorized`. Laugh. Then show with token → 200 OK. |
| 2:50–3:30 | **Concept detour: Passwords, hashing, why we never store them plain** — live show what `bcrypt` does to `password123` |
| 3:30–3:50 | **Activity: "Which hat?"** (Activity 3) — give scenarios, students shout "AuthN!" or "AuthZ!" |
| 3:50–4:00 | Wrap + Homework: "Try to break into someone else's account. You won't succeed — that's the point." |

**Day 3 takeaway:** *"AuthN = 'Who are you?'. AuthZ = 'What can you do?'. RBAC = a rulebook of roles."*

---

## Day 4 (Thursday) — "Make the app remind patients on WhatsApp"

**Theme:** Schedulers, background jobs, 3rd-party APIs (Twilio WhatsApp). **Then every student ships to GCP.**
**Trainers on deck:** Rajan + Kranthi + Madhu + Malikarjun (all-hands lab).

| Time | Block |
|------|-------|
| 0:00–0:40 | **Concept Slides 15–18:** Sync vs Async, Background jobs, Cron/Schedulers, 3rd-party APIs. Use the "pizza tracker" analogy. |
| 0:40–1:40 | **Live build — WhatsApp reminder via Cloud Scheduler** (Cursor prompts §E1–§E6 + §H4 + §I4). Cron endpoint on backend, Cloud Scheduler hits it every 5 min. Hit `/admin/run-reminders-now` for instant demo — whole class's phones ping. |
| 1:40–1:55 | Break |
| 1:55–2:25 | **Live build — Doctor's daily schedule view** (Prompts §F1→§F3). Show today's appointments, click → mark as arrived/no-show. |
| 2:25–2:55 | **Concept Slides 19–21:** What is "the cloud"? AWS/GCP/Azure in 3 sentences. Container vs VM vs serverless. Intro to Artifact Registry + Cloud Run + Cloud SQL. Kranthi leads. |
| 2:55–5:00 | **GCP Hands-on Lab — every student deploys their own copy** (`14_week1_gcp_deployment_addendum.md` §13, prompts §I5→§I8). Each student: own GCP project → enable APIs → Artifact Registry → Cloud SQL → Secret Manager → `gcloud builds submit` → `gcloud run deploy` → open their own `https://…run.app` URL → book from their phone → WhatsApp confirms. Trainers rotate: Rajan debugs build errors, Kranthi debugs IAM/network errors, Malikarjun debugs DB errors, Madhu debugs CORS/UI errors. |
| 5:00–5:15 | Wrap: every student shows their live URL. Sets a $5 billing alert. Homework: "Tonight, add one new feature (Cursor-assisted), re-deploy with `./scripts/deploy_gcp.sh`, share new URL in the group chat." |

**Day 4 takeaways:**
*"Your code can do things *later*, on its own, even while you sleep."*
*"I put my app on the internet. My mom can use it from any phone."*

---

## Day 5 (Friday) — "Ship it + what happens over the next 6 months"

**Theme:** Run it locally end-to-end, show-and-tell, roadmap for the next 23 weeks.

| Time | Block |
|------|-------|
| 0:00–0:30 | **Clinic app bug-bash & polish.** Fix anything janky from the week. Students suggest improvements live; you Cursor them in; redeploy with `./scripts/deploy_gcp.sh`. |
| 0:30–1:15 | **End-to-end live run on the *cloud* URL** — open your deployed `https://…run.app` on your phone, have a student book, everyone's phone pings. Swipe through `gcloud run services list` and Cloud Logging live. Applause. |
| 1:15–1:45 | **Concept Slides 22–25:** Version control (Git), CI/CD, monitoring/observability, environments (dev/staging/prod) — house-building analogy. |
| 1:45–2:00 | Break |
| 2:00–3:00 | **Show-and-tell:** 2 minutes per student — show their homework tweak. Clap for each one. |
| 3:00–3:30 | **Roadmap reveal:** the 24-week syllabus preview. What the next weeks look like (HTML/CSS deep dive, JS, Python, SQL, cloud, DevOps, system design, interview prep). |
| 3:30–3:50 | **"Gallery walk"** — the clinic app is projected. Every student writes 1 thing they understood and 1 thing they're confused about on sticky notes. |
| 3:50–4:00 | **Closing:** Cognition-style standing round — everyone says one word about their week. |

**Week 1 takeaway:** *"I am not a coder yet. But I am no longer afraid of code."*

---

## Golden rules for the trainer, every day

1. **Projector shows Cursor, not your face.** Students watch the prompt, the thinking, the result.
2. **Every 20 minutes, a human moment:** a joke, a stretch, a "raise your hand if…". Non-developers fatigue fast on screens.
3. **Name every file out loud** the first time you open it. "This is `api.py` — the backend's front door."
4. **When something breaks, say: 'Perfect. This is a learning moment.'** Then ask: "What do you think is wrong?" before fixing it.
5. **End each day with 1 sentence they can tell their family.** (e.g., "A frontend is what your eyes see. I built one today.")
