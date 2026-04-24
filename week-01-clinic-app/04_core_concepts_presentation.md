# Core Concepts — Presentation Deck (slide-by-slide)

> **Usage:** Each `### Slide N` block = one slide.
> *Visual:* describes what to put on the slide.
> *Script:* what the trainer says (conversational, short).
> *Activity:* optional 30–60s interaction to keep the room awake.
>
> Export to PowerPoint/Google Slides using `09_slides_outline_for_powerpoint.md` (same content, compact).

**Deck duration:** ~90 minutes of slides, distributed across 5 days. Never deliver more than 8 slides in a row without a live demo or activity.

---

### Slide 1 — Title: "From Zero to App Builder in a Week"
*Visual:* Photo of a stethoscope + a laptop + a WhatsApp icon. Big title. Subtitle: "Fullstack Bootcamp — Week 1".
*Script:* "You're going to build software. Not tomorrow — today. By Friday, your phone will buzz with a message from an app *you* built."
*Activity:* Ask the room: "Raise your hand if you've ever wished a computer did something and it didn't." Let 3 people share what.

---

### Slide 2 — Why this works now (the AI moment)
*Visual:* Two screenshots side-by-side: a 1999 IDE vs Cursor in 2026.
*Script:* "Coding in 2010 was 80% typing, 20% thinking. Today it's flipped. You think, AI types. Your job is to know *what* to ask for and *why*."
*Tagline:* "We're not teaching you to be a typist. We're teaching you to be a director."

---

### Slide 3 — What is 'an application'?
*Visual:* A three-box diagram:  [ You, on your phone ] → [ The Internet ] → [ A server somewhere ] → [ A database ]
*Script:* "Any app = three layers. You see one, two are hidden. When you open WhatsApp, the app you see is the *frontend*. The server that sends the message is the *backend*. The thing that remembers who you messaged is the *database*."
*Analogy:* **The restaurant.** Frontend = dining room. Backend = kitchen. Database = fridge.

---

### Slide 4 — Frontend = the dining room
*Visual:* A browser window with a form, annotated.
*Key points:*
- What you *see* and *click*.
- Runs in your browser or phone.
- Tech: HTML (bones), CSS (clothes), JavaScript (brain).
- Frameworks on top of JS: **React, Next.js, Angular, Vue, Svelte** — all different decorating styles for the same dining room.

*Script:* "A frontend developer asks: 'Does this look good? Does it work on mobile? Did the button animate nicely?'"
*Fun fact:* "The website you booked your last flight on? The frontend is maybe 15,000 lines of JavaScript. You don't need to read it. Cursor can."

---

### Slide 5 — Backend = the kitchen
*Visual:* A server rack cartoon with a chef hat.
*Key points:*
- Where the *rules* live. "Only a doctor can see patient records." "A slot can't be double-booked."
- Runs on a computer somewhere (your laptop today, AWS tomorrow).
- Tech flavors:
  - **Python — FastAPI, Django, Flask** (our choice; reads like English)
  - **Node.js — Express, NestJS** (JavaScript on the server)
  - **Java — Spring Boot** (what banks use)
  - **Go, Ruby, C#/.NET…** (all the same idea, different syntax)

*Script:* "Frontend is the menu. Backend is the kitchen. You don't need 10 kitchens — you need one that follows the rules."

---

### Slide 6 — Database = the fridge
*Visual:* Table with rows; beside it, a JSON document.
*Key points:*
- Stores data that must survive a restart.
- Two big families:
  - **SQL (relational):** **PostgreSQL, MySQL, SQLite.** Data in *tables* with fixed columns. Great for money, bookings, anything with relationships.
  - **NoSQL (document / key-value):** **MongoDB, Firestore, DynamoDB, Redis.** Data in flexible JSON or key→value. Great for chat messages, caches, logs.
- Today we use SQLite. It's a single file. Open it in a GUI, see your patients.
*Script:* "SQL is Excel on steroids. NoSQL is a drawer of Post-it notes. Both are valid. Use what fits."

---

### Slide 7 — Schemas and why they matter
*Visual:* A patient record shown once as a messy paragraph, once as a neat 4-row schema.
*Key points:*
- A *schema* = the shape of your data. "Every patient has: id, name, phone, DOB."
- Schemas let the computer shout at you when data is wrong.
- In SQL, it's strict. In NoSQL, it's opt-in.
*Script:* "Without a schema, one day someone writes the phone number as 'call mom'. With a schema, the app says 'nope, that's not a phone'."

---

### Slide 8 — APIs: how the layers talk
*Visual:* Frontend box and backend box with an arrow labeled `POST /appointments` carrying a JSON blob.
*Key points:*
- **API** = Application Programming Interface. It is the menu that the backend publishes.
- **REST** = a common style. Verbs: GET (read), POST (create), PATCH (update), DELETE (remove).
- **JSON** = the language they speak — curly braces, key:value.
- You can *hit* an API from Postman, curl, or a frontend.

