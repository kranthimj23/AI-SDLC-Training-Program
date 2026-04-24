# The Clinic App — Complete Implementation Plan

A single-doctor clinic management app with online appointment booking, patient records, a daily scheduler, and WhatsApp reminders. Built in ~12 hours of class time using Cursor AI.

---

## 1. Product spec (what it does)

### Personas
- **Patient (public)** — visits the website, books an appointment, gets WhatsApp confirmation + reminder.
- **Receptionist** — sees today's list, checks patients in, reschedules.
- **Doctor** — sees own schedule, sees patient history, writes notes after visit.

### Core user stories (MVP for Week 1)
1. As a patient, I visit `clinic.local` and see the doctor's profile and available slots.
2. As a patient, I book a slot by entering my name, phone, and reason. I get a WhatsApp confirmation immediately.
3. As a patient, I get a WhatsApp reminder 1 hour before the appointment.
4. As a receptionist, I log in and see today's schedule. I can mark each appointment as `arrived`, `no_show`, `completed`.
5. As a doctor, I log in and see my patient list and per-patient history. I can add notes.
6. As an admin (doctor), I can block slots (e.g., "I'm on leave Friday afternoon").

### Out of scope for Week 1 (put on roadmap)
- Payments, prescriptions/e-Rx, insurance, multi-doctor, video calls, native mobile app, production hosting, HIPAA/DISHA compliance. *(Mention these exist — that's next-semester work.)*

---

## 2. Tech stack (chosen for readability in class)

| Layer | Choice | Why for this class |
|-------|--------|--------------------|
| Frontend | **Next.js 14 (App Router) + TypeScript + Tailwind CSS + shadcn/ui** | Cursor writes great Next.js; looks good out of the box |
| Backend | **Python FastAPI** | Readable syntax, auto-docs at `/docs` — wow factor |
| Database | **SQLite** (Day 1 morning only) → **Postgres** via docker-compose (Day 2+) → **Cloud SQL Postgres** (Day 4 deploy) | Shows the full progression from file → container → managed DB |
| ORM | **SQLAlchemy + Alembic** | Schema migrations story |
| Auth | **JWT** via `python-jose` + `passlib[bcrypt]` | Lets us teach AuthN vs AuthZ cleanly |
| Scheduler | **APScheduler** local → **Cloud Scheduler** in prod | Shows why serverless changes the pattern |
| Containers | **Docker** + `docker-compose` | Every service runs in a container from Day 2 onwards |
| Cloud | **GCP Cloud Run + Artifact Registry + Cloud SQL + Secret Manager + Cloud Scheduler** | One-command deploy, scales to zero, HTTPS free |
| WhatsApp | **Twilio WhatsApp Sandbox** | Free, works in 5 minutes |
| Dev tooling | **Cursor AI**, `uv`/`pip`, `pnpm`, `sqlite-browser` | |
| Running locally | `uvicorn` + `next dev` side-by-side | |

Alternative stacks mentioned (for concept coverage, not for building):
- **Backend:** Node.js/Express, Java Spring Boot, Go Fiber, Ruby on Rails
- **DB:** PostgreSQL, MySQL (SQL); MongoDB, Firestore (NoSQL); Redis (cache)
- **Frontend:** React (plain), Angular, Vue, Svelte

---

## 3. Architecture (the picture for slide 3)

```
  +-----------+        HTTPS/JSON        +---------------+
  |  Browser  | <----------------------> |   Next.js     |
  |  / Phone  |                          |   Frontend    |
  +-----------+                          +-------+-------+
                                                 |
                                                 | fetch()
                                                 v
                                         +---------------+
                                         |   FastAPI     |
                                         |   Backend     |
                                         +---+-------+---+
                                             |       |
                             SQLAlchemy ORM  |       |  APScheduler
                                             v       v
                                      +-----------+  +------------------+
                                      |  SQLite   |  |  Twilio WhatsApp |
                                      |  clinic.db|  |  (3rd-party API) |
                                      +-----------+  +------------------+
```

Explain this diagram every time you pause for a concept slide — it's your North Star.

---

## 4. Data model (SQL schema)

Keep it tiny. Five tables. Students can see the whole thing on one screen.

```sql
-- users: anyone who can log in (doctor, receptionist)
CREATE TABLE users (
  id INTEGER PRIMARY KEY,
  email TEXT UNIQUE NOT NULL,
  password_hash TEXT NOT NULL,
  full_name TEXT NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('doctor','receptionist','admin')),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- patients: people the doctor sees
CREATE TABLE patients (
  id INTEGER PRIMARY KEY,
  full_name TEXT NOT NULL,
  phone TEXT NOT NULL,        -- E.164, used for WhatsApp
  dob DATE,
  gender TEXT,
  notes TEXT,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- slots: bookable time windows the doctor offers
CREATE TABLE slots (
  id INTEGER PRIMARY KEY,
  start_time DATETIME NOT NULL,
  end_time DATETIME NOT NULL,
  is_blocked BOOLEAN DEFAULT 0, -- doctor on leave etc.
  UNIQUE(start_time)
);

-- appointments: a patient booked a slot
CREATE TABLE appointments (
  id INTEGER PRIMARY KEY,
  patient_id INTEGER REFERENCES patients(id),
  slot_id INTEGER REFERENCES slots(id),
  reason TEXT,
  status TEXT DEFAULT 'booked' CHECK (status IN
    ('booked','arrived','completed','no_show','cancelled')),
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- visit_notes: doctor's post-visit note
CREATE TABLE visit_notes (
  id INTEGER PRIMARY KEY,
  appointment_id INTEGER REFERENCES appointments(id),
  author_user_id INTEGER REFERENCES users(id),
  body TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

**Why this helps teaching:**
- `users` vs `patients` is the chance to explain "a patient is not a login user."
- The `CHECK` constraints are the chance to explain enums & validation.
- Foreign keys (`REFERENCES`) are the chance to draw the ER diagram on the board.

---

## 5. REST API surface

Auto-documented at `http://localhost:8000/docs` (show this in class — guaranteed wow).

| Method | Path | Auth | What it does |
|--------|------|------|--------------|
| POST | `/auth/register` | public (dev only) | Create a staff user |
| POST | `/auth/login` | public | Returns JWT |
| GET | `/me` | any logged in | Current user info |
| GET | `/slots?date=YYYY-MM-DD` | public | Available slots |
| POST | `/appointments` | public | Patient books (creates patient if new) |
| GET | `/appointments?date=today` | receptionist/doctor | Today's schedule |
| PATCH | `/appointments/{id}` | receptionist/doctor | Update status |
| GET | `/patients` | doctor | List all patients |
| GET | `/patients/{id}` | doctor | Patient + history |
| POST | `/patients/{id}/notes` | doctor | Add visit note |
| POST | `/admin/slots/bulk` | admin | Generate slots for a week |
| POST | `/admin/slots/{id}/block` | admin | Block a slot |

Use `/docs` to teach *Swagger = free API playground*.

---

## 6. Scheduler / background jobs

Two APScheduler jobs running inside FastAPI:

1. **`send_reminders`** — every 5 minutes, find appointments starting within the next 60 ± 5 minutes and status=`booked`, send WhatsApp reminder, mark `reminder_sent=true`.
2. **`generate_slots_nightly`** — every night at 00:05, generate tomorrow's slots if not already generated.

Teaching moment: *"Your code does things on its own, even when no user clicks anything."*

---

## 7. WhatsApp integration (Twilio Sandbox)

- Sign up at twilio.com (free trial).
- Messaging → Try WhatsApp → join sandbox by sending `join <phrase>` to `+1 415 523 8886`.
- Get `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_FROM` (e.g. `whatsapp:+14155238886`).
- Message send code (Python):

```python
from twilio.rest import Client
client = Client(TWILIO_ACCOUNT_SID, TWILIO_AUTH_TOKEN)
client.messages.create(
    from_=TWILIO_WHATSAPP_FROM,
    to=f"whatsapp:{patient.phone}",
    body=f"Hi {patient.full_name}, reminder: Dr. Rao at {start.strftime('%I:%M %p')} today.",
)
```

In the free sandbox, every student must send `join <phrase>` from their own phone first. Have them do this during the Day 4 break. Budget: 10 minutes.

---

## 8. Pages & components (frontend)

Public:
- `/` — doctor profile + "Book appointment" CTA
- `/book` — choose date → see slots → fill name/phone/reason → confirm
- `/book/success` — confirmation screen

Staff (requires login):
- `/login`
- `/dashboard` — today's schedule (cards: patient name, time, status, actions)
- `/patients` — list with search
- `/patients/[id]` — profile + appointment history + notes
- `/admin/slots` — generate/block slots

Reusable components (shadcn/ui):
- `<SlotPicker />`, `<AppointmentCard />`, `<PatientRow />`, `<RoleGate role="doctor">`

---

## 9. Folder layout on disk

```
clinic-app/
├── backend/
│   ├── app/
│   │   ├── main.py              # FastAPI entry
│   │   ├── db.py                # SQLAlchemy engine + session
│   │   ├── models.py            # ORM models
│   │   ├── schemas.py           # Pydantic request/response models
│   │   ├── auth.py              # JWT + password hashing
│   │   ├── deps.py              # get_current_user, require_role
│   │   ├── routers/
│   │   │   ├── auth.py
│   │   │   ├── appointments.py
│   │   │   ├── patients.py
│   │   │   ├── slots.py
│   │   │   └── admin.py
│   │   ├── scheduler.py         # APScheduler jobs
│   │   └── whatsapp.py          # Twilio wrapper
│   ├── alembic/                 # migrations
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   ├── app/                     # Next.js App Router
│   │   ├── page.tsx
│   │   ├── book/page.tsx
│   │   ├── login/page.tsx
│   │   ├── dashboard/page.tsx
│   │   ├── patients/page.tsx
│   │   └── patients/[id]/page.tsx
│   ├── components/
│   ├── lib/api.ts               # fetch wrapper
│   ├── package.json
│   └── .env.local.example
├── README.md
└── .gitignore
```

Every file name on this tree shows up in a Cursor prompt in file §03.

---

## 10. Roles & permissions (for the RBAC lesson)

| Endpoint | patient (public) | receptionist | doctor | admin |
|----------|:-:|:-:|:-:|:-:|
| POST /appointments | ✓ | ✓ | ✓ | ✓ |
| GET /appointments?date=today | ✗ | ✓ | ✓ | ✓ |
| PATCH /appointments/{id} | ✗ | ✓ | ✓ | ✓ |
| GET /patients | ✗ | ✗ | ✓ | ✓ |
| POST /patients/{id}/notes | ✗ | ✗ | ✓ | ✓ |
| POST /admin/slots/bulk | ✗ | ✗ | ✗ | ✓ |

This table is literally your RBAC slide.

---

## 11. Non-functional notes (mention, don't build)

- **Input validation:** Pydantic catches this automatically → *"the backend never trusts the frontend."*
- **Rate limiting:** `slowapi` — mention in passing.
- **Logging:** `loguru` in backend, `console.log` is not logging.
- **Secrets:** `.env` file, never committed — teachable moment on day 3.
- **Time zones:** store UTC, render local. (Common bug; show once.)

---

## 12. Week 1 "done" definition

- [ ] Patient can book appointment on laptop/phone and immediately sees success page.
- [ ] WhatsApp confirmation arrives within 30 seconds.
- [ ] WhatsApp reminder arrives 1 hour before appointment (via Cloud Scheduler hitting `/api/cron/run-reminders`).
- [ ] Doctor logs in, sees today's schedule, clicks patient, sees history, adds note.
- [ ] `/docs` works and the class can call the API from Postman.
- [ ] Every student has the repo running on their own laptop (via `docker compose up`) by Thursday noon.
- [ ] **Every student has their own public `https://…run.app` URL** by Thursday 5:00 PM, and a billing alert set at $5.

See `14_week1_gcp_deployment_addendum.md` for the full GCP deployment plan and hands-on lab.
