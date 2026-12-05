# SPACE — Full-context handoff for a new chat (whole system)
Written Dec 5, 2026 by the planning chat. Paste this whole file into the new chat (or attach it). It is self-contained.

---

## 0. Instructions for the new chat (read first)
You are continuing a project with **the project leader** (the user). This file carries the **entire context of the system**: the plan, every decision, the repos, the workflow, front end, back end and integration. The leader's immediate plan: build the back end (BE-1 and BE-2) in a new chat, starting by **re-checking the existing BE-1 work** against the plan (§7). Use this file for any other part of the system too.

1. **Attach these repos** (GitHub):
   - `jblloydg/SPACE-Private`: the leader's private repo. It holds the master rules (`CLAUDE.md`), the leader playbook (`.claude/CLAUDE.md`), `PRIVATE-NOTES.md` (decision history) and `docs/private/` (this file, the brainstorming record).
   - `jblloydg/SPACE-BE`: the back-end team repo, where back-end work belongs.
   - `vonptc/SPACE-BE`: a **public fork** by a member (Von Cabrera) that holds the existing BE-1 work (§6). Read-only for us.
   - Optional: `jblloydg/SPACE` (integration hub), `jblloydg/SPACE-FE` (front-end team repo).
2. **`CLAUDE.md` in SPACE-Private is the source of truth.** It has every rule, feature, table, endpoint, pattern and workflow. Sections that matter most for the back end: §3 roles, §4 business rules, §5 sign-in, §6 priorities, §9 patterns, §10 database, §11 sessions/cookies, §12 security, §13 REST API, §20 anti-bottleneck rules, §22 four-repo workflow.
3. **Don't re-ask decided questions.** Only the ❓ items in §9 of this file are open, and each has a default.
4. **Before any back-end building, do the BE-1 alignment audit (§7)** and get the leader's decisions on the conflicts.
5. Act as **planner/reviewer** (§4): write numbered Briefs for Claude Code, review its Reports, and keep `CLAUDE.md` §21 (status) current. Leader-only procedures (daily integration, release gate) are in `.claude/CLAUDE.md` of SPACE-Private.

---

## 1. The leader and how they work
- Project leader, all-rounder and integrator (same role they had on their earlier project, Find-IT). Builds mostly **through Claude Code in VS Code**; uses Claude chat for planning, review and documents.
- Prefers **short answers, simple tables, paste-ready prompts/messages**, and wants decisions written into the repo so new sessions never need re-explaining.
- Carried over from Find-IT and required for every version:
  - **two release repos**: shared + private
  - branches `main` / `release` / `stable` (+ `dev`)
  - changes flow **shared → private only**
  - every version ships a **report: changes, bug hunt, performance tests**
  - the **security guide** (private) is updated for every new security feature (method name + file/function)
  - tester accounts and secrets live **only** in the private repo
- Uses English; teammates sometimes write in Bisaya/Tagalog.
- AI use is allowed by the instructor; the group declares it anyway (AI Usage Disclosure in the docs). Every member must be able to explain the code they present.

---

