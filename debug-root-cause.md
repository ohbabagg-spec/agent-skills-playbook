---
name: debug-root-cause
description: Systematic root-cause debugging before editing any production code.
---

# Debug Root Cause

Use this skill whenever fixing a bug, test failure, crash, or unexpected behavior.

## Workflow
1. **Reproduce first:** Capture the exact failing command, input, and error output.
2. **Trace the boundary:** Narrow down the exact file, function, and state transition where actual behavior diverges from expected behavior.
3. **Form 2–3 hypotheses:** Rank them by evidence before changing code.
4. **Verify one hypothesis at a time:** Use targeted logs or tests — never guess blindly.
5. **Apply the minimal fix:** Change only what solves the confirmed root cause.
6. **Add a regression test:** Ensure the exact failure cannot silently return.

## Guardrails
- Do NOT delete failing tests or weaken assertions.
- Do NOT mix unrelated refactors into a bug fix.
- If a fix requires changing public behavior, call it out explicitly.

## Final Output Format
- **Root Cause:** 1–2 sentences with file & function reference.
- **Fix Applied:** Minimal diff summary.
- **Verification:** Exact command run and outcome.
