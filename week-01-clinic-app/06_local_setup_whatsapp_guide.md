# Local Setup + WhatsApp (Twilio Sandbox) — Step-by-Step

> This is the cheat sheet the trainer uses **the night before Day 1** to make sure the demo runs smoothly, and the handout given to students on **Day 5** so everyone gets the app running on their own laptop.

---

## 1. Prerequisites (install once)

Works on Windows, macOS, and Linux. Windows users: run commands in PowerShell or WSL2.

| Tool | Version | Check | Install |
|------|---------|-------|---------|
| Node.js | 20+ | `node -v` | https://nodejs.org (LTS) |
| pnpm | 9+ | `pnpm -v` | `npm i -g pnpm` |
| Python | 3.11+ | `python --version` | https://python.org |
| Git | any | `git --version` | https://git-scm.com |
| Cursor | latest | open it | https://cursor.com |
| SQLite viewer | any | — | https://sqlitebrowser.org |
| A Twilio account | — | — | https://twilio.com (free trial) |
| A smartphone with WhatsApp | — | — | you already have one 🙂 |

---

## 2. Get the code

```bash
git clone https://github.com/<your-org>/clinic-app.git
cd clinic-app
```

(During Week 1 the trainer will push the repo each evening. Students pull `main` each morning.)

---

## 3. Backend — run locally

```bash
cd backend
python -m venv .venv
# macOS/Linux:
source .venv/bin/activate
# Windows PowerShell:
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
cp .env.example .env
# open .env in Cursor, fill Twilio keys (see Section 5)

uvicorn app.main:app --reload --port 8000
```

You should see:
```
INFO:     Uvicorn running on http://127.0.0.1:8000
INFO:     Application startup complete.
```

Open `http://localhost:8000/docs` — **this is the Swagger page**. Show the class on Day 2.

Default doctor seed account:
- email: `doctor@clinic.local`
- password: `drRao@123`

Reset demo data any time:
```bash
python seed.py --reset
```

---

## 4. Frontend — run locally

Open a **second terminal** (keep the backend running):

```bash
cd frontend
pnpm install
cp .env.local.example .env.local   # sets NEXT_PUBLIC_API_URL=http://localhost:8000/api
pnpm dev
```

Open `http://localhost:3000`. The clinic landing page should appear.

---

## 5. Twilio WhatsApp Sandbox (free, 5 minutes)

### 5.1 Sign up
- Go to https://twilio.com and sign up with email.
- Verify your own phone number.

### 5.2 Open the sandbox
- In the Twilio console: **Messaging → Try it out → Send a WhatsApp message**.
- You'll see a number (e.g. `+1 415 523 8886`) and a phrase like `join able-giraffe`.

### 5.3 Join from your phone
- Open WhatsApp on your phone.
- Send `join able-giraffe` (your phrase) to `+1 415 523 8886`.
- Twilio replies: "You're connected."

### 5.4 Get your credentials
- Twilio Console → **Account Info**:
  - `ACCOUNT_SID`
  - `AUTH_TOKEN`
  - `WHATSAPP FROM` = `whatsapp:+14155238886` (the sandbox number with `whatsapp:` prefix)

### 5.5 Put them in `backend/.env`
```
TWILIO_ACCOUNT_SID=ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_AUTH_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
TWILIO_WHATSAPP_FROM=whatsapp:+14155238886
CLINIC_TIMEZONE=Asia/Kolkata
SECRET_KEY=<any-long-random-string>
```

Restart the backend after editing `.env`.

### 5.6 Test immediately
With backend running and the doctor logged in (get a token from `/auth/login` in Swagger), call:
```
POST /api/admin/test-whatsapp?phone=+91XXXXXXXXXX
```
Your phone should ping in 2–5 seconds.

> **Sandbox limits:** Only phones that sent `join <phrase>` can receive messages. Every student must join from their own phone during the Day 4 break.

---

## 6. End-to-end live demo checklist (Friday)

Run through this **before** the Friday show. 10 minutes.

- [ ] Backend starts without errors.
- [ ] Frontend builds without errors (`pnpm build` ok).
- [ ] `/docs` loads and shows all endpoints.
- [ ] Home page loads at `localhost:3000`.
- [ ] "Book Appointment" → pick date → see slots → fill form → submit → success page.
- [ ] Your phone gets the confirmation WhatsApp.
- [ ] Log in as doctor → dashboard shows the booking.
- [ ] Click patient → see their profile + new appointment.
- [ ] Create a test appointment at `now + 62 min` → wait 5 min → reminder arrives on WhatsApp.
  *(Or hit the dev-only `/admin/run-reminders-now` endpoint.)*

If any checkbox fails: **see the troubleshooting section**, then ask on Cursor.

---

## 7. Troubleshooting

### Port already in use
```bash
# macOS/Linux
lsof -i :8000          # find pid
kill -9 <pid>
# or just:
uvicorn app.main:app --reload --port 8001
```

### CORS error in browser console
Backend `main.py` must allow `http://localhost:3000`. If a student ran frontend on a different port (e.g. 3001), add it or start on 3000.

### Twilio "channel not found" / 21211
Phone not in E.164 (e.g. `9876543210` instead of `+919876543210`). Backend should reject at Pydantic level; if not, fix the form's validation.

### Twilio "phone has not opted in to the sandbox"
Student hasn't sent `join <phrase>` from their phone. Have them do it now.

### `pip install` fails on `bcrypt` / `cryptography`
Install build tools:
- **macOS:** `xcode-select --install`
- **Windows:** Install the "Build Tools for Visual Studio" (C++).
- **Ubuntu:** `sudo apt install build-essential libssl-dev libffi-dev python3-dev`.

### SQLite file locked
Close DB Browser for SQLite. Only one writer at a time.

### JWT error: "Signature has expired"
Token expired (default 60 min). Log in again.

### Next.js: "Module not found: Can't resolve '@/components/Header'"
Path alias mismatch. In `tsconfig.json` make sure:
```json
"paths": { "@/*": ["./*"] }
```

### WhatsApp messages not arriving but API returns 200
- Check Twilio Console → Messaging → Logs. Look for error reason.
- Free sandbox re-join: session expires after 3 days. Resend `join <phrase>`.

### Scheduler not firing reminders
- Make sure appointments exist within the 55–65 min window *from server time, in UTC*.
- Check server logs — APScheduler logs each fire.
- Quick test: hit `POST /admin/run-reminders-now`.

---

## 8. What each student leaves with

- [ ] The clinic-app repo cloned on their laptop
- [ ] Backend + frontend running
- [ ] Twilio sandbox joined on their phone
- [ ] A booking they made themselves, WhatsApp'd to their own number
- [ ] The `/docs` URL bookmarked
- [ ] Cursor installed and open
- [ ] Confidence that they can follow the Week 2 plan
