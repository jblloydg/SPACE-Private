# SPACE — PRIVATE NOTES (private repo only)

> Never copy this file into the shared repo. Changes flow **shared → private only**.

## Repositories
| Repo | Purpose |
|---|---|
| Shared group repo: `jblloydg/SPACE` | What the 4 members see. No sensitive data. |
| Private repo: `jblloydg/SPACE-Private` | Same code + sensitive files (this file, the security guide, accounts, private notes). |

Both have the branches `main`, `release`, `stable`, `dev`. Feature branches live in the shared repo only.

## Sync procedure (every release)
1. Merge into `release` → `main` → `stable` in the **shared** repo and tag the version.
2. In the private repo: `git fetch shared` → merge `shared/main` into private `main` (and the same for `release`, `stable`, `dev`).
3. Update `SYSTEM-AND-SECURITY-GUIDE.md` and this file if anything changed. Push the private repo.
4. Never merge a private branch into the shared repo.

## Release log
| Version | Date | Notes |
|---|---|---|
| planning baseline | 2026-11-30 | CLAUDE.md, README, .gitignore, .env.example, role assignments, member prompts |

## Secrets and accounts
- Real API keys and passwords are **not** committed, even here. Keep the real `.env` on the leader's machine and share values with members privately.
  - If you decide to store them in this private repo anyway, force-add a copy deliberately (e.g., `git add -f .env.private`) and make sure it never reaches the shared repo.
- Where each secret comes from:
  - Google Cloud console: OAuth client, service account JSON, Calendar and Sheets APIs
  - Brevo: API key and verified sender
  - Google reCAPTCHA admin: site and secret keys
- Tester/demo sign-ins: see `accounts.md`.

## Internal notes
- Brainstorming record (how the idea and rules were decided): `docs/private/brainstorming-notes-2026-11-30.md`
- Team: 5 members, 2 pairs (front end, back end) + the leader (solo: all-rounder, integrator). Fill in names: L = ____, FE-1 = ____, FE-2 = ____, BE-1 = ____, BE-2 = ____
