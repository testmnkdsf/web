# Project Status

## Current Stage: Stage 3 — Content Agents & /new-post
*Pipeline built. First post not yet run.*

## Finished
- **Stage 1: Hugo blog with Stack theme live** at https://testmnkdsf.github.io/web/
- **Stage 2: Niche research complete and approved** — decision in `ops/niche-decision.md`
- **Stage 3: Content pipeline** - 6 agents in `.claude/agents/`, `/new-post` command in `.claude/commands/`, voice rules in `ops/style-guide.md`
- **Stage 3b: OpenCode port** - same pipeline in `.opencode/agents/` (subagents with permissions) and `.opencode/commands/new-post.md`; `.claude/` originals kept. Not run yet.

## Next Step
Run `/new-post <topic>` once to test the pipeline end to end, then review the output before publishing at scale. Keyword map and the 20-page plan are still outstanding.

## Decisions Made So Far
- Language: Rust only (per AGENTS.md)
- Build tool: Cargo
- Hosting: GitHub Pages (static Hugo site)
- Theme: Stack
- Domain: testmnkdsf.github.io/web/
- Niche: **Retro handheld gaming** (approved 2026-12-10)
- Content mode: spec-based comparisons, news and guides from cited public sources — no hands-on testing claims, no ROM/BIOS links
- Repo root for all files: `D:\AI\vscode\web\hugo-blog`
