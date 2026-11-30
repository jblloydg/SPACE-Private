# SPACE — System and Security Guide (private repo only)

> Update this file with **every** new security feature: **feature → method name → file/function**.
> Claude Code reports list "Security guide entries" for each milestone; copy them here.

## Security feature register
| # | Feature | Method / approach | File / function | Version |
|---|---|---|---|---|
| — | (none yet: code starts with Brief 00) | | | |

## Planned security features (from CLAUDE.md §12)
- [ ] Google ID-token verification + server-side school-domain check
- [ ] Server-side role checks on every page and endpoint
- [ ] PDO prepared statements only
- [ ] Output escaping with `htmlspecialchars()`
- [ ] CSRF tokens
- [ ] `session_regenerate_id(true)` on login
- [ ] Remember-me token hashed in the DB; cookie flags HttpOnly + SameSite (Secure on HTTPS)
- [ ] Server-side input validation
- [ ] Rate limiting
- [ ] Audit log of sensitive actions
- [ ] API keys (hashed, per-key permissions)
- [ ] reCAPTCHA on public forms
- [ ] Slot locking (transaction + `SELECT … FOR UPDATE` + expiring lock row)
- [ ] Opaque IDs in QR codes and URLs
- [ ] `.env` never committed; `.env.example` only

## System notes
- Stack and architecture: see `CLAUDE.md` §7–§16.
