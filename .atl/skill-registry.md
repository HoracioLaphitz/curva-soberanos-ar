# Skill Registry — curva-soberanos-ar

Detected: 2026-07-18
Scope: user-level only (no project-level skill directories or convention files exist yet — new repo).

This registry is an index. Sub-agents MUST read the full `SKILL.md` at the listed
path before acting on a matched trigger; do not rely on this summary as source
of truth.

## Project Conventions

None found. No `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `GEMINI.md`, or
`copilot-instructions.md` exist at the project root (empty repository).

## Skills Index

| Skill | Trigger | Path | Scope |
|---|---|---|---|
| test-driven-development | Implementing any logic, fixing bugs, changing behavior — drives RED-GREEN-REFACTOR with pytest | `~/.agents/skills/test-driven-development/SKILL.md` | user |
| api-and-interface-design | Designing module boundaries or contracts (e.g. BCRA API client, bond price provider adapter) | `~/.agents/skills/api-and-interface-design/SKILL.md` | user |
| source-driven-development | Grounding pandas/Streamlit/httpx usage and BCRA API integration in official docs | `~/.agents/skills/source-driven-development/SKILL.md` | user |
| planning-and-task-breakdown | Breaking a spec into ordered, session-sized implementation tasks | `~/.agents/skills/planning-and-task-breakdown/SKILL.md` | user |
| incremental-implementation | Delivering multi-file changes (data ingestion, curve math, dashboard) incrementally | `~/.agents/skills/incremental-implementation/SKILL.md` | user |
| code-review-and-quality | Reviewing code before it enters main | `~/.agents/skills/code-review-and-quality/SKILL.md` | user |
| debugging-and-error-recovery | Root-causing test/build failures or unexpected data-quality issues | `~/.agents/skills/debugging-and-error-recovery/SKILL.md` | user |
| security-and-hardening | Handling external API calls (BCRA), untrusted response data, secrets/config | `~/.agents/skills/security-and-hardening/SKILL.md` | user |
| documentation-and-adrs | Recording architecture decisions (e.g. price data source selection) | `~/.agents/skills/documentation-and-adrs/SKILL.md` | user |
| git-workflow-and-versioning | Branching, committing, releases | `~/.agents/skills/git-workflow-and-versioning/SKILL.md` | user |
| ci-cd-and-automation | Setting up `uv run pytest` in CI, quality gates | `~/.agents/skills/ci-cd-and-automation/SKILL.md` | user |
| work-unit-commits | Planning commits as reviewable work units | `~/.config/opencode/skills/work-unit-commits/SKILL.md` | user |
| branch-pr | Creating PRs for review | `~/.config/opencode/skills/branch-pr/SKILL.md` | user |
| chained-pr | Splitting oversized changes (>400 lines) into chained PRs | `~/.config/opencode/skills/chained-pr/SKILL.md` | user |

## SDD Pipeline Skills (excluded from index per scan rules, always available)

`sdd-init`, `sdd-explore`, `sdd-propose`, `sdd-spec`, `sdd-design`, `sdd-tasks`,
`sdd-apply`, `sdd-verify`, `sdd-archive`, `sdd-onboard` at
`~/.config/opencode/skills/sdd-*/SKILL.md` and `~/.claude/skills/sdd-*/SKILL.md`.
`_shared` and `skill-registry` skills excluded per scan rules.

## Not Included (evaluated, low relevance to this project)

`frontend-ui-engineering` (targets browser/JS UI, not Streamlit), `observability-and-instrumentation`,
`shipping-and-launch`, `performance-optimization`, `browser-testing-with-devtools`,
`deprecation-and-migration`, `idea-refine`, `interview-me`, `context-engineering`,
`doubt-driven-development`, `judgment-day`, `issue-creation`, `comment-writer`,
`cognitive-doc-design`, `code-simplification`, `skill-creator`, `skill-improver`,
`find-skills`, `using-agent-skills`.

## Re-scan

Re-run `sdd-init` skill registry scan if project-level skill directories or
convention files (`AGENTS.md`, `CLAUDE.md`, etc.) are added later.
