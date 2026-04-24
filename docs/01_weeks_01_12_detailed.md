# Weeks 1–12 — Detailed Day-by-Day Plan

> Every week uses the same 6-day rhythm (see `10_24_week_master_schedule.md`). Only the **theme, week-app, and trainer-on-theme** change.

---

## Week 01 — Fullstack Sprint + Cloud Deploy :: "Doctor's Clinic App on GCP"

**Theme:** Introduce the whole stack in one week **and ship it to the internet**. Give students the "I built this AND it's live!?" moment.
**Lead owners:** Rajan + Madhu + **Kranthi (cloud)**
**Outcomes:** Student can describe frontend/backend/DB/containers/cloud, run the clinic app locally via `docker compose`, **deploy their own copy to GCP Cloud Run**, book an appointment on the live URL, and receive a WhatsApp reminder.

- **Day 1 — Rajan (3h) + Kranthi (last hour):**
  - 0–2h: Rajan live-prompts the Clinic App in Cursor (Next.js + FastAPI + SQLite, prompts §A–§G).
  - 2–3h: **Kranthi joins.** Rajan runs prompts §H (Dockerize) and §I1–§I2 (Cloud Build + Cloud Run deploy). End with a public `https://…run.app` URL on the projector. A student books an appointment on their phone; whole class's WhatsApp pings.
  - EOD: Push code to Git; upload videos + PPT + prompts + Dockerfiles + `cloudbuild.yaml` to LMS.
  - Participants: Students, Madhu, Malikarjun, Kranthi, Chandrashekar.
- **Day 2 — Madhu (2h):** Frontend concepts — HTML/CSS/JS primer, what React/Next.js are, pages and components in our clinic app. Introduce the idea that the UI container serves the same `.next/standalone` output locally and in the cloud.
- **Day 3 — Madhu (2h):** Backend concepts — APIs, REST verbs, JSON, Swagger `/docs`, how the frontend fetches data. Show the identical API running locally (docker-compose) and on Cloud Run (same container image).
- **Day 4 Part A — Malikarjun (2h):** Database concepts — SQL vs NoSQL, schemas, the clinic's 5 tables. Swap from SQLite to Postgres mid-session using the same Cursor prompt (§H2). Open the Cloud SQL console; show the same tables live.
- **Day 4 Part B — All trainers + Kranthi (3h): GCP hands-on lab.** Every student deploys their own copy to their own GCP project (addendum §13, prompts §I5–§I8). Trainers rotate: Rajan on build errors, Kranthi on IAM/network, Malikarjun on DB, Madhu on CORS/UI. End state: every student has a public Cloud Run URL + a $5 billing alert + a WhatsApp confirmation from their own deployed instance.
- **Day 5 — Kranthi (2h):** **Prompt Frameworks 101.** CRISPE, RTF, "Explain → Plan → Execute." Plus the **"Cloud Deployment Prompting" template** (see addendum §12). Students re-generate Dockerfiles and deploy scripts using different prompt styles and compare final image size, build time, and cost.
- **Day 6 — Students (2h, Rajan on-call):** Week-1 revision quiz, "what broke during my deploy?" roundtable, group Q&A, one-word check-ins.

> Reuse the full existing Week-1 Trainer Kit (files 00–09) **plus** `14_week1_gcp_deployment_addendum.md` for this week.
> Prompts §H (Docker) and §I (GCP) in `03_cursor_prompts_live_demo.md` are new.

---

## Week 02 — HTML & CSS Deep :: "Restaurant Landing Page"

**Theme:** Own the fundamentals of what the eye sees.
**Lead owner:** Madhu
**Outcomes:** Student can build a responsive static page without copying from templates.

