# Activities, Quizzes, and Q&A Bank

Use these to break up theory, reinforce concepts, and anticipate the hard questions.

---

## A. Classroom activities

### Activity 1 — "Prompt-to-Screen" (Day 1, 10 min)
Show three screenshots of landing pages. Read out three Cursor prompts. Teams of 3 match prompt → screenshot.
**Teaches:** prompt-specificity. *"Use a warm, calm color palette"* produces a very different result than *"Make it pop!"*

### Activity 2 — Whiteboard the data model (Day 2, 15 min)
You draw 5 empty boxes titled **User, Patient, Slot, Appointment, VisitNote**. Students shout out fields. You validate, laugh at outliers ("blood type of the doctor's cat — is that a field?"), end with the final schema.
**Teaches:** schema design is about *what must be remembered*.

### Activity 3 — "Which hat?" AuthN vs AuthZ (Day 3, 5 min)
Read scenarios; class shouts AuthN or AuthZ.
1. Typing your password → **AuthN**
2. Being blocked from a Slack channel → **AuthZ**
3. Using Google login to sign in → **AuthN**
4. Seeing only your own salary slip → **AuthZ**
5. Face ID on your phone → **AuthN**
6. Bank teller refuses to touch someone else's account → **AuthZ**
7. OTP on a card transaction → **AuthN**
8. Admin can delete users, you can't → **AuthZ**

### Activity 4 — "Status code speed round" (Day 3, 5 min)
30 seconds, class shouts numbers. Trainer reads fast.
- Deleted page you tried to open → 404
- Missed required field → 400
- Not logged in → 401
- Logged in but not allowed → 403
- Created a new appointment → 201
- Server on fire → 500

### Activity 5 — "Pizza tracker" role-play (Day 4, 10 min)
Assign roles: 1 Customer, 1 Waiter (API), 1 Kitchen (Backend), 1 Fridge (DB), 1 Delivery (Scheduler). Act out ordering a pizza. Freeze frames:
- *"This is sync — the customer is waiting."*
- *"This is async — the tracker notifies later."*

### Activity 6 — "Break my app" (Day 4, 15 min)
Give each student 5 minutes to try to break the running clinic app (enter weird phone, double-book, SQL-like input, etc.). Share findings. Trainer explains what defense Pydantic / constraints / auth gave us, and where gaps exist.
**Teaches:** real engineering is hostile-user mindset. Not demonic — careful.

### Activity 7 — "Explain it to your grandma" (Day 5, 15 min)
Pairs. One is the engineer, one is grandma. Engineer explains:
- What is an API?
- Why do we hash passwords?
- What is the cloud?
Swap. Then pick 3 best metaphors to share with class.
**Teaches:** you only understand something when you can explain it simply.

### Activity 8 — "Feature wish" (Day 5, 10 min)
Each student writes on a sticky note: "In Week 10, I want to build ____ for this app." Stick them on a board. Photo. Use them as capstone ideas later.

---

## B. Pop quizzes

Keep short — 5 questions, 3 minutes, immediate answers. Celebrate every correct guess with a tiny chocolate (seriously, bring chocolate).

### Quiz 1 — End of Day 1 (Frontend)
1. Frontend lives in your ______. *(browser/phone)*
2. The three core web languages are ______, ______, ______. *(HTML, CSS, JavaScript)*
3. Next.js is a framework on top of ______. *(React)*
4. The dining room in our restaurant analogy is the ______. *(frontend)*
5. True/False: Making a button blue is a backend change. *(False)*

### Quiz 2 — End of Day 2 (Backend + DB)
1. What does `GET` do? *(read)*
2. What does `POST` do? *(create)*
3. SQLite stores data in a ______. *(single file)*
4. JSON stands for ______ Object Notation. *(JavaScript)*
5. The Swagger page is at `/____`. *(docs)*

### Quiz 3 — End of Day 3 (Auth)
1. AuthN answers the question "_______?". *(who are you)*
2. AuthZ answers the question "_______?". *(what can you do)*
3. We store a ______ of a password, not the password. *(hash)*
4. The little badge your browser sends after login is a ______. *(JWT / token)*
5. Bob is a doctor, Alice is a receptionist. Bob can see all patients; Alice cannot. This rule is called ______. *(RBAC)*

### Quiz 4 — End of Day 4 (Scheduler + 3rd-party)
1. A job that runs on a timer is called a ______. *(cron / scheduled job)*
2. Twilio is a 3rd-party ______. *(API / service)*
3. Sending a reminder 1 hour before an appointment is an example of ______ work. *(asynchronous / background)*
4. "Works on my machine" is solved by ______. *(containers / Docker)*
5. AWS, GCP, Azure are all ______ providers. *(cloud)*