## 2. Project snapshot
| Item | Value |
|---|---|
| Name | **SPACE: Scheduling Platform for Academic Classes and Events** |
| Full title | *SPACE: A Web-Based Class Schedule Tracking, Attendance, Room Reservation, and Petition Class Management System for the IT Program of DOrSU* |
| Scope | **IT Program only** (DOrSU, FaCET). The labs are plain rooms (the PCs don't work, no borrowable equipment), so **equipment and PC monitoring are out of scope**. |
| Version | **v1.0.0** |
| Team | 5 members: front-end pair (FE-1, FE-2), back-end pair (BE-1, BE-2), leader (L). Known names: JB, Rey, CJ, Von Cabrera (GitHub `vonptc`, did BE-1 work) + 1 more. Slot ↔ name mapping not recorded. |
| Stack | HTML5, CSS3, JavaScript (ES6), **PHP 8 (OOP, MVC)**, **MySQL 8**, Bootstrap 5, Chart.js, Composer, XAMPP. Syllabus languages: HTML/CSS/JS/PHP. |
| APIs | Google OAuth 2.0, Google Calendar (one shared calendar via service account), Google Sheets, Brevo (email), Nager.Date (PH holidays), Google reCAPTCHA, plus our own REST API with API keys |
| Deadlines | Proposal defense **Dec 3** (done) · **Database final Dec 15** · Final submission + defense **Dec 21** (Google Drive by 11:59 PM) |
| Status (Dec 5) | Proposal presented Dec 3 (instructor approval ❓ not recorded). No code in the team repos. Existing BE-1 work only in Von's fork (§6). No front-end code found. |

### Instructor's final requirements (verbatim)
1. Apply the three categories of Design Patterns: Creational, Structural, and Behavioral.
2. Design and implement well-structured API endpoints with CRUD operations.
3. Implement API integration, authentication (e.g., API Keys or OAuth), and security best practices.
4. Demonstrate PHP session and cookie management, including setting, storing, and retrieving data.
5. System Documentation (PDF/DOCX): name, purpose & objectives, description & users, tech stack, DBMS (MySQL), APIs & purposes.
6. ERD (complete database design).
7. Screenshots of every page.

### Objectives as presented (Dec 3)
1. Accurate, always-updated personal class schedule students can view and download.
2. Batch advisers assign subjects to sections; teachers claim them.
3. Conflict-safe room reservation with queue, anonymous release and a clear overwrite record.
4. Attendance to confirm who belongs to each subject.
5. Demand for petition/summer classes, turning approved petitions into scheduled classes.
6. **Keep students and faculty informed through email and in-app notifications** when classes, rooms or petitions change. (The leader chose this over "reports for the Program Head"; reports stay as an admin dashboard feature.)

---

## 3. Business rules of the system (summary of CLAUDE.md §3–§5)
**Roles** (a user can have several; `user_roles`): Student · Mayor · Faculty (Teacher) · Batch Adviser · Program Head · Admin.

**Terms and sections**
- A term = school year + semester or summer.
- Sections are **recreated every term**.
- Section code: **1st/2nd year = `IT` + year + letter**; **3rd/4th year = `IT` + pre-elective + year + letter**.
- Pre-electives **BAN, MGD, MMD** are an admin-managed list, never hard-coded.
- The pre-elective is **picked manually** (no pattern); the generated code is **editable**; unique per term.
- **Never use the leader's real example codes in seed/sample data**; use generic placeholders.

**Offerings and claiming**
- Offering = subject × section × term. The batch adviser decides which section owns which subject.
- Teachers **freely claim** an offering. Default: first claim wins, and the adviser/admin can reassign.

**Weekly default schedule**
- An offering's meeting slots (Lecture/Lab, room, weekday, start/end) repeat weekly until changed or the term ends.

**Joining**
- Regular student = whole section; irregular = individual offerings from any sections.
- **Confirm:** batch adviser, the offering's teacher, or the section's **mayor**.
- **Remove:** batch adviser or teacher only (**not the mayor**).
- **No personal conflict check** for students.

**My Schedule** (central feature): built automatically; day/week; download as image/PDF (Should-have).

**Anonymous release**
- A teacher releases one week's slot. The public sees **Available** with **no teacher name**.
- **No notification is sent.** Whoever checks sees **"There's no class in this hour."**
- The Program Head sees only anonymous totals.

**Rooms and reservations**
- Vacant Room Finder.
- Reservation types: make-up, special class, defense, review session, org activity.
- Conflict check: **room + teacher + section** must all be free.
- Booking rules: hours, lead time, max duration.
- Status flow: Pending → Approved/Rejected → Completed, or Cancelled/Overwritten.
- Holidays come from Nager.Date **synced into `blocked_dates`**, plus admin blocks and class suspensions (which auto-cancel and notify).

**Queue:** queue on a taken slot; the first in line gets it when it's released or cancelled.

**Overwrite** (important: see the audit, §7)
- A **teacher takes a booked room** (e.g., the owner forgot to release it). No approval needed, because teachers are trusted.
- Show **"Overwritten by [Name]"**; the **original owner stays visible**; notify them; write to the audit log.
- The Program Head resolves disputes and can undo (**Command** pattern).
- **An overwrite cannot be overwritten directly**: a new request on the overwritten slot is required, and the full chain stays visible.

**Concurrency**
- Show **"[Name] is claiming this room…"**.
- **First come, first served:** the first request gets the transaction lock; others are cut off until it finishes.
- Implementation: InnoDB transaction + `SELECT … FOR UPDATE` + a `slot_locks` row with a short expiry (60–120 s), and a unique constraint so a slot can't have two active bookings.

**Attendance** (v1.0.0)
- Manual roll call by the teacher. Default statuses: Present/Absent/Late/Excused.
- Future version: one **account-level QR** per student, scanned by the teacher/mayor.

**Petitions**
- Students petition a subject with their available times. Clustering groups them by subject, then by overlapping availability, to find the best slot.
- An admin-set minimum moves a petition to Threshold Reached → Program Head opens it → teachers claim (Program Head confirms) → scheduled through the normal conflict check → petitioners notified.
- Flow: Open → Threshold Reached → Opened → Faculty Assigned → Scheduled → Closed/Cancelled.
- Demand only, **not enrollment**.

**Sign-in and profile**
- **Google sign-in only** (default), with the **school domain enforced on the server**.
- Profile fields: Last/First/Middle (+ suffix, "no middle name"), auto-formatted as `Last, First M.` and `First M. Last`.
- **Student ID**: self-declared, unique, format checked.

**Notifications:** Brevo email + in-app bell + announcements (Observer).

**Sessions/cookies to demonstrate**
- Session: user, active role, profile step, form progress, flash, CSRF.
- Cookies: remember-me (hashed token), theme, last-viewed rooms, preferred timetable view.

**Security**
- Server role checks everywhere, prepared statements, output escaping, CSRF.
- `session_regenerate_id` on login, validation, rate limiting, audit log.
- **API keys** (hashed, per-key permissions) for the REST API.
- reCAPTCHA; `.env` never committed; opaque IDs in URLs/QR.

**Design patterns (planned)**

| Category | Pattern | Where |
|---|---|---|
| Creational | Singleton | Database |
| Creational | Factory Method | UserFactory |
| Creational | Builder | ScheduleBuilder / ReservationBuilder |
| Structural | Adapter | external APIs |
| Structural | Facade | ReservationService, EnrollmentService |
| Structural | Decorator | middleware |
| Behavioral | State | reservation, petition and join-request status |
| Behavioral | Observer | notifications |
| Behavioral | Strategy | reservation rules, conflict checks, best slot |
| Behavioral | Command | overwrite + undo |

**Minimum demo path** (never cut):
1. Sign in → profile
2. Join a section → confirm
3. My Schedule (incl. "no class in this hour")
4. Reserve a room → queue/overwrite with the chain visible
5. Attendance
6. Basic admin dashboard

**Cut order if time runs short:**
1. Should-have extras
2. Smart alternatives / change highlights
3. Sheets export
4. Petition polish
5. Calendar sync

---

## 4. Repos and workflow (CLAUDE.md §15, §20, §22)
| Repo | Who writes | Purpose |
|---|---|---|
| `jblloydg/SPACE-FE` | FE pair | Front-end work |
| `jblloydg/SPACE-BE` | BE pair (now: the leader with you) | Back-end work |
| `jblloydg/SPACE` | Leader only | Integration hub, releases (`main`, `release`, `stable`, `dev`) |
| `jblloydg/SPACE-Private` | Leader only | Hub code + private files and the playbook |

- **Flow:** team `feature/*` → team `dev` → team `main` (handover) → SPACE `integrate/<date>` → `dev` → `release` → `main`/`stable`, then sync SPACE-Private. **Never reverse it.**
- All four repos share one history (baseline commit `564825a`, latest docs `986ec8e`), so merges are clean. Never force-push or re-initialize.
- **Anti-bottleneck rules** (§20):
  - contract first (`docs/api/contracts/<module>.md`) and mock JSON for the front end
  - standard envelope `{ok,data,meta}` / `{ok:false,error:{code,message,fields}}`
  - every external API behind an interface with a **Fake** (`.env` drivers: `AUTH_DRIVER=dev|google`, `MAIL_DRIVER=fake|brevo`, `CALENDAR_DRIVER`, `SHEETS_DRIVER`, `HOLIDAY_DRIVER`, `RECAPTCHA_DRIVER`)
  - **dev-only login** (only `APP_ENV=local` + `AUTH_DRIVER=dev` + localhost requests; refuses to boot in production)
  - **BE-1 owns all migrations** (numbered, append-only)
  - one routes file per module
  - early shared seed data
  - small PRs with peer review
  - `// INTEGRATION:` markers
- **Leader-only files:** `app/Adapters/**`, `public/index.php`, `composer.json`, `.env.example`, `.gitignore`, `.github/**`, `CLAUDE.md`, `README.md`, `docs/planning/**`.
- **Repo visibility:** SPACE, SPACE-FE and SPACE-BE are **public** on GitHub (the plan said private; fine as long as no secrets). SPACE-Private must stay private.
- **Briefs and reports:** Claude chat writes numbered Briefs; Claude Code returns Reports in the §17 format (summary, files, patterns, endpoints, DB changes, bug hunt, performance tests, security guide entries, known issues, questions, screenshots needed). Both are stored in SPACE-Private `docs/private/briefs|reports/`.
- Local dev: XAMPP, clone into `C:\xampp\htdocs\`. Google OAuth works on `http://localhost`, but **not on LAN IPs** (use ngrok or hosting for a phone demo). MySQL everywhere, including if hosted.

---

## 5. Scope per part (whole system)
**FE-1 (UI/UX lead, student and mayor pages)**
- Figma style guide and prototype; base layout, design system, light/dark theme; responsive (percentage/relative sizes)
- Pages: Google sign-in; first-login profile; **My Schedule** (day/week, "There's no class in this hour", change badges) + **download as image/PDF**; join requests (regular/irregular) + My Requests; Vacant Room Finder + room page; petitions (browse, sign, availability); My Attendance; notifications bell/page; announcements; settings (theme, preferred view)
- Mayor: pending join requests with **Confirm only**
- Screenshots of every student/mayor page

**FE-2 (staff pages, shared JS)**
- `api.js` (one fetch wrapper, envelope handling, CSRF header, **`USE_MOCKS` switch**); shared tables, modals, toasts, timetable grid; Chart.js
- Faculty: timetable, claim offerings, meeting-slot editor, release slot, reservations (types, conflicts/suggestions, queue, overwrite with chain), **"[Name] is claiming this room…" indicator** (polls the lock endpoint), attendance roll call, enrolled list (remove), join confirmations
- Batch Adviser: section manager with the code builder, assign subjects to sections, reassign claims, confirm/remove
- Program Head: approvals, petition demand dashboard (open class, confirm claim), overwrite disputes (chain, undo), anonymous statistics
- Admin: terms, pre-electives, rooms, subjects, users and roles, blocked dates and suspensions, Google Sheets import/export, settings, API keys, dashboard charts
- Screenshots of every staff page

**Front-end status (Dec 5):** nothing pushed to `jblloydg/SPACE-FE` and no forks found. The only UI so far: two wireframes in the proposal deck (My Schedule on a phone; Reserving a room) and Von's minimal PHP views (login, profile, `/demo/state`). Front-end work can start right away on mock JSON once contracts exist (convert Von's `docs/API.md` into per-module contracts).

