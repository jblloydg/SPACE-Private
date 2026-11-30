# Handoff Notes — SPACE — Scheduling Platform for Academic Classes and Events (v1.0.0)

> Running record of every decision and input from the brainstorming session (Nov 30, 2026).
> This is the source for the final handoff to Claude Code. Status markers: ✅ decided · 🟡 leading/pending · ❓ open

---

## 1. Instructor requirements (verbatim from the user)

### Project Proposal Requirements
1. Form a group consisting of exactly 6 members.
2. Propose a user-friendly System Website Project that addresses an actual organizational need or problem.

**Presentation content**
1. System Name/Title – proposed name or title of the system and members' names.
2. Purpose and Objectives – purpose and specific objectives of the proposed system.
3. System Description and Intended Users – brief overview, main functions, intended users.
4. Technologies and Tools (Tech Stack) – programming languages, frameworks, databases, development tools.
5. Integrated APIs and Their Purposes – APIs to be integrated and their intended functions.
6. Prototype Design – initial interface design, wireframes, or interactive prototype.

### Final Project Requirements
1. Apply the three categories of Design Patterns: Creational, Structural, and Behavioral.
2. Design and implement well-structured API endpoints with CRUD operations.
3. Implement API integration, authentication (e.g., API Keys or OAuth), and security best practices.
4. Demonstrate PHP session and cookie management, including setting, storing, and retrieving data.
5. System Documentation (PDF or DOCX): system name; purpose and objectives; brief description and intended users; tech stack; DBMS (MySQL) applied; APIs integrated and their purposes.
6. Entity Relationship Diagram (ERD) – complete database design.
7. System Screenshots – every page of the developed website.

- No separate rubric has been shared; the list above is everything the instructor gave.
- Instructor said in a call: **AI use is allowed.** Group decided to declare it anyway (AI Usage Disclosure section in the docs).

### Deadlines (from CJ's planning doc; section assumed IT3E — ❓ confirm)
| Milestone | Date |
|---|---|
| Proposal defense | **Dec 3, 2026, 6 PM** |
| Database final | Dec 15, 2026 |
| Final submission (Google Drive, 11:59 PM) + final defense | **Dec 21, 2026** |

---

## 2. Idea status
- 🟡 **Current direction (Nov 30, 3:30 PM): IT Room Scheduling & Reservation System** for the **IT Program**, waiting for the instructor's OK. Canteen Pre-Order and Barangay Health Center are dropped.
  - **Equipment is a no-go:** the IT labs are effectively plain rooms. The PCs don't work, and there is no borrowable equipment or server. Equipment borrowing and PC monitoring were dropped.
  - Earlier label: IT Facility & Equipment Reservation (2:38 PM).
- ✅ Scope: **IT Program only** (easier data gathering and requirements). A `departments` table can still be kept so the system can grow to other FaCET programs later (future scope, not v1.0.0).
- ❓ **Title:** the group wants a new, more distinctive title ("ReserveIT" was only a placeholder). Options are being proposed.
- ✅ **Team changed (Nov 30, 2:36 PM): now 5 members**, split into **2 pairs + the user working solo**. Member names include JB, Rey and CJ; ❓ full names and pair assignments pending.
  - **Front-end pair** and **back-end pair**.
  - **The user: project leader, all-rounder and integrator.**
- The requirement says "exactly 6 members"; the group reads it as a maximum ("don't go above 6"), so 5 is treated as fine.
- One shared system, split by area (front end / back end / integration).
- Version target: **v1.0.0**.

---

## 3. Tech stack ✅
| Category | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES6), Bootstrap 5, Chart.js |
| Backend | PHP 8 (OOP, MVC), Composer |
| Database | MySQL 8 (phpMyAdmin) |
| Local Server | XAMPP (Apache) |
| Libraries | Brevo PHP SDK (or plain HTTP), Google API PHP Client, phpdotenv, PHP QR code library (e.g., chillerlan/php-qrcode) |
| APIs | Google OAuth 2.0, Google Calendar API (shared calendar via service account), Google Sheets API (import schedules, export reports; proposed Nov 30), Brevo (transactional email), Nager.Date (PH holidays), Google reCAPTCHA |
| Design & Prototyping | Figma |
| Database Design | MySQL Workbench (ERD) |
| API Testing | Postman |
| Version Control | Git, GitHub |
| IDE | Visual Studio Code |
| AI Assistant | Claude Code (AI coding assistant; declared) |
| Documentation | MS Word / Google Docs |

