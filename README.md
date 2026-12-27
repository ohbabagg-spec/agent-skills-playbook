# Agent Skills Playbook

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Format: SKILL.md](https://img.shields.io/badge/format-SKILL.md-blueviolet)](#included-skills)
[![Compatible](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cursor%20%7C%20Codex%20%7C%20Antigravity-blue)](#usage)

A curated collection of reusable **`SKILL.md` playbooks** that give AI coding agents consistent, senior-level engineering methodology for planning, debugging, reviewing, UI design, testing, and security audits.

Inspired by the growing open standard of modular agent skills: drop any skill file into your agent's skills directory and get predictable, high-signal behavior across every repo.

---

## Included Skills

| Skill File | Purpose |
| --- | --- |
| `debug-root-cause.md` | Systematic hypothesis-driven bug isolation before touching code |
| `pr-security-review.md` | Line-level correctness, auth, injection, and race-condition review |
| `tdd-feature-build.md` | Spec → failing test → minimal implementation → refactor workflow |
| `ui-design-critique.md` | Visual hierarchy, contrast, spacing, accessibility, and responsive polish |
| `architecture-decision.md` | Concise ADR template with options, trade-offs, and rollback plan |
| `release-readiness.md` | Pre-deploy checklist covering config, migrations, telemetry, and docs |

---

## Usage

Copy any skill into your preferred coding agent's skills folder:

- **Antigravity:** `.agents/skills/<skill-name>/SKILL.md`
- **Claude Code:** `.claude/commands/<skill-name>.md`
- **Cursor:** `.cursor/rules/<skill-name>.mdc`
- **Manual:** Paste the skill contents into your prompt or project instructions.

---

## Design Principles

1. **Concrete triggers & boundaries** — tell the agent *when* to activate and *what not* to touch.
2. **Verification before claims** — require real checks/tests before declaring done.
3. **Minimal diffs** — avoid speculative rewrites outside task scope.
4. **Structured outputs** — produce scannable checklists, tables, or concrete patches.

## License

Released under the [MIT License](LICENSE).
