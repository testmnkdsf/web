# Project Status

## Current Stage: Stage 4 — First Post Published Locally
*Pipeline ran end to end. Post awaits owner review; changes uncommitted.*

## Finished
- **Stage 1: Hugo blog with Stack theme live** at https://testmnkdsf.github.io/web/
- **Stage 2: Niche research complete and approved** — decision in `ops/niche-decision.md`
- **Stage 3: Content pipeline** - 6 agents in `.claude/agents/`, `/new-post` command in `.claude/commands/`, voice rules in `ops/style-guide.md`
- **Stage 3b: OpenCode port** - same pipeline in `.opencode/agents/` (subagents with permissions) and `.opencode/commands/new-post.md`; `.claude/` originals kept. Not run yet.
- **Stage 4: First post** — `best-retro-handhelds-under-100` published locally at `content/post/best-retro-handhelds-under-100/` (`index.md`, `check.md`, `social.md`); final check `STATUS: PASS`; working files removed from `drafts/`.

## Next Step
Review the first post and its check report, then commit and push. Keyword map and the 20-page plan are still outstanding.

## Decisions Made So Far
- Language: Rust only (per AGENTS.md)
- Build tool: Cargo
- Hosting: GitHub Pages (static Hugo site)
- Theme: Stack
- Domain: testmnkdsf.github.io/web/
- Niche: **Retro handheld gaming** (approved 2026-12-10)
- Content mode: spec-based comparisons, news and guides from cited public sources — no hands-on testing claims, no ROM/BIOS links
- Repo root for all files: `D:\AI\vscode\web\hugo-blog`