- **Day 1 — Rajan (2h):** Live-prompt a restaurant landing page with a menu, photo gallery, reservation form (static). Walk through the W2 PPT. Upload to LMS/Git.
- **Day 2 — Madhu (2h):** HTML deep — semantic tags (`<header>`, `<nav>`, `<article>`), forms, accessibility basics (alt text, labels).
- **Day 3 — Madhu (2h):** CSS fundamentals — selectors, specificity, the box model, colors & typography. Live re-style the restaurant page.
- **Day 4 A — Madhu (2h):** Flexbox + Grid — build the menu grid and the 3-column footer live.
- **Day 4 B — All (3h):** Students extend the restaurant site: add a "Chef's specials" section, a hero video, mobile menu. Pair programming.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Design Brief Prompting."** How to describe brand voice, palette, layout intent so Cursor produces on-brand UI (not generic). Template: goal → audience → tone → constraints → references.
- **Day 6 — Students (2h):** Show-and-tell gallery walk of each student's restaurant page.

---

## Week 03 — Responsive & UX :: "Personal Portfolio Site"

**Theme:** Make it look professional on every screen.
**Lead owner:** Madhu
**Outcomes:** Student has a personal portfolio they'd be proud to share on LinkedIn.

- **Day 1 — Rajan (2h):** Prompt a portfolio template in Next.js with dark mode, animations, contact form.
- **Day 2 — Madhu (2h):** Responsive design — mobile-first, breakpoints, `rem`/`em`/`%`, media queries, testing on devices.
- **Day 3 — Madhu (2h):** UX principles — hierarchy, whitespace, contrast, motion, accessibility (WCAG AA basics).
- **Day 4 A — Madhu (2h):** Component libraries — shadcn/ui, Tailwind CSS; when to use ready components vs bespoke.
- **Day 4 B — All (3h):** Each student builds their **own** portfolio from scratch (with Cursor). Content is their real bio.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Persona + Constraints Prompting."** "You are a senior frontend designer. Build a portfolio that signals [X] to recruiters. Must use Tailwind, must pass Lighthouse 90+. Explain choices."
- **Day 6 — Students (2h):** Peer critique — every student reviews two others' portfolios using a checklist.

---

## Week 04 — JavaScript & Interactivity :: "Quiz App"

**Theme:** Make the page do things.
**Lead owner:** Madhu
**Outcomes:** Student understands variables, functions, events, state, and modern JS.

- **Day 1 — Rajan (2h):** Prompt a quiz app: 10 questions, timer, score screen, leaderboard (localStorage).
- **Day 2 — Madhu (2h):** JavaScript essentials — variables, arrays, objects, functions, arrow functions, `const` vs `let`.
- **Day 3 — Madhu (2h):** DOM events, forms, event listeners, `fetch()`, promises and `async/await`.
- **Day 4 A — Madhu (2h):** Intro to TypeScript — "JavaScript with seatbelts." Type annotations on the quiz state.
- **Day 4 B — All (3h):** Students extend the quiz: categories, difficulty levels, share-score-on-WhatsApp button.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Incremental Prompting."** Don't ask for 500 lines at once. Prompt in 5 steps: scaffold → one feature → refactor → next feature → polish.
- **Day 6 — Students (2h):** "Most interesting bug I hit" roundtable.

---

## Week 05 — React & Components :: "Task Manager (Kanban)"

**Theme:** Think in components.
**Lead owner:** Madhu
**Outcomes:** Student can build a real SPA with reusable components and state.

- **Day 1 — Rajan (2h):** Prompt a Kanban task manager with drag-and-drop, priority tags, filters.
- **Day 2 — Madhu (2h):** React basics — JSX, props, state, `useState`, `useEffect`, component tree.
- **Day 3 — Madhu (2h):** Lifting state up, passing callbacks, controlled inputs, lists + keys, conditional rendering.
- **Day 4 A — Madhu (2h):** Custom hooks, `useReducer`, Context API — when to reach for each.
- **Day 4 B — All (3h):** Students extend the Kanban: due dates, tags, search, export to CSV.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Component-first Prompting."** Ask Cursor to scaffold the component tree before any code. Then fill it in component-by-component.
- **Day 6 — Students (2h):** Whiteboard: draw your Kanban's component tree from memory.

---

## Week 06 — Next.js & Routing :: "Grocery Store Storefront"

**Theme:** A real, multi-page web app with SSR.
**Lead owner:** Madhu
**Outcomes:** Student understands routing, layouts, server vs client components, image optimization.