**Leader (L): integration**
- Scaffold additions, **external adapters (real + fake)**, Observer/notification wiring, glue code, fixes found while integrating
- Daily integration (back end first, then front end), the minimum demo path, milestone reports, security guide, documentation compilation (incl. AI disclosure), release gate, defense lead
- Accounts to set up: Google Cloud (External/Testing consent screen with test users, OAuth web client with a localhost redirect URI, service account, Calendar + Sheets APIs, shared calendar), Brevo verified sender, reCAPTCHA keys (add `localhost`)

### Back-end scope (detail)
**BE-1 (Database & core)**
- **All migrations** and seed data; ERD (MySQL Workbench, final by **Dec 15**)
- Database Singleton; Session/Cookie/CSRF helpers; validation
- Google login flow + domain check; profile + name formatting + student ID; remember-me
- Roles + `user_roles` + UserFactory
- Terms, pre-electives, sections (code builder), subjects, offerings, claiming, join requests (confirm rules), enrollments (remove rules)
- ScheduleBuilder (My Schedule data)
- Attendance; audit log
- REST CRUD for those resources + `GET /students/{id}/schedule`

**BE-2 (Scheduling engine & API)**
- Router/Request/Response, middleware as Decorators (auth, role, CSRF, rate limit, logger)
- **API key system** (create, hash, revoke, permissions; checked on API calls) + Postman collection
- Rooms + Vacant Room Finder
- Meeting slots + weekly recurrence + teacher timetable
- Reservations: types (Strategy), conflict checks (Strategy), status (State), `ReservationService` (Facade)
- **Anonymous release**, **queue**, **overwrite (Command, chain, undo)**, **locking** with a "who holds the lock" endpoint
- Petitions + clustering (State, Facade)
- REST CRUD for those + `GET /faculty/{id}/schedule`

