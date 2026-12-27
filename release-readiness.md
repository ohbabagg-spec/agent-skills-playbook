---
name: release-readiness
description: Pre-deployment checklist for safe, repeatable production releases.
---

# Release Readiness Checklist

- [ ] **Tests & Build:** Automated tests pass on the exact commit being released.
- [ ] **Config & Secrets:** New environment variables documented in `.env.example` (no secrets committed).
- [ ] **Migrations:** Backward-compatible DB schema changes with rollback note.
- [ ] **Security:** Dependencies audited; auth and rate limits verified on new endpoints.
- [ ] **Observability:** Key errors, latency, and business metrics logged cleanly.
- [ ] **Docs:** README / changelog / API docs updated for user-facing changes.
- [ ] **Rollback:** Verified quick rollback command or previous stable release tag.