- **Day 1 — Rajan (2h):** Prompt a grocery storefront: home, category pages, product detail, cart (local), checkout form (mock).
- **Day 2 — Madhu (2h):** Next.js App Router — routes, nested layouts, loading/error UI, dynamic segments.
- **Day 3 — Madhu (2h):** Server components vs client components, data fetching patterns, `Image` and `Link`.
- **Day 4 A — Madhu (2h):** State across routes — URL state, cookies, `localStorage`, lifting to context.
- **Day 4 B — All (3h):** Students extend: search, filter by category, "recently viewed" section.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Architecture Prompting."** Ask Cursor to draw the route tree and data flow as a diagram *before* writing code.
- **Day 6 — Students (2h):** **Mid-foundation checkpoint.** Oral quiz, sticky-note "what I'm confused about" wall. Rajan responds to each.

---

## Week 07 — APIs & Async :: "Weather + News Aggregator"

**Theme:** Talk to the outside world.
**Lead owner:** Madhu (with Rajan for prompts)
**Outcomes:** Student can integrate any 3rd-party REST API.

- **Day 1 — Rajan (2h):** Prompt a weather + news dashboard using OpenWeather + NewsAPI keys. Cache results. Error states.
- **Day 2 — Madhu (2h):** HTTP deep — request/response anatomy, headers, status codes revisited, CORS, preflight.
- **Day 3 — Madhu (2h):** Async JS — promises, `async/await`, error handling, parallel vs sequential fetches, loading UX.
- **Day 4 A — Madhu (2h):** API keys, `.env`, never commit secrets, rate limiting, caching responses.
- **Day 4 B — All (3h):** Students add a 3rd API of their choice (cricket scores, crypto, Pokémon, whatever excites them).
- **Day 5 — Kranthi (2h):** **Prompt Framework — "API Integration Prompting."** Paste the provider docs into Cursor → ask for typed client → ask for a hook → ask for error UX. Reusable template.
- **Day 6 — Students (2h):** Demo your favorite API integration; vote on most creative.

---

## Week 08 — Python & FastAPI :: "Blog Platform (backend-focused)"

**Theme:** Build the kitchen, not just the dining room.
**Lead owner:** Madhu (shifts to backend this week)
**Outcomes:** Student can write a real REST backend with Python, tests included.

- **Day 1 — Rajan (2h):** Prompt a blog platform backend: posts, comments, likes, tags. FastAPI + SQLite. Full Swagger `/docs`.
- **Day 2 — Madhu (2h):** Python essentials — types, functions, classes, list comprehensions, virtual envs, `pip`.
- **Day 3 — Madhu (2h):** FastAPI basics — path/query/body params, dependency injection, Pydantic models, async endpoints.
- **Day 4 A — Madhu (2h):** Testing — `pytest`, fixtures, TestClient, coverage. Students write 3 real tests for the blog API.
- **Day 4 B — All (3h):** Students wire a minimal Next.js frontend to the blog backend (reuse W6 skills).
- **Day 5 — Kranthi (2h):** **Prompt Framework — "API-first Prompting."** Define the OpenAPI spec with Cursor first; then ask it to implement against the spec; then ask it to write tests from the spec.
- **Day 6 — Students (2h):** Write a test that catches a bug in someone else's API. Share.

---

## Week 09 — SQL & Schemas :: "Attendance & Leave System"

**Theme:** Data that actually has shape.
**Lead owner:** Malikarjun
**Outcomes:** Student writes real SQL, designs a schema, runs migrations.

- **Day 1 — Rajan (2h):** Prompt an attendance + leave app: employees, shifts, check-in/out, leave requests, approvals. Postgres this time (not SQLite).
- **Day 2 — Malikarjun (2h):** SQL basics — SELECT, WHERE, JOIN (INNER/LEFT/RIGHT/FULL), GROUP BY, aggregations, subqueries.
- **Day 3 — Malikarjun (2h):** Schema design — normalization, 1NF→3NF, foreign keys, indexes, constraints. Design the attendance schema on the whiteboard.
- **Day 4 A — Malikarjun (2h):** Migrations with Alembic, seeding data, transactions, isolation levels at a high level.
- **Day 4 B — All (3h):** Students run queries: "who was late this week?", "total leaves by department", "average check-in time." Export to CSV.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Schema-first Prompting."** Describe entities + relationships in English → let Cursor produce schema + migration + seed + query helpers.
- **Day 6 — Students (2h):** SQL quiz (10 written questions). Malikarjun reviews live.