*Script:* "When you book on Uber, your app speaks JSON to Uber's server. We'll peek at that conversation in 10 minutes."
*Show:* `/docs` Swagger page = free menu of your API.

---

### Slide 9 — HTTP in 60 seconds
*Visual:* Anatomy of an HTTP request (method, URL, headers, body) and response (status, body).
*Key points:*
- Status codes: 200 OK, 201 Created, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Server Error.
- Headers: metadata like `Authorization: Bearer ...`.
- Body: the actual payload.
*Script:* "Status code is the *face* of the server. 200 = smiling. 404 = shrugging. 500 = crying."

---

### Slide 10 — Authentication vs Authorization
*Visual:* Hotel check-in desk vs hotel room key.
*Key points:*
- **Authentication (AuthN)** = "Who are you?" Verify identity. Password, OTP, face.
- **Authorization (AuthZ)** = "What are you allowed to do?" Verify permission.
- Analogy: The lobby recognizes you (AuthN). Your keycard opens rooms 301–305 only (AuthZ).
*Activity:* **"Which hat?"** — trainer reads scenarios, class shouts AuthN or AuthZ.

---

### Slide 11 — Passwords and hashing
*Visual:* `password123` → ✨ → `$2b$12$eim...`
*Key points:*
- We NEVER store passwords. We store a one-way *hash*.
- bcrypt / argon2 are the standards.
- Even the database admin cannot see your password.
- This is why "Forgot password" resets — the server literally does not know your old one.
*Script:* "If a site emails you your original password, run. 🏃"

---

### Slide 12 — Tokens (JWT)
*Visual:* A three-part JWT: `header.payload.signature`.
*Key points:*
- After you log in, the server gives your browser a little "badge" (JWT).
- Every request, the browser sends the badge.
- The server checks the badge's signature — if valid, you're in.
- Tokens expire (usually 15 min – 24 hr).
*Script:* "A session cookie and a JWT are cousins. Both are 'proof you already logged in.'"

---

### Slide 13 — RBAC (Role-Based Access Control)
*Visual:* The permissions matrix table from `02_clinic_app_implementation_plan.md §10`.
*Key points:*
- Instead of giving permissions to each user one by one, you give them to **roles**, then give users roles.
- Common roles in enterprise: admin, manager, analyst, viewer.
- Our clinic: patient (public), receptionist, doctor, admin.
- Alternative: **ABAC** (Attribute-Based) — permissions by attributes like "department=radiology AND location=blr". Mention in one sentence.
*Script:* "RBAC is the org chart of your app."

---

### Slide 14 — IAM in the real world
*Visual:* Logos of AWS IAM, Google Cloud IAM, Okta, Azure AD.
*Key points:*
- **IAM** = Identity and Access Management. The grown-up version of login + roles + audit.
- In the cloud (AWS/GCP/Azure), IAM controls *which service* can talk to *which service*. Not just humans.
- Least-privilege principle: give the smallest permission that works.
*Script:* "When you hear 'the deploy failed because of IAM', it means some robot didn't have permission to talk to another robot."

---

### Slide 15 — Synchronous vs Asynchronous
*Visual:* Left: phone call. Right: WhatsApp thread.
*Key points:*
- **Sync:** you wait for the answer right now. (A phone call.)
- **Async:** you send, they reply later. (WhatsApp.)
- Web requests are mostly sync. Background jobs are async.
*Script:* "Booking an appointment → sync ('did it work? yes/no now'). Sending the reminder 1 hour before → async ('deal with it later, app')."

---

### Slide 16 — Background jobs and schedulers
*Visual:* A calendar with bells on some dates.
*Key points:*
- Code can run *on a timer* without anyone clicking anything.
- Tools: cron (Linux), APScheduler (Python), BullMQ (Node), Celery (Python, heavy-duty), Kubernetes CronJob (cluster).
- Our clinic: APScheduler checks every 5 min for 'appointments starting in ~1 hour' and fires WhatsApp.
*Script:* "Your alarm clock is a scheduler. Your code can have one too."

---

### Slide 17 — Third-party APIs (Twilio, Stripe, Maps…)
*Visual:* A grid of logos.
*Key points:*
- You don't build WhatsApp. You *rent* Twilio's WhatsApp pipeline.
- You don't build payments. You rent Stripe/Razorpay.
- You don't build maps. You rent Google Maps API.
- You get an API key → call their API → pay per usage.
*Script:* "Modern apps are mostly glue between services. Knowing which Lego blocks exist is half the job."

---

### Slide 18 — JSON: one shape to rule them all
*Visual:* A nested JSON object for an appointment.
*Script:* "Browser, backend, database, Twilio — they all speak JSON. Learn its shape and you're trilingual."
*Activity:* Show a JSON with a bug (missing quote). Class races to spot it.

