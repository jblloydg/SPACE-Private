# SPACE — PRIVATE NOTES (private repo only)

> Never copy this file into the shared repo. Changes flow **shared → private only**.

## Repositories
| Repo | Purpose |
|---|---|
| `jblloydg/SPACE-FE` | Front-end pair's repo |
| `jblloydg/SPACE-BE` | Back-end pair's repo |
| `jblloydg/SPACE` | Integration hub; members pull from it. No sensitive data. |
| `jblloydg/SPACE-Private` | Same code + sensitive files and the leader playbook (`.claude/CLAUDE.md`). |

`SPACE` and `SPACE-Private` have `main`, `release`, `stable`, `dev`; team repos have `main`, `dev`. Flow: team repos → SPACE → SPACE-Private. Full procedure: `.claude/CLAUDE.md`.

## Sync procedure (every release)
1. Merge into `release` → `main` → `stable` in the **shared** repo and tag the version.
2. In the private repo: `git fetch shared` → merge `shared/main` into private `main` (and the same for `release`, `stable`, `dev`).
3. Update `SYSTEM-AND-SECURITY-GUIDE.md` and this file if anything changed. Push the private repo.
4. Never merge a private branch into the shared repo.

## Release log
| Version | Date | Notes |
|---|---|---|
| planning baseline | 2026-11-30 | CLAUDE.md, README, .gitignore, .env.example, role assignments, member prompts |
| communication guide | 2026-11-30 | COMMUNICATION.md + issue templates pushed to SPACE, SPACE-FE, SPACE-BE |
| four-repo setup | 2026-11-30 | SPACE-FE and SPACE-BE created from the SPACE baseline; §22 workflow; leader playbook with integration, release procedure and release gate |
| planning update | 2026-11-30 | CLAUDE.md §20 anti-bottleneck rules + §21 status/next steps; short master prompt; PR + contract templates; driver settings |

## Secrets and accounts
- Real API keys and passwords are **not** committed, even here. Keep the real `.env` on the leader's machine and share values with members privately.
  - If you decide to store them in this private repo anyway, force-add a copy deliberately (e.g., `git add -f .env.private`) and make sure it never reaches the shared repo.
- Where each secret comes from:
  - Google Cloud console: OAuth client, service account JSON, Calendar and Sheets APIs
  - Brevo: API key and verified sender
  - Google reCAPTCHA admin: site and secret keys
- Tester/demo sign-ins: see `accounts.md`.

## Context for a new Claude chat (analysis of the Nov 30 planning chat)
Read this together with `CLAUDE.md` (§20 rules, §21 status) so the leader never has to re-explain anything.

**How the leader works**
- The user is the **project leader, all-rounder and integrator** (same role they had on Find-IT, where they integrated the versions).
- Claude chat = **planner/reviewer**: writes numbered Briefs for Claude Code, reviews Claude Code's Reports, keeps `CLAUDE.md` §21 current. Claude Code (VS Code) = builder.
- Carried over from Find-IT and requested for every version: **two repos** (shared + private), branches `main`/`release`/`stable` (+ `dev` here), changes flow **shared → private only**, every version ships with a **report: changes, bug hunt, performance tests**, and the **security guide** is updated with each new security feature (method + file/function).
- Prefers **simple tables**, paste-ready prompts and short answers; time-pressured; wants things pushed to the repo so new sessions can pull them.
- AI use is allowed by the instructor; the group declares it anyway.

**How the idea was decided (so nobody re-opens it)**
1. Brainstormed many ideas; criterion: **easiest data to obtain, still high-grading and detailed**.
2. Early votes: Rey → Canteen Pre-Order; JB → Facility & Equipment Reservation for IT/FaCET; CJ → had a full Barangay Health Center plan (assessed as strong but dropped).
3. Chose **IT Program only** (easier data than all of FaCET).
4. **Equipment was dropped:** the IT labs are effectively plain rooms (PCs don't work, no borrowable equipment or server). PC monitoring was also rejected.
5. Became room scheduling → the leader added: **summer/petition classes with clustering**, **default weekly schedules with anonymous release**, **queue**, **overwrite with "Overwritten by" chain**, **first-come transaction lock**, **student schedule tracing** (COR schedules are inaccurate; students make their own schedule pictures), **sections/claiming/mayor rules**, **manual attendance** (account-level QR is a far-future version), **Google sign-in profile** with name formatting and self-declared student ID.
6. Name: **SPACE: Scheduling Platform for Academic Classes and Events**.
7. Team changed from 6 to **5** (instructor's "exactly 6" read as a maximum): 2 pairs (front end, back end) + the leader solo.
8. Claude Code's review adjustments were accepted: Nager.Date + DB backup and admin blocked dates; one **shared** Google Calendar via service account; **Brevo** over Gmail SMTP; QR **library** not goQR.me; server-side domain enforcement; security beyond reCAPTCHA.
9. **MySQL is required** everywhere (also if hosted). Localhost works with Google OAuth; LAN IPs don't (use ngrok/hosting for phone demos).
10. Bottlenecks were analysed and turned into binding rules (`CLAUDE.md` §20).

**Known people (no slot assignment yet):** JB, Rey, CJ + 2 others; the leader assigns them to L / FE-1 / FE-2 / BE-1 / BE-2.

## Internal notes
- Brainstorming record (how the idea and rules were decided): `docs/private/brainstorming-notes-2026-11-30.md`
- Team: 5 members, 2 pairs (front end, back end) + the leader (solo: all-rounder, integrator). Fill in names: L = ____, FE-1 = ____, FE-2 = ____, BE-1 = ____, BE-2 = ____
