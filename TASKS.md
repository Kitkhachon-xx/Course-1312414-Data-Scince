# TASKS.md — task board and file locks

Rules are in `AGENTS.md`. Claim a row (status `doing`) before touching any file.
Files listed on a `doing` or `review` row are locked for everyone else.

Status: `todo` → `doing` → `review` (PR open) → `done`

| ID | Task | Status | Agent | Branch | Files / folders (locked) | Notes |
|----|------|--------|-------|--------|--------------------------|-------|
| T001 | Set up shared multi-agent template | done | claude | main (bootstrap) | AGENTS.md, TASKS.md, CLAUDE.md, GEMINI.md, .gitignore, README.md | initial setup |
| T002 | Lecture summary template + Week 01 summary | done | claude | agent/claude/week01-summary | templates/, notes/Week-01/, AGENTS.md, README.md | exam-revision summary of docs/Week-01; PR #1 |
| T003 | Add lab/ folder + Week 01 lab notebook | done | claude | main (owner request) | lab/, AGENTS.md, README.md | |
| T004 | Week 03 summary, lecture PDF and lab notebook | review | claude | agent/claude/week03-summary | notes/Week-03/, docs/Week-03/, lab/Week-03/ | owner request |
| T005 | Week 02 summary, lecture PDF and lab notebook | done | claude | agent/claude/week02-summary | notes/Week-02/, docs/Week-02/, lab/Week-02/ | owner-approved merge to main |
