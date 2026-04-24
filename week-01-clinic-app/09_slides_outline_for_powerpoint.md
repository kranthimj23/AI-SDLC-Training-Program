# Slide Outline — Ready for PowerPoint / Google Slides Import

Compact version of `04_core_concepts_presentation.md`, formatted so each slide = 1 title + bullets. Paste each slide block into a new slide.

**Format:** `Slide N — Title` followed by short bullet points.
**Total slides:** 26 (plus title + closing = 28).
**Suggested visuals:** listed below each slide; the trainer sources the actual images.

---

### Slide 1 — From Zero to App Builder in a Week
- Fullstack Bootcamp — Week 1
- You will build a real clinic app. Today.
- [Visual: stethoscope + laptop + WhatsApp logo]

### Slide 2 — Why This Works Now
- 2010: 80% typing, 20% thinking
- 2026: 20% typing, 80% thinking
- AI writes. You direct.
- [Visual: Drake meme — typing vs directing]

### Slide 3 — Anatomy of Any App
- Frontend (what you see)
- Backend (the rules)
- Database (memory)
- [Visual: 3 boxes diagram; restaurant analogy]

### Slide 4 — Frontend = The Dining Room
- Runs in browser / phone
- HTML + CSS + JavaScript
- Frameworks: React, Next.js, Angular, Vue, Svelte
- Asks: "Does it look good? Work on mobile?"
- [Visual: annotated browser screenshot]

### Slide 5 — Backend = The Kitchen
- Where the rules live
- Python: FastAPI, Django, Flask
- Node.js: Express, NestJS
- Java: Spring Boot
- Go, Ruby, C#/.NET
- [Visual: server rack cartoon with chef hat]

### Slide 6 — Database = The Fridge
- Survives restarts
- SQL: PostgreSQL, MySQL, SQLite (tables)
- NoSQL: MongoDB, Firestore, DynamoDB, Redis (documents / key-value)
- SQL = Excel++. NoSQL = Post-it drawer.
- [Visual: table + JSON side-by-side]

### Slide 7 — Schemas
- The shape of your data
- SQL: strict. NoSQL: flexible.
- Without a schema, "call mom" becomes a phone number
- [Visual: messy vs structured patient record]

### Slide 8 — APIs: How Layers Talk
- API = menu the backend publishes
- REST: GET / POST / PATCH / DELETE
- JSON: the shared language
- Test with Postman, curl, or /docs
- [Visual: frontend ↔ backend arrow with JSON blob]

### Slide 9 — HTTP in 60 Seconds
- 200 OK — 201 Created
- 400 Bad Request — 401 Unauthorized — 403 Forbidden — 404 Not Found
- 500 Server Error
- Headers: auth, content-type. Body: payload.
- [Visual: HTTP request/response anatomy]

### Slide 10 — Authentication vs Authorization
- AuthN: "Who are you?" (passport)
- AuthZ: "What can you do?" (keycard)
- Hotel analogy
- [Visual: hotel check-in + keycard]

### Slide 11 — Passwords and Hashing
- Never store the password
- Store bcrypt/argon2 hash
- If a site emails you your old password: RUN
- [Visual: password → ✨ → hash]

### Slide 12 — Tokens (JWT)
- Little badge after login
- Sent with every request
- Expires (15 min – 24 hr)
- JWT: header.payload.signature
- [Visual: 3-part JWT]

### Slide 13 — RBAC
- Permissions by role, not per user
- Roles: patient / receptionist / doctor / admin
- Permissions matrix = RBAC
- ABAC = by attributes (mention, don't dwell)
- [Visual: permissions matrix table from §02]

### Slide 14 — IAM in the Cloud
- AWS IAM, Google IAM, Azure AD, Okta
- Governs humans AND robots (service-to-service)
- Least-privilege principle
- [Visual: 4 provider logos]

### Slide 15 — Synchronous vs Asynchronous
- Sync: phone call (wait for answer)
- Async: WhatsApp (reply later)
- Booking = sync. Reminder 1h later = async.
- [Visual: phone vs chat]

### Slide 16 — Background Jobs / Schedulers
- Run on a timer, nobody clicks
- cron, APScheduler, Celery, BullMQ, K8s CronJob
- Our clinic: check every 5 min, send reminders
- [Visual: calendar with bells]

### Slide 17 — Third-Party APIs
- Rent, don't build
- Twilio (messages), Stripe/Razorpay (payments), Maps, Auth0
- API key → call → pay per use
- [Visual: grid of vendor logos]

### Slide 18 — JSON
- Lingua franca of modern apps
- Browser ↔ backend ↔ DB ↔ Twilio all speak JSON
- [Visual: nested appointment JSON]

### Slide 19 — What Is "The Cloud"?
- Rented computers, somewhere else, by the minute
- AWS, Azure, GCP (the Big 3)
- Vercel, Netlify, Fly.io, Render (beginner-friendly)
- [Visual: dusty server vs vending machine]

### Slide 20 — VM vs Container vs Serverless
- VM: flat (full control, slow)
- Container (Docker): hotel room (portable)
- Serverless: hostel bed (cheap, no control)
- [Visual: 3 candy jars]

### Slide 21 — CI/CD
- CI = robots test every push
- CD = if tests pass, robots deploy
- GitHub Actions, GitLab CI, Jenkins, ArgoCD
- "Don't deploy on Friday 6 PM"
- [Visual: green check pipeline]

### Slide 22 — Git & GitHub
- Time machine for code
- Commits, branches, merges
- GitHub = cloud Git + collaboration
- [Visual: commit tree]

### Slide 23 — Environments: dev / staging / prod
- dev: your laptop (breakage welcome)
- staging: rehearsal space
- prod: the beach kids play on
- [Visual: 3 server icons labeled]

### Slide 24 — Observability
- Logs: what happened
- Metrics: how often, how fast
- Traces: one request's full journey
- Datadog / Grafana / Sentry / CloudWatch
- [Visual: dashboard screenshot]

### Slide 25 — The 6-Month Roadmap
- W1: fullstack sprint (today)
- W2-4: frontend deep
- W5-8: backend deep + SQL
- W9-12: auth, security, IAM
- W13-16: Docker, AWS, CI/CD
- W17-20: system design, queues, caching
- W21-24: capstone + interview prep
- [Visual: horizontal 24-week timeline]

### Slide 26 — Engineer Mindset
- Read. Break. Fix. Repeat.
- Curiosity > credentials
- Every engineer has Googled "how to center a div"
- See you next week.
- [Visual: whiteboard "READ • BREAK • FIX • REPEAT"]

---

## Speaker-note cheatsheet (bottom of each slide when exporting)

Copy these into the notes pane in PowerPoint so you can glance at them while presenting:

- S1: Ask "raise your hand if you've wished a computer did something".
- S3: Draw restaurant analogy in the air with your hands.
- S6: Show the `clinic.db` file in a SQLite viewer → "see? one file."
- S8: Right after, switch to `/docs` in the browser live.
- S10: Run Activity 3 "Which hat?"
- S13: Show the permissions poster on the wall.
- S16: Trigger `/admin/run-reminders-now` live — let a phone ping.
- S19: Ask the room how much they think AWS charges for a tiny server. Reveal.
- S25: Pause 10 sec after slide appears. Let the 24 weeks sink in.
- S26: Stand in silence 3 sec before "See you next week." Let it land.