### Quiz 5 — End of Day 5 (whole week)
1. Name 3 layers of a web app. *(frontend, backend, database)*
2. SQL is strict; NoSQL is ______. *(flexible)*
3. Three places code runs in your life: dev, staging, ______. *(prod)*
4. Robots that run tests and deploy code = ______. *(CI/CD)*
5. What did we build this week? *(a fullstack clinic app with WhatsApp reminders)*

---

## C. Student Q&A bank (anticipated + answers)

### "Do I really not need to learn to code?"
You learn to *read* code, not write it. The way a movie critic doesn't operate cameras but knows what a bad edit looks like. In Week 5 we slow down and read the code Cursor generated. By Week 12 you can write small bits from scratch. You just don't need to start there.

### "If AI writes code, will software engineers lose their jobs?"
No — but *typing* engineers will. The engineers who thrive are the ones who understand the problem, the user, and the tradeoffs. AI is a superpower for people who think clearly. That's what this bootcamp teaches.

### "Which language should I learn first?"
The one you're using to solve a real problem today. We use Python (for backend) and TypeScript (for frontend) because they're the most employable and the most AI-friendly. Don't collect languages like Pokémon — go deep on one.

### "What's the difference between React and Next.js?"
React is a library for building UI components. Next.js is a framework *around* React that handles routing, server-rendering, and deployment. Like React is an engine; Next.js is a car built on top of it.

### "What's the difference between SQL and NoSQL — really?"
SQL: rigid schema, powerful queries, great for money/relationships. NoSQL: flexible shape, fast writes, great for chat/logs/caches. Most real apps use both. Don't pick a side.

### "Is Python slower than Java? Should we use Java?"
Python is slower per CPU cycle. But CPU is rarely the bottleneck — database and network are. Python wins on readability and speed-to-build. Java wins in banks and giant enterprises. We use Python here because it's friendlier to learn.

### "What is 'deploying'? How is it different from running locally?"
Running locally = the app is alive only on your laptop. Deploying = pushing the app to a cloud computer that's always on, reachable at a URL, seen by anyone. Deploying adds concerns: URLs, HTTPS, env vars, scaling, monitoring.

### "Do I need to learn Linux?"
Useful, not urgent. Enough to `cd`, `ls`, `cat`, `grep`, `ssh`. We'll add a Linux day in Week 13.

### "Will my age / non-tech background hold me back?"
Honest answer: the first 3 weeks are harder for you than for a CS graduate. After that, you have an unfair advantage — you've seen the *real business*, you talk to humans better, and you care about actual problems. Many of the best PMs, tech leads, and CTOs came from non-CS careers. You're not behind. You're early.

### "Is coding math-heavy?"
Most app dev is not. You need basic logic (if/else), comfort with simple algebra, and patience with error messages. The math-heavy corners (machine learning, graphics, cryptography) are optional specializations later.

### "What is Docker? Do I need it today?"
A lunchbox for your app. You don't need it Week 1. You'll love it by Week 13.

### "Why does my code work on Monday and break on Tuesday?"
Welcome. That's why we have Git (so you can go back), tests (so you know what broke), and environments (so you don't break it for users). Bugs are not moral failures — they're the job.

### "Is the cloud just 'someone else's computer'?"
Literally yes. And also: a massive catalog of rentable services (databases, queues, ML models, storage) you'd never build yourself. The "just" is hiding a galaxy.

### "Is this secure enough for a real clinic?"
No — and we're honest about it. A production clinic app needs: HTTPS everywhere, real authentication hardening, audit logs, encryption at rest, HIPAA/DISHA compliance, penetration testing, and legal review. We'll touch these in Weeks 9–12. This week, we're teaching concepts, not shipping to patients.

### "What should I put on my resume after this week?"
Absolutely nothing yet. After Week 24, your capstone project will be the resume. For now: enjoy the ride.

### "Can I use Cursor at my current job?"
Check with your employer about IP and data policies. Many companies now have approved AI coding tool lists. If yours doesn't, that's a good conversation to start — you might be helping them modernize.

### "How do I practice between classes?"
20 minutes a day beats 5 hours on Sunday. Rebuild a small thing from scratch in Cursor. Read one error message all the way through before Googling. Explain one concept out loud to someone who doesn't code.

### "What if I fall behind?"
Tell me. Day 1 of the week. Not Friday. We're here for exactly this.

---

## D. "Don't say this" list (common trainer mistakes)

- ❌ "Just" ("just add a hook here") — assumes prior knowledge
- ❌ "Simple" / "easy" — invalidates people struggling
- ❌ "Obviously" — almost never is
- ❌ "You should already know this" — they don't, by definition
- ❌ Typing in silence — narrate everything on screen
- ❌ "We'll cover it later" without writing it down — write it on the board so they feel heard