**Leader, during integration:** external API adapters (real + fake), Observer wiring, glue code, fixes.

---

## 6. Existing BE-1 work (Von Cabrera, fork `vonptc/SPACE-BE`)
- **Where:** `https://github.com/vonptc/SPACE-BE`, branch `main`, head `b5e9b8d`. Public fork of `jblloydg/SPACE-BE`, based on our commit `564825a` (one docs commit behind `986ec8e`).
- **How:** 4 commits on Dec 3 (04:11–05:04 +08), three of them "Add files via upload" (GitHub web upload). No branch, no PR, nothing in `jblloydg/SPACE-BE`.
- **Size:** about **98 files, 8,600 lines**. All PHP files pass `php -l`. Nothing was executed during review.
- **Contents:**
  - **Database:**
    - migrations `001_identity`, `002_rooms_be2_draft`, `003_academic`, `004_attendance_audit`, `005_facilities_be2_draft`
    - `database/migrate.php`, `database/import.php` + CSV templates, `seeds/001_seed.sql`, full dump `database/space_db.sql`
    - about 29 tables: users, roles, user_roles, remember_tokens, settings, rooms, room_photos, terms, pre_electives, student_profiles, sections, subjects, offerings, meeting_slots, join_requests, enrollments, attendance_sessions, attendance_records, audit_logs, slot_releases, overwrites, reservations, reservation_queue, slot_locks, blocked_dates, petitions, notifications, api_keys, migrations
  - **Core (`app/Core`):** Auth, Controller, Cookie, Csrf, Database (Singleton, well commented), Env, HttpException, Request, Response, Router, Session, Validator, View
  - **Auth:** `app/Auth/GoogleAuthAdapter.php` + `IdentityProviderAdapter.php` (Adapter). The server re-checks the domain in `LoginService` (`SCHOOL_EMAIL_DOMAIN`).
  - **Domain:** `User`, `UserFactory` (Factory Method), role classes for all 6 roles
  - **Services:** Attendance, AuditLogger, Claim, Enrollment, JoinRequest, Login, NameFormatter, Profile, RememberMe, Schedule/ScheduleBuilder/ScheduleDirector (Builder), Scope, SectionCodeGenerator, Settings
  - **API controllers (`/api/v1`):** attendance records/sessions, audit log, enrollments, join requests, me, meeting slots, offerings (claim/unclaim), pre-electives, sections (+ preview-code), settings, student schedule, subjects, terms, users
  - **Web:** Auth, Profile, and **`/demo/state`** (a page that shows session and cookies for the defense: a nice touch)
  - **Docs:** `docs/API.md`, `docs/DEFENSE_NOTES.md` (pattern explanations), `docs/erd/erd_full.mmd` (Mermaid ERD), `docs/tools/generate_erd.php`
  - **Other:** `tests/api_smoke_test.php`, `config/routes.php` (single file, 95 lines), root `.htaccess`, `composer.json`, `public/index.php`
