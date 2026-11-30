# LEADER PLAYBOOK — SPACE (private repo only; auto-loaded by Claude Code here)

> This file exists only in `SPACE-Private` (`.claude/` is git-ignored in the shared repos and force-added here).
> Read it together with the root `CLAUDE.md` (project rules, §20 anti-bottleneck, §21 status, §22 four-repo workflow) and `PRIVATE-NOTES.md` (decision history and chat context).
> The user is the **project leader, all-rounder and integrator**. Never make them re-explain anything written here.
> **The leader builds only as part of integration:** the scaffold (Brief 00), the external service adapters (real versions behind the fakes), glue code connecting front end and back end, and fixes found while integrating. No separate feature modules are assigned to the leader; feature work belongs to the pairs.

---

## 1. Roles of the AI sessions
- **Claude chat (planner/reviewer):** writes numbered Briefs, reviews Claude Code Reports, keeps `CLAUDE.md` §21 current, prepares proposal/docs material.
- **Claude Code (builder):** executes one Brief at a time in the right repo/branch and returns a Report (format: `CLAUDE.md` §17).
- **Where things are stored (here, private):** Briefs → `docs/private/briefs/BRIEF-NN-title.md` · Reports → `docs/private/reports/REPORT-NN-title.md` (+ milestone reports `MILESTONE-<tag>.md`).

**How a new Claude chat should continue:**
- Act as **planner/reviewer** (§17): write numbered Briefs (`docs/private/briefs/BRIEF-NN-title.md`), review Claude Code Reports (`docs/private/reports/`), keep §21 updated.
- Follow the four-repo workflow (`CLAUDE.md` §15, §22) and the leader's report rule (changes, bug hunt, performance tests, security guide).
- Do not re-ask decided questions; only the ❓ items in §19 are open, and each has a default.
- When the leader says "integrate", follow §3 below exactly. When they say "release", follow §4 and the release gate in §5.

---

## 2. Repositories and remotes
| Repo | URL | Role |
|---|---|---|
| SPACE-FE | https://github.com/jblloydg/SPACE-FE | Front-end pair works here |
| SPACE-BE | https://github.com/jblloydg/SPACE-BE | Back-end pair works here |
| SPACE | https://github.com/jblloydg/SPACE | Integration hub (leader writes, members pull) |
| SPACE-Private | https://github.com/jblloydg/SPACE-Private | This repo: hub code + private files |

**Direction of flow (never reverse it):** team repos → `SPACE` → `SPACE-Private`. Never merge a private branch or private file into `SPACE`, `SPACE-FE` or `SPACE-BE`. **Integration happens in `SPACE`** (so the shared repo stays the clean release); this private repo receives it afterwards and holds the leader-only material.

---

## 3. Integration playbook (leader)
### Daily integration (in SPACE)
```
git remote add fe https://github.com/jblloydg/SPACE-FE.git
git remote add be https://github.com/jblloydg/SPACE-BE.git
git fetch fe && git fetch be
git checkout -b integrate/<yyyy-mm-dd> dev
git merge be/main      # back end first (schema, API)
git merge fe/main      # then front end
# run migrations + seed, switch api.js USE_MOCKS off for integrated modules,
# run the minimum demo path (§6), resolve INTEGRATION: points
git checkout dev && git merge integrate/<yyyy-mm-dd>
git push origin dev    # then announce: "teams, merge upstream/dev"
```
Then milestone releases follow §15 (dev → release → main/stable, tag, sync SPACE-Private, write the report).

**Integration checklist (each time):**
- [ ] Handover notes received (what, commit hash, contracts touched, `INTEGRATION:` points)
- [ ] L-only files edited by a team? → discard those changes (`git checkout dev -- <file>`) and tell the team
- [ ] Migrations: only from BE-1, numbered, none edited after reaching `dev`
- [ ] Fresh DB from migrations + seed works
- [ ] Minimum demo path (`CLAUDE.md` §6) passes with fake drivers; then with real drivers on the leader's machine
- [ ] `grep -R "INTEGRATION:"`: resolved or listed as known issues
- [ ] No secrets, no `.env`, no real section codes or personal data in the diff
- [ ] Push `SPACE` `dev`; announce "merge upstream/dev"; sync this repo (§4 step 5)

---

