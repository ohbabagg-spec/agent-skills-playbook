---
name: pr-security-review
description: High-signal code review focused on correctness, security, and maintainability.
---

# PR & Security Review

## Review Checklist
1. **Correctness:** Off-by-one errors, null/undefined handling, silent error swallowing, edge cases.
2. **Security:**
   - Injection (SQL, shell command, template, XSS, SSRF, path traversal)
   - Authentication & authorization gaps (missing ownership checks, IDOR)
   - Hardcoded secrets, tokens, or overly verbose error leaks
   - Unsafe deserialization or dynamic `eval`
3. **Concurrency & State:** Race conditions, missing transactions, non-idempotent retries.
4. **Performance:** N+1 queries, unbounded loops/memory, missing pagination or timeouts.
5. **Tests:** Verify critical paths and failure modes are actually asserted.

## Output Format
Provide a table sorted by severity (`Critical`, `High`, `Medium`, `Low`):

| Severity | Location | Issue | Suggested Fix |
| --- | --- | --- | --- |

If no defects are found, explicitly state what was checked and any remaining risk areas.
