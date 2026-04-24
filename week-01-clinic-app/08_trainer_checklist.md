# Trainer Checklist — Before, During, After Each Day

---

## T-1 week before the course starts

- [ ] Create GitHub org and empty repo `clinic-app`
- [ ] Sign up for Twilio, verify account, enable WhatsApp sandbox
- [ ] **GCP (Kranthi):** Create GCP org / folder for the bootcamp. Enable billing. Create a "template" project with APIs enabled, Artifact Registry repo, Cloud SQL instance. Document the per-student project creation steps.
- [ ] **GCP (Kranthi):** Pre-build and push backup Docker images (`backend:v1`, `frontend:v1`) to a public Artifact Registry — fallback if students' builds fail during Day 4.
- [ ] **GCP (Kranthi):** Configure a $10 billing alert on the bootcamp billing account.
- [ ] **GCP (Rajan):** Dry-run the entire Day 1 afternoon deploy (§H + §I prompts) privately, end-to-end, target time < 45 min.
- [ ] Build the app end-to-end once privately using the prompts in `03_cursor_prompts_live_demo.md`, end-to-end, on your machine. Time it.
- [ ] Take screenshots of each step and save to `/screenshots/` (fallback if live demo fails)
- [ ] Record a 3-minute finished-app demo video (fallback if live demo fails)
- [ ] Push a "golden" version to branch `main` on GitHub (students will pull this)
- [ ] Export presentation deck from `04_core_concepts_presentation.md` to PowerPoint / Google Slides (use `09_slides_outline_for_powerpoint.md` for the compact outline)
- [ ] Print the permissions matrix table (Slide 13) as a poster, put on the wall
- [ ] Print the architecture diagram (Slide 3) as a poster
- [ ] Buy chocolate for quizzes. Seriously.

## T-1 day before Day 1

- [ ] Laptop fully charged + charger in bag
- [ ] Backup laptop (if possible) with the same setup
- [ ] HDMI / USB-C adapter for projector
- [ ] External mouse + external keyboard (for long demos)
- [ ] Test the projector resolution — Cursor font size ≥ 16pt
- [ ] Pull `main`, run backend + frontend end-to-end, confirm `/docs` works
- [ ] Run `docker compose up --build` end-to-end and confirm the app works through containers too
- [ ] **GCP:** `gcloud auth login`, `gcloud config set project <bootcamp-template>`, test-run `./scripts/deploy_gcp.sh` to confirm credentials + quotas are good
- [ ] Phone: join Twilio sandbox from your phone, book a test appointment, confirm WhatsApp works
- [ ] Clear your Cursor chat history for a clean demo
- [ ] Dry-run the Day 1 plan out loud (at least the first 30 minutes)
- [ ] Sleep 8 hours. Day 1 is long.

## Each morning (20 min before class)

- [ ] Laptop on, projector connected, both screens mirrored
- [ ] Cursor open on the project
- [ ] Two terminals open: one in `backend/`, one in `frontend/`
- [ ] Browser open to: `localhost:3000`, `localhost:8000/docs`
- [ ] Phone visible to camera if possible (for WhatsApp demo moments)
- [ ] Deck open to today's first slide
- [ ] `07_activities_quiz_qa_bank.md` on second monitor
- [ ] Water bottle at hand
- [ ] Todo list on whiteboard: 3 things they'll leave with today

## Each evening (after class)

- [ ] `git push` the day's build
- [ ] Post recap in the Slack / WhatsApp group: "Here's what we built today. Here's tomorrow's preview."
- [ ] Note down 3 names of students who went quiet — call on them tomorrow (gently)
- [ ] Note down any question you couldn't answer — bring it next morning
- [ ] Update `0X_day_notes.md` with what went well / what didn't
- [ ] Sleep ≥ 7 hours. You're carrying the room.

---

## Fallback tree (what if X goes wrong)

| Problem | Fallback |
|---------|----------|
| Projector dead | Run screen-share to Zoom, have students look at their laptops |
| Wi-Fi dead | Phone hotspot. Tell them this is how real engineers cope. |
| Cursor down / slow | Pre-recorded 3-min demo video + show cached diffs in Git |
| GCP billing not enabled on a student's account | Point them at the trainer-owned shared project; they deploy to a sub-namespace there |
| A student's Cloud Build fails | Deploy the pre-built `backend:v1` / `frontend:v1` images (from T-1 week) to their Cloud Run; they still get a live URL |
| Cloud SQL provisioning slow (5+ min) | Have a shared Cloud SQL instance with per-student databases pre-created |
| Cloud Run "IAM permission denied" | Copy-paste the role-binding one-liner from addendum §14 |
| Twilio broken | Switch to Twilio **SMS** (works without sandbox opt-in) — explain tradeoff live |
| Student laptop broken | Pair them up. Engineering is a team sport. |
| You get a blank in front of the room | "Great question, I want to answer it precisely — let me come back at the break." Write on whiteboard. Move on. |
| Someone challenges your correctness | "You might be right — let's check." Check. If they are, thank them publicly. |

---

## Attendance & energy check (Day 3 + Day 5 morning)

Quick 1-minute poll (stickies or show-of-hands):
- Feeling (🔴 lost / 🟡 following / 🟢 loving it)
- One thing I want clarified before Friday
- One feature I want the app to have

Adjust Day 4–5 pacing based on results.