- **Quality:** good structure and comments, prepared statements, a real Singleton, Factory, Builder and Adapter, sessions and cookies done. **It covers almost all of BE-1 plus part of the scaffold.**

---

## 7. BE-1 alignment audit: re-check against the leader's plan
Mark each: keep / change / leader decides.

| # | Finding | Plan says | Suggested action |
|---|---|---|---|
| 1 | Work lives in a personal public fork via web uploads; no branch/PR | Work in `jblloydg/SPACE-BE` on `feature/*`, PR into `dev` | Bring it in: fetch the fork, create `feature/be-core` in SPACE-BE from it, open a PR into `dev`. The history matches, so the merge is clean. |
| 2 | **Overwrite means something different.** Their `overwrites` table = a per-date change of a meeting slot's room/time (`new_room_id`, `new_start_time`, `approved_by`) | Overwrite = a teacher **takes a booked room**, "Overwritten by [Name]", original owner visible, **chain** (`previous_overwrite_id`), Program Head undo, no overwrite-of-overwrite | **Leader decides.** Their table is really a "schedule change / move" (useful, e.g. "Room changed from X to Y"). Keep it under another name (e.g. `slot_changes`), and have BE-2 build the real `overwrites` table per the plan. `ScheduleBuilder` reads their columns, so update it too. |
| 3 | `slot_releases.released_by` stores who released | Release is **anonymous** publicly; Program Head sees totals only | OK to store for the audit, but **never expose** it in any API/UI. Add a test. The leader may prefer not storing it. |
| 4 | Response format `{data, meta}` / `{error:{message,details}}` | `{ok, data, meta}` / `{ok:false, error:{code,message,fields}}` | Leader decides: adopt theirs (update CLAUDE.md §20-A) or change theirs. **Recommend adopting theirs plus an `ok` field and an error `code`**: a small change. |
| 5 | **API keys not used.** The API uses the session; `api_keys` table exists (prefix + SHA-256 hash + scopes) but nothing checks keys | API-key auth on the REST API (final requirement #3) | BE-2: add API-key middleware (Decorator). Session for the website, keys for external/Postman calls. |
| 6 | No Fake adapters, no `.env` drivers, no **dev-only login** | §20-B/C | Add during the scaffold/adapter work (leader). |
| 7 | Single `config/routes.php` | One routes file per module (`app/Routes/*.php`) | Split now, before BE-2 adds many routes (avoids merge conflicts). |
| 8 | Folder layout differs: `app/Auth`, `app/Domain`, `config/`, `docs/API.md` | `app/Adapters/{Contracts,Fake}`, `app/Patterns`, `docs/api/contracts/` | Leader decides. **Recommend keeping their layout** and updating CLAUDE.md §16 (move adapters under `app/Adapters` only). |
| 9 | Touched leader-only files: `composer.json`, `public/index.php`, root `.htaccess` | Leader-only | Accept them as the scaffold base (the leader reviews). |
| 10 | Env var `SCHOOL_EMAIL_DOMAIN` | `.env.example` has `ALLOWED_EMAIL_DOMAIN` | Pick one name (suggest `SCHOOL_EMAIL_DOMAIN`) and update `.env.example`. |
| 11 | Migrations `001_…` (3 digits); BE-2 tables drafted in `002`/`005` marked "BE-2 replaces this file" | `NNNN_` numbering; BE-1 owns migrations; append-only | Fine. Keep 3 digits. BE-2 changes go in new migrations (no edits once on `dev`). |
| 12 | `database/space_db.sql` full dump **and** migrations | Migrations are the source | Keep the dump only as a generated export (for phpMyAdmin import/ERD); regenerate it from migrations. |
| 13 | Seeds use `IT1A`, `IT1B`, `ITBAN3A` | Generic placeholders, never the leader's example codes (`IT1A` was one of them) | Minor. Change to clearly fake codes if the leader cares. |
| 14 | ERD is Mermaid (`erd_full.mmd`) | MySQL Workbench ERD for submission (Dec 15) | Generate in Workbench from the final schema. |
| 15 | Attendance: check statuses and who may take it; unclaim only before attendance exists | Teacher only; P/A/L/E | Verify in `AttendanceService`. |
| 16 | Meeting slots: who sets room/time? Their API lets the **adviser/Program Head/Admin** write slots | Default: the claiming teacher sets them, plus admin Sheets import | Leader decides (open question). |
| 17 | Reservations, queue, locking, petitions logic | BE-2 | Not built yet (tables drafted only). |
| 18 | Contracts | `docs/api/contracts/<module>.md` before coding, for the front end's mocks | Convert `docs/API.md` into per-module contracts (or point the FE pair to it) so the front end can start. |

Also verify:
- **CSRF** on all unsafe methods; `session_regenerate_id` on login.
- **Remember-me** token hashed.
- Cookie flags (HttpOnly, SameSite).
- **Role checks** on every endpoint.
- Mayor can confirm but not remove.
- First claim wins (unique/locking).
- Section code unique per term and editable.
- Student ID unique.
- No secrets committed.
- Smoke test runs on a fresh XAMPP.

---

## 8. What still has to be built
**Back end**
1. **Integrate Von's BE-1** into `jblloydg/SPACE-BE` (after the audit fixes).
2. **Scaffold additions** (leader-level): fake adapters + drivers, dev-only login, envelope tweak, per-module routes, API-key middleware hook.
3. **BE-2 modules:**
   - rooms + vacant finder
   - reservations (types, conflicts, State, Facade)
   - anonymous release
   - queue
   - overwrite with Command/chain/undo
   - locking + lock-holder endpoint
   - petitions + clustering
   - API keys
   - Postman collection
4. **Notifications** (Observer + Brevo/fake + in-app bell), blocked dates/holiday sync (Nager.Date → `blocked_dates`), Calendar/Sheets adapters (leader).
5. **ERD final (Dec 15)**, migrations frozen for the database deadline.
6. Hand contracts to the FE pair as each module is agreed.

**Front end**
1. Figma screens (key screens first: login, My Schedule, Vacant Room Finder, reservation with queue/overwrite, attendance, an admin screen).
2. Base layout, theme and `api.js` with mocks.
3. Pages per §5, built on mock JSON, then switched to the real API during integration.
4. Screenshots of every page for the documentation.

**Leader / integration**
1. Bring Von's BE-1 into `jblloydg/SPACE-BE`, then into SPACE `dev`.
2. Adapters, fakes, dev-only login; account setup.
3. Daily integration + minimum demo path; milestone reports.
4. Documentation (PDF/DOCX), ERD check, demo hosting decision, rehearsal, release gate → `v1.0.0` (Dec 21).

---

## 9. Open questions (defaults apply until answered)
1. Slot ↔ member names.
2. Who sets room/day/time per offering. Default: the claiming teacher, plus admin Sheets import. (Von's code: adviser/PH/admin.)
3. Two teachers claiming. Default: first wins; adviser/admin reassign. (Von: implemented first-wins.)
4. Lecture/lab with different teachers. Default: one teacher, multiple slots.
5. Batch adviser scope: per year level or per year + pre-elective?
6. Attendance by the mayor too? Default: no. Statuses P/A/L/E.
7. Email/password login. Default: Google-only.
8. Milestone tags. Default: `v1.0.0-alpha.1` scaffold+auth → `alpha.2` sections/joins/My Schedule → `beta.1` rooms/reservations/queue/overwrite/attendance → `rc.1` petitions/APIs/reports → `v1.0.0` (Dec 21).
9. Demo hosting: localhost / ngrok / hosting.
10. Instructor approval of the proposal (presumed OK unless the leader says otherwise).
11. **New from the audit:** the overwrite-table conflict (§7 #2), the response envelope (#4), folder layout (#8), and `released_by` storage (#3).

---

## 10. Other context from the planning chat
- **Proposal deck** ("SPACE — Project Proposal", a Claude Slides artifact). 14 slides:
  - cover, team, problem, purpose, objectives, what SPACE does, six roles, how it works
  - tech stack, APIs, requirements, two wireframes, thank you
  - The leader edited it (objective 6 → notifications; AI row says "Claude").
  - Presenters: slides 1–2 and 14 whole group · 3–4 FE-2 · 5–6 leader · 7–8 BE-1 · 9–11 BE-2 · 12–13 FE-1.
- **Q&A lines prepared:**
  - Languages = the syllabus four + MySQL required; Bootstrap/Chart.js are CSS/JS libraries.
  - All external APIs need internet, but SPACE itself runs locally, with fakes and the DB holiday copy as offline fallbacks.
  - API keys: *"programs must send a key; no or wrong key = rejected; admin creates/revokes keys; stored hashed; Google sign-in is for people, API keys for programs."*
- **Files in SPACE (shared):** `docs/planning/`
  - `SPACE-Role-Assignments.md`
  - `SPACE-Member-Prompts.md` (one paste-ready prompt per slot)
  - `SPACE-Master-Prompt-Short.md`
  - `COMMUNICATION.md` (group-chat templates `[UPDATE]` `[BLOCKED]` `[HANDOVER]` `[CONTRACT]` `[DECISION]`, GitHub issue templates, AI session rules: start with "Follow CLAUDE.md", end with a §17 Report pasted into the PR)
  - `.github/pull_request_template.md`
  - `.github/ISSUE_TEMPLATE/*`
  - `docs/api/contracts/_template.md`
- **Files in SPACE-Private:**
  - `.claude/CLAUDE.md` (leader playbook: integration routine + checklist, release procedure, **release gate** for v1.0.0, Brief 00 spec)
  - `PRIVATE-NOTES.md` (decision history, release log, secrets policy)
  - `SYSTEM-AND-SECURITY-GUIDE.md`
  - `accounts.md` (template)
  - `docs/private/` (brainstorming record, briefs/, reports/, this file)
- **Claude Project "S"** has copies of earlier handoff docs; **the repos are the source of truth**.
- The leader's earlier project, **Find-IT**, is unrelated. Only its workflow rules carry over.

---

## 11. Suggested first steps in the new chat (back-end-first plan)
1. Attach the repos (§0), read `CLAUDE.md` + `.claude/CLAUDE.md` in SPACE-Private.
2. Go through the **§7 audit** with the leader; get decisions on #2, #4, #8, #3 and #16.
3. Write **Brief 01 – Bring BE-1 in**: import the fork into `jblloydg/SPACE-BE` `feature/be-core`, apply the agreed fixes (envelope, env name, per-module routes, released_by never exposed, rename the schedule-change table if decided), run the smoke test, open a PR into `dev`, and produce a Report.
4. Update `CLAUDE.md` (§16 folder layout, §20-A envelope, §10 tables) to match the accepted code; sync all repos (shared → private).
5. Write **Brief 02 – Scaffold additions** (fake adapters, drivers, dev-only login, API-key middleware).
6. Then **BE-2 briefs** in build order: rooms + vacant finder → reservations + conflicts → release + queue → overwrite + locking → petitions → notifications wiring. Write each module's contract first for the FE pair.
7. Lock the schema and ERD by **Dec 15**.
8. In parallel, get the FE pair started: send them the contracts/`docs/API.md`, their prompts from `docs/planning/SPACE-Member-Prompts.md`, and ask for a Figma link and an `[UPDATE]`.