---

### Slide 19 — What is "the cloud"?
*Visual:* Left: dusty server under a desk (on-prem). Right: "someone else's computer" (AWS, GCP, Azure).
*Key points:*
- Cloud = computers you rent by the minute, somewhere else.
- The three giants: **AWS (biggest), Azure (enterprise), GCP (developer-friendly)**.
- Smaller, beginner-friendly: **Vercel, Netlify, Fly.io, Render**.
- You push code → the cloud runs it → a URL appears.
*Script:* "Cloud is a vending machine for computers."

---

### Slide 20 — VMs vs containers vs serverless
*Visual:* Three candy jars side-by-side.
*Key points:*
- **VM (virtual machine):** whole computer rented. Fine control, slow to start.
- **Container (Docker):** a lunchbox with your app + its groceries. Starts in seconds. Runs anywhere.
- **Serverless (Lambda/Cloud Functions):** just write the function, the cloud figures out the rest.
*Script:* "VM = your own flat. Container = hotel room. Serverless = hostel bed — you show up with a toothbrush."

---

### Slide 21 — CI/CD: robots that deploy for you
*Visual:* GitHub Actions YAML snippet.
*Key points:*
- **CI** (Continuous Integration): every time you push code, robots test it.
- **CD** (Continuous Deployment): if tests pass, robots deploy it.
- Tools: GitHub Actions, GitLab CI, Jenkins, CircleCI, ArgoCD.
*Script:* "Without CI/CD you deploy on Friday at 6 PM and cry all weekend. With CI/CD, robots cry for you at 6 PM."

---

### Slide 22 — Version control (Git, GitHub)
*Visual:* A branching tree with commits.
*Key points:*
- Git = time machine for code.
- Every change is a *commit*. You can go back, compare, blame (politely).
- Branches = parallel universes for trying things.
- GitHub/GitLab/Bitbucket = cloud hosting + collaboration on top of Git.
*Script:* "Ctrl+Z for a whole team, across time."

---

### Slide 23 — Environments (dev / staging / prod)
*Visual:* Three mini servers labelled.
*Key points:*
- **dev** — your laptop. Everything breaks. That's OK.
- **staging** — copy of prod. Pre-release testing.
- **prod** — real users. Sacred. Don't push on Fridays.
*Script:* "Your laptop is a sandbox. Production is the beach where real kids play."

---

### Slide 24 — Observability (logs, metrics, traces)
*Visual:* A dashboard with squiggly lines and red dots.
*Key points:*
- **Logs**: text from your app. ("User 42 booked slot 17.")
- **Metrics**: numbers over time. (Requests/sec, error rate.)
- **Traces**: the story of one request across services.
- Tools: Datadog, Grafana, Prometheus, Sentry, New Relic, CloudWatch.
*Script:* "If your app is alive, it talks. Observability is learning to listen."

---

### Slide 25 — The 6-month roadmap (what's next)
*Visual:* 24-week horizontal timeline.
*Key points:*
- **Weeks 1–4:** Frontend deep (HTML, CSS, JS, React).
- **Weeks 5–8:** Backend deep (Python, FastAPI, databases, SQL).
- **Weeks 9–12:** Auth, RBAC, IAM, secure coding.
- **Weeks 13–16:** Cloud (AWS basics) + Docker + CI/CD.
- **Weeks 17–20:** System design + message queues + caching.
- **Weeks 21–24:** Capstone project + mock interviews + portfolio.
*Script:* "Today we sprinted the whole stack. Now we slow down and build muscle."

---

### Slide 26 — Closing: the engineer mindset
*Visual:* A whiteboard with "READ • BREAK • FIX • REPEAT"
*Script:* "You don't need a CS degree. You need curiosity, patience, and the courage to read an error message. Every engineer you've ever admired has Googled 'how to center a div' at least once."
*Final line:* "See you Monday."

---

## Concept coverage checklist

Use this to ensure nothing slipped through in live class:

- [ ] Frontend vs backend vs database
- [ ] Next.js / React / Angular / Vue (named)
- [ ] Python / FastAPI / Java Spring Boot / Node.js (named)
- [ ] SQL vs NoSQL
- [ ] Schemas
- [ ] REST / HTTP verbs / status codes
- [ ] JSON
- [ ] Authentication vs Authorization
- [ ] Password hashing
- [ ] JWT / session tokens
- [ ] RBAC
- [ ] IAM (cloud context)
- [ ] Sync vs async
- [ ] Background jobs / cron
- [ ] Third-party APIs
- [ ] Cloud (AWS/GCP/Azure)
- [ ] VM vs container vs serverless
- [ ] CI/CD
- [ ] Git / GitHub
- [ ] dev / staging / prod
- [ ] Observability