- The user said languages, libraries, or APIs can be changed if they cause problems; the plan does not have to be followed rigidly.
- Optional 6th API, **only after the core flow works:** Pusher (live availability). Gemini is left out.

---

## 4. Claude Code's adjustments (accepted; must be implemented)
1. **Nager.Date backup.** PH data works for 2026–2027, but Eid'l Fitr and Eid'l Adha are missing, and the API doesn't know about sudden proclamations, local holidays, or class suspensions.
   - Add an **admin "Blocked Dates" page**.
   - **Store holidays in the database** (sync from Nager.Date) so booking still works when the API is down.
2. **One shared Google Calendar.** Do not write to each user's calendar: that needs a sensitive scope, Testing mode allows at most 100 listed users, and refresh tokens expire after 7 days, which could break the demo.
   - Use a **service account** writing to one shared "IT Reservations" calendar.
   - Slide wording: "adds approved reservations to the **shared** calendar".
3. **Use Brevo instead of Gmail SMTP** (a clearer API to defend). **Verify the sender address early.**
4. **Use a QR library instead of goQR.me.** It works offline and keeps item codes from going to a third party.
   - Put **opaque IDs** in the QR code (never raw DB IDs or personal data).
   - List it under **Libraries**, not APIs.
5. **Enforce the school email domain on the server** (verify the Google ID token's `hd`/email domain in PHP). The account-picker hint alone is not security.
6. **Security is more than reCAPTCHA.** Also required:
   - server-side role checks on every page and endpoint
   - input validation
   - an audit log
   - `.env` in `.gitignore` from the first commit, with a `.env.example` that holds no real keys

---

## 5. Users / roles (draft)
| Role | Can do |
|---|---|
| Student | View own section's schedule (regular + make-up), vacant-room finder, room status by door QR, notifications |
| Mayor (class representative) | Student + confirm join requests for their section; request rooms for review sessions / org activities |
| Batch Adviser | Assign which section owns which subject; confirm or remove students; manage sections for their batch |
| Faculty (Teacher) | Claim a section's subject; confirm or remove students; take attendance; view own timetable, request make-up / special classes, release a room when a class is cancelled, check in by QR, room swap |
| Program Head (Approver) | Approve or reject requests, view reports |
| Admin (program secretary / system admin) | Terms, rooms, sections, subjects, faculty, master schedule (CSV import), blocked dates and suspensions, users, settings, API keys, reports |

## 6. Features (draft; the group's own features will be merged here)
**A. Master schedule (core data)**
- Term/semester setup; rooms (capacity, building/floor, amenities, photos); sections; subjects; faculty
- Master class schedule per room, entered manually or **imported from Google Sheets** (CSV upload as a fallback)
- Timetable views by **room**, **section** and **faculty** (day/week)

**B. Finding a room**
- **Vacant Room Finder**: free now / at a chosen time and duration / minimum capacity
- Room profile page with today's and this week's schedule

**C. Requests and conflict handling**
- Request types: make-up class, special class, defense/presentation, review session, org activity/meeting (different rules per type → Strategy)
- **Triple conflict check**: the room, the faculty and the **section** must all be free (no section in two places)
- **Smart alternatives**: on a conflict, suggest other free rooms or time slots
- Booking rules: operating hours, minimum lead time, maximum duration
- Recurring requests (e.g., weekly review session)
- Cancel / reschedule with a reason; **room swap** between two faculty (both approve)
- **Release a room**: when a faculty cancels a regular class, the slot becomes bookable
- Holiday and blocked dates (Nager.Date synced to the DB + admin-blocked dates)
- **Class suspension**: admin declares one → affected bookings are cancelled and everyone is notified

**D. Approval and notifications**
- Status flow: Pending → Approved / Rejected → Checked-in → Completed (or Cancelled / No-show / Auto-released)
- Brevo email to the requester **and the affected section**; in-app notification bell; reminder the day before
- Approved bookings added to the **shared Google Calendar**
- **iCal feed per section/faculty** that students can subscribe to (own endpoint; no Google sign-in needed)
- Announcements board (room changes, suspensions)

**E. Door QR and actual usage**
- **QR code on each room door**: scan to see the room's status and today's schedule
- Faculty scans to **check in**; no check-in within a grace period (e.g., 15 minutes) → **auto-released** and marked no-show
- Public **"Now Showing" hallway display** page

**F. Reports and dashboard**
- Role-based dashboards
- **Room utilization heatmap** (day × hour), peak hours, most-used rooms
- Make-up classes per faculty, no-show rate, booked vs actual usage
- Export to PDF/CSV; audit log of every action

**G. Security, sessions and cookies**
- Google OAuth (school domain checked on the server) + email/password; role checks; CSRF; reCAPTCHA; API keys for the REST API
- Session: logged-in user and role, multi-step request form progress, flash messages
- Cookies: remember-me token, theme, last-viewed rooms, preferred timetable view

**H. Summer / Petition Class Requests (proposed by the user, Nov 30, 3:38 PM; pending group and instructor OK)**
- Students file a petition for a subject they need (summer, or a petitioned class during the regular term), with their preferred days and times
- **Clustering:** petitions are grouped by subject and preferred schedule → demand dashboard showing the count per subject and the time slot most petitioners can attend
- A minimum number of petitioners (set by the admin) moves a petition to "Threshold reached"
- The Program Head opens the class → **faculty claim it** (the Program Head confirms the claim; faculty load limits apply)
- The opened class is scheduled into a room through the normal conflict check, and every petitioner is notified
- Petition flow: Open → Threshold Reached → Opened → Faculty Assigned → Scheduled → Closed (or Cancelled for low demand)
- It gauges demand only; it is **not** enrollment (eligibility is self-declared and verified by the Program Head)

**I. More features from the user (Nov 30, 3:48 PM; interpretation to be confirmed)**
- **Default weekly schedule for instructors:** a faculty's regular schedule repeats automatically every week, until the faculty changes it or the term ends; no need to re-enter it weekly.
  - **Anonymous release:** when an instructor doesn't hold a class, they release the slot; the public view only shows the room as "Available", without the instructor's name.
  - ✅ Confirmed (3:57 PM): no notification is sent; anyone (including the section's students) who checks that hour simply sees **"There's no class in this hour."**
- **Queue (waitlist):** request a slot even when it's taken; if it's released, the next person in the queue gets it (or is offered it) automatically.
- **Faculty overwrite:** a faculty can take a booked room (e.g., the owner forgot to release it). Faculty are trusted, so no prior approval is needed, but:
  - the slot shows **"Overwritten by [name]"** and keeps the **original owner** visible to faculty and the Program Head, for disputes;
  - the original owner is notified, and every overwrite is in the audit log; the Program Head resolves disputes.
- Web-based: users just open a link (responsive for phones).

**J. Student schedule tracing, sections and subject ownership (user, Nov 30, 3:57 PM) — central purpose**
- Core value: students **trace their own up-to-date schedule** in the system instead of making their own schedule picture, because the COR (Certificate of Registration) schedule is inaccurate and schedules keep changing.
- Students join sections ("clusters") by request:
  - **Regular** students belong to one whole section.
  - **Irregular** students take subjects from several different sections.
  - Join requests are confirmed (who confirms is ❓ open).
- **Faculty can freely claim a section's subject** (the subject offering for that section).
- **The batch adviser** sets which section owns which subject, especially in 3rd and 4th year with the DOrSU IT specializations: **ITBAN** (Business Analytics), **MMD** (Multimedia; acronym to be confirmed), **MGD** (Mobile Game Development).
- **Sections are not fixed; they change every year.** Section codes follow **IT + (specialization, if any) + year level + letter (A, B, C…)**.
  - Section codes and specialization lists must be **data managed by admins/advisers per term, never hard-coded**.
  - ⚠️ The user's example code must **not** be used as an example, sample or seed data anywhere in the program; use generic placeholders.

**K. Decisions from the user (Nov 30, 4:10 PM)**
- **Join-request confirmation:** any of these can confirm a student's request to join a section/subject:
  - the **batch adviser**
  - the **assigned teacher** of that subject + section
  - the **mayor** (class representative; the role can be given to a student at any time, even early)
- **Removing ("kicking out") a student** from a subject: batch adviser or assigned teacher only, **not** the mayor.
- **No personal conflict check needed.** Irregular cases are normal and the in-charge roles remove anyone who doesn't belong. Examples:
  - 3rd-year standing with some 2nd-year subjects
  - all 3rd-year subjects but in different sections
  - a student missing from one section
- **Attendance system (v1.0.0): manual roll call**, no QR. It confirms students really belong to the subject.
  - The teacher (❓ and the mayor?) marks each student per class session (Present / Absent / Late / Excused ❓ statuses to confirm).
- **Future version (far future, not v1.0.0):** teacher and mayor scan QR codes; **each student has one account-level QR** (the whole account, not per subject or section).
- **Claim / overwrite concurrency rules:**
  - Show **who is currently trying to claim/overwrite** a room slot.
  - **First come, first served:** whoever reaches the system first gets the transaction lock; anyone else (even at the same moment, or due to lag) is cut off until that transaction finishes. Queue order is respected.
  - Implementation: MySQL transaction with row locking (`SELECT … FOR UPDATE`) or a lock row with a short expiry, so an abandoned attempt doesn't block the slot forever.
  - **An overwrite cannot be overwritten directly.** To take an already-overwritten slot, a new request must be made on that overwritten slot; the full chain stays visible (original owner → overwritten by → …).

**L. Section code format (user, Nov 30, 4:12 PM; "not always" — exceptions exist)**
- **1st and 2nd year:** `IT` + year number + section letter (A onward).
- **3rd and 4th year:** `IT` + pre-elective (specialization) code + year number + section letter.
- There is **no pattern** for which pre-elective gets which letter, so the pre-elective is **picked manually** for each section.
- Section form: choose year level → (3rd/4th year only) choose pre-elective from a managed list → choose letter → the system shows the generated code. The code stays **editable** for exceptions, must be unique per term, and sections are recreated each term.
- Seed and sample data use generic placeholders, not real section codes from the user's examples.

**M. Sign-in and profile (user, Nov 30, 4:13 PM)**
- **Sign in with a Google account (email)**, school domain checked on the server. ❓ Is email/password login dropped entirely?
- **Profile name** is asked in separate fields: **Last Name, First Name, Middle Name**; the system auto-formats it.
  - Suggested: formal "Last, First M." for lists/attendance and "First M. Last" for display.
  - Suggested additions: optional suffix (Jr., III) and a "No middle name" option.
- **Student ID number** is entered by the student (self-declared and trusted: their own schedule and attendance depend on it).
  - Suggested: unique per user, with a format check that the admin can configure.

**Optional extras:** waitlist for a taken slot; room-condition report (aircon, lights, chairs); clickable floor map of IT rooms; Pusher for live room status.

**Defense highlights:** triple conflict check, smart alternatives, door QR + auto-release, utilization heatmap, section iCal feed.

## 7. Design patterns (draft)
- **Creational:** Singleton (Database/PDO), Factory Method (UserFactory → role classes), Builder (ReservationBuilder from the multi-step form)
- **Structural:** Adapter (CalendarAdapter, MailAdapter (Brevo), HolidayAdapter), Facade (ReservationService::submit), Decorator (middleware: auth, logging, rate limit)
- **Behavioral:** State (request status classes), Observer (status change → email, calendar sync, audit log), Strategy (per request type rules; conflict checks: RoomConflict, FacultyConflict, SectionConflict)

## 8. Draft database (~16 tables)
`roles`, `users`, `terms`, `rooms`, `room_images`, `sections`, `subjects`, `faculty` (or users with the faculty role), `class_schedules` (master timetable), `reservations`, `approvals`, `blocked_dates` (holidays + suspensions + admin blocks), `checkins`, `notifications`, `announcements`, `audit_logs`, `api_keys`, `remember_tokens`. A `departments` table is optional, for future FaCET scope.

## 9. Security checklist
- Google OAuth with the domain checked on the server
- `password_hash()`
- PDO prepared statements
- `htmlspecialchars()` output escaping
- CSRF tokens
- `session_regenerate_id()` on login
- Cookie flags HttpOnly and SameSite (Secure only works over HTTPS; note this for localhost)
- Server-side role checks and input validation
- Audit log and rate limiting
- API keys for the REST API
- `.env` in `.gitignore` from the first commit, `.env.example` shared

## 10. Team split ✅ (5 members)
| Who | Area | Owns |
|---|---|---|
| **Front-end pair** | UI/UX and all pages | Figma prototype and wireframes; Bootstrap layouts for every page (responsive, percentage-based sizing); timetable views (room, section, faculty); vacant room finder; Now Showing display; utilization heatmap and dashboard charts (Chart.js); forms with client-side validation; JavaScript `fetch()` calls to the REST API; light/dark theme; screenshots of every page |
| **Back-end pair** | Server, database and APIs | MySQL schema and migrations, seed data, ERD draft; MVC models and controllers; REST API `/api/v1/` with full CRUD and API keys; auth (password + Google OAuth, domain check), roles, sessions and cookies, CSRF; scheduling and reservation engine (triple conflict check, alternatives, State, Observer, Strategy, Builder, Facade); CSV schedule import; iCal feed; door QR and check-in/auto-release; audit log |
| **The user (solo)** | Project leader, all-rounder, integrator | Architecture and `CLAUDE.md`; both repos, branches, PR reviews and merges, release tags; writes the Claude Code briefs with Claude chat; external API adapters (Google Calendar, Brevo, Nager.Date + blocked dates, reCAPTCHA) if the user takes them; glue between front end and back end; fills gaps in either area; security guide and private repo; final ERD review; compiles the documentation; leads the proposal and defense |

- Every member documents their own part; the user compiles the final documentation.
- Design patterns mostly live in back-end code; each pair still has to be able to explain the patterns behind the features they built.

## 11. Repo, branching and release workflow (adapted from Find-IT)
- **Two repos for every release:**
  - **Shared group repo.** Private on GitHub, created by the project leader, with the other 4 members as collaborators. Sensitive data is left out.
  - **The integrator's private repo.** The user's own repo, not shared with the group, holding the same code plus the sensitive files.
- **Sensitive data goes only in the private repo:**
  - real `.env` keys
  - tester and demo sign-ins (`accounts.md`)
  - `PRIVATE-NOTES.md`
  - `SYSTEM-AND-SECURITY-GUIDE.md`
- Changes flow **shared → private only**. A private branch is never merged into the shared repo.
- **Branches on both repos:**
  - `main`: current approved release
  - `release`: release candidate
  - `stable`: last known-good build, for rollback
  - `dev`: integration of finished features
  - `feature/<fe|be|lead>-<name>`: one per task
- The user (project leader and integrator) merges pair work through Pull Requests: feature → dev → release → main/stable. Each release is tagged (e.g., `v1.0.0`).
- **Every version or milestone ships with a report** covering:
  1. the changes made
  2. a bug hunt
  3. performance tests
  4. updates to the security guide (method name plus file/function for each new security feature)
- `CLAUDE.md` at the repo root holds the project context and these rules.
- Members clone into `C:\xampp\htdocs\`.
- Claude Code in VS Code does the coding; Claude chat does the proposal, deck, docs and ERD visuals.

## 12. Data to gather (IT Program)
- [ ] List of IT rooms/labs: name, building/floor, capacity, amenities, photos
- [ ] The posted IT class schedule (sections, subjects, faculty, room, time)
- [ ] How make-up classes, defenses and org events currently get a room (proof of the problem)
- [ ] A short interview with the Program Head or secretary
- [ ] The approval chain

## 13. Open items
- [ ] Instructor's OK on the room scheduling direction
- [ ] Decide on the Summer/Petition Class module and the new title
- [ ] Confirm the interpretation of queue and overwrite (section 6.I)
- [ ] Remaining questions: who sets room/day/time per subject; two teachers claiming the same subject; lecture/lab split; batch adviser scope; the MMD acronym and the full pre-elective list; who takes attendance and which statuses
- [ ] Hosting: phones must reach the site for door QR codes and calendar feeds (LAN IP, a tunnel, or free PHP hosting)
- [ ] The group's own features (to merge into section 6)
- [x] System name: SPACE (Scheduling Platform for Academic Classes and Events)
- [ ] 5 member names and who is in each pair
- [ ] Confirm section IT3E and the dates
- [ ] Confirm the two-repo setup (shared group repo + the user's private repo) and the names of both repos
- [ ] Confirm milestone naming toward v1.0.0

## 14. Orchestration: Claude chat instructs Claude Code
- **Claude chat (this project) is the planner and reviewer.** It writes numbered **Claude Code Briefs**.
- **The user is the integrator.** They paste each brief into Claude Code, then paste Claude Code's report back into the chat.
- Claude chat reviews the report: accept, request fixes, or write the next brief. Claude chat does not write the code itself; Claude Code does the work in the repo.

**Brief format**
- Brief ID and title
- Target version or milestone
- Branch to work on
- Context (which sections of `CLAUDE.md` to follow)
- Goal
- Scope (files/folders to touch, and what is out of scope)
- Step-by-step tasks
- Rules (security, design patterns, coding style)
- Acceptance criteria (a checklist)
- Tests to run
- Git instructions (commit message, push, PR target)
- What to report back

**Report format Claude Code must return**
- Summary
- Files changed
- Design patterns touched
- Endpoints added or changed
- DB changes (migrations)
- Bug hunt findings
- Performance test results
- Security guide entries
- Known issues
- Questions or blockers
- Screenshots needed