## 4. Release procedure (Find-IT rules, applied to SPACE)
1. Freeze: no new handovers merged after the release cut.
2. `SPACE`: `dev` → `release` (release candidate) → full test (release gate §5) → fix on `release`, merge fixes back to `dev`.
3. `release` → `main` and → `stable`; tag (`v1.0.0-alpha.1`, …, `v1.0.0`).
4. Write the **milestone report** in `docs/private/reports/MILESTONE-<tag>.md`: changes, **bug hunt**, **performance tests**, security guide entries; copy the security entries into `SYSTEM-AND-SECURITY-GUIDE.md` (method + file/function).
5. Sync this repo: `git fetch shared && git merge shared/main` on `main`, then fast-forward `release`, `stable`, `dev` the same way; update `PRIVATE-NOTES.md` release log; push.
6. Update `CLAUDE.md` §21 (status) in `SPACE` and announce to the teams.

---

## 5. Release gate — the final release must match the leader's plan
**v1.0.0 is only tagged when every box is checked.** If something fails, fix it or consciously move it with the cut order (`CLAUDE.md` §6) and record that in the milestone report.

**Instructor requirements (`CLAUDE.md` §1)**
- [ ] Design patterns: at least one Creational, Structural and Behavioral pattern, each implemented in real code and explainable (planned set: `CLAUDE.md` §9)
- [ ] Well-structured REST API with full CRUD (`CLAUDE.md` §13), Postman collection exported to `docs/api/`
- [ ] API integration (Google OAuth, Calendar, Sheets, Brevo, Nager.Date, reCAPTCHA — or those kept after cuts) + authentication (Google OAuth + API keys) + security checklist (`CLAUDE.md` §12)
- [ ] PHP sessions and cookies: setting, storing and retrieving each item in `CLAUDE.md` §11, visible in code and docs
- [ ] Documentation (PDF/DOCX): name/title, purpose & objectives, description & users, tech stack, DBMS (MySQL), APIs & purposes, **AI Usage Disclosure**
- [ ] Complete ERD (MySQL Workbench) matching the final migrations
- [ ] Screenshots of **every** page (student, mayor, faculty, adviser, Program Head, admin)

**Leader's plan**
- [ ] Every **Must have** in `CLAUDE.md` §6 works, or was cut in the documented cut order (never the minimum demo path)
- [ ] Business rules hold: section code builder; claiming; join confirm (adviser/teacher/mayor) and remove (adviser/teacher only); anonymous release ("There's no class in this hour", no notification); queue; overwrite chain ("Overwritten by", no overwrite-of-overwrite without a new request); first-come lock with "[Name] is claiming…"; manual attendance; petitions; Google sign-in with profile formatting and student ID
- [ ] MySQL only; runs on a clean XAMPP from the README; demo hosting decided (localhost / ngrok / hosting)
- [ ] No dev-only login reachable in production configuration; fake drivers off for the demo where real keys exist
- [ ] Shared repos contain no private files; this repo has the updated security guide, accounts and release log
- [ ] Milestone report written (changes, bug hunt, performance tests, security entries)
- [ ] Each member can explain their part (rehearsal done)

---

## 6. Brief 00 — Scaffold (full spec; L runs it in `SPACE` on `feature/lead-scaffold`)
3. **Brief 00 — Scaffold** (L runs it in `SPACE` on `feature/lead-scaffold`; afterwards both teams pull it from `SPACE` `dev`, §22), must include:
   - folder structure (§16), Composer + autoload (PSR-4 `App\`), phpdotenv, front controller, router core
   - `.env` drivers from §20-B with **Fake adapters** and adapter interfaces
   - **dev-only login** per §20-C
   - `Database` Singleton, `Session`, `Cookie`, `Csrf` helpers (minimal; BE-1 extends them)
   - JSON response envelope (§20-A), base Bootstrap layout placeholder, `api.js` with `USE_MOCKS`
   - `database/migrations/0001_init.sql` (users, roles, user_roles only; BE-1 continues) and a reset/seed script
   - `docs/api/contracts/_template.md`, `docs/briefs/`, `docs/reports/` folders, PR template (`.github/pull_request_template.md`) with the §20-F checklist
   - README setup steps verified on a clean XAMPP install

---

## 7. Private files in this repo
`PRIVATE-NOTES.md` (decision history, chat context, release log) · `SYSTEM-AND-SECURITY-GUIDE.md` · `accounts.md` · `docs/private/` (brainstorming record, briefs, reports) · this playbook.