---

## Week 10 — Auth & RBAC :: "Multi-Tenant Todo SaaS"

**Theme:** Who are you, what can you do.
**Lead owner:** Rajan + Malikarjun
**Outcomes:** Student implements login, registration, roles, and tenant isolation.

- **Day 1 — Rajan (2h):** Prompt a multi-tenant todo SaaS: organization signup, invite members, roles (admin/member/viewer), each org sees only their data.
- **Day 2 — Rajan (2h):** AuthN deep — password hashing (bcrypt), JWT vs sessions, refresh tokens, secure cookie flags.
- **Day 3 — Rajan (2h):** AuthZ & RBAC — roles, permissions, policy functions, the permissions matrix. Build middleware to enforce.
- **Day 4 A — Malikarjun (2h):** Row-level security — `org_id` on every row; how to not leak other tenants' data; common bugs.
- **Day 4 B — All (3h):** Students add a new role ("auditor") and an endpoint only auditors can access. Hack each other's tokens (safely).
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Threat-model Prompting."** Ask Cursor: "Assume a logged-in member tries to read another org's data. Harden this endpoint." Use STRIDE as a checklist in the prompt.
- **Day 6 — Students (2h):** "Try to break in" challenge — lab with intentional holes; students find them.

---

## Week 11 — OAuth, SSO, IAM :: "Job Portal"

**Theme:** Federated identity in the real world.
**Lead owner:** Kranthi
**Outcomes:** Student can add "Login with Google/GitHub" to any app; understands cloud IAM.

- **Day 1 — Rajan (2h):** Prompt a job portal: candidates, recruiters, postings, applications. "Login with Google" for candidates.
- **Day 2 — Kranthi (2h):** OAuth 2.0 flows — authorization code, PKCE. OIDC vs OAuth. ID token vs access token. Use auth.js / NextAuth in the demo.
- **Day 3 — Kranthi (2h):** Cloud IAM — AWS IAM primer (users, groups, roles, policies), GCP equivalents. Least-privilege. Why "IAM broke prod" is a daily headline.
- **Day 4 A — Kranthi (2h):** Secrets management — Vault, AWS Secrets Manager, `.env` hygiene, rotating keys, never commit secrets.
- **Day 4 B — All (3h):** Students wire Google OAuth into their portfolio site (from Week 3).
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Security-first Prompting."** "Add Google login. Must use PKCE. Must store no passwords. Show the threat model. Show the least-privilege IAM policy."
- **Day 6 — Students (2h):** Explain OAuth in 60 seconds to a non-tech friend (role-play).

---

## Week 12 — NoSQL & Realtime :: "Chat App"

**Theme:** Flexible data + push instead of pull.
**Lead owner:** Malikarjun
**Outcomes:** Student understands when to use NoSQL, how WebSockets differ from REST.

- **Day 1 — Rajan (2h):** Prompt a realtime chat: 1:1 DMs, group rooms, typing indicators, read receipts. MongoDB for messages, Redis for presence, Socket.IO for transport.
- **Day 2 — Malikarjun (2h):** NoSQL families revisited — document (Mongo/Firestore), key-value (Redis/DynamoDB), column (Cassandra). When each shines.
- **Day 3 — Malikarjun (2h):** Data modeling in MongoDB — embedding vs referencing, indexes, aggregation pipeline. Model messages + rooms.
- **Day 4 A — Madhu (2h):** WebSockets — handshake, lifecycle, rooms, scaling. Compare to HTTP polling and SSE.
- **Day 4 B — All (3h):** Students extend chat: emoji reactions, image upload, offline message queue.
- **Day 5 — Kranthi (2h):** **Prompt Framework — "Data-model Prompting."** Describe access patterns first → let Cursor recommend SQL vs NoSQL vs hybrid → generate the model.
- **Day 6 — Students (2h):** **Mid-term checkpoint.** 30-minute practical: "build a small feature in an unfamiliar codebase within 30 min using Cursor." Rubric-graded.
