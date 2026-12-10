---
description: Run the full retro handheld content pipeline for one topic and publish on PASS.
argument-hint: <topic>
---

# /new-post $ARGUMENTS

Produce one publishable post for the topic `$ARGUMENTS`. No GitHub Action, no scripts, no scheduling — run the agents in order in this session.

## Pipeline

1. **researcher** — brief to `ops/research/<slug>.md`. If it cannot find 3 usable primary sources, stop and report why.
2. **writer** — draft to `drafts/<slug>.md` from that brief only.
3. **fact-checker** — report to `ops/checks/<slug>.md`, ending `STATUS: PASS` or `STATUS: FAIL`.
4. If FAIL: **rewriter**, then **fact-checker** again. Repeat at most 2 rewrite rounds. If still FAIL after round 2, stop and report the failing rows. Do not publish.
5. **humanizer** — voice and rhythm only.
6. **fact-checker** — fresh report. FAIL here means stop and report; no further rewriting.
7. **seo** — title, description, tags, then `drafts/<slug>-social.md` with the X thread and Reels script.

## Publish (only after the final PASS)

- Move the draft to `content/post/<slug>/index.md`.
- Frontmatter: `title`, `description`, `slug`, `date` (today), `categories`, `tags`, and `draft: false`.
- Copy the final check report to `content/post/<slug>/check.md` and the social file to `content/post/<slug>/social.md`.
- Delete the working `drafts/<slug>.md`.

## Report back

Slug, word count, number of claims checked, rewrite rounds used, and the three local URLs. Leave the changes uncommitted for the owner to review.
