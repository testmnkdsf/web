# AGENTS.md

Project instructions for this repo. `CLAUDE.md` includes this file.

## Session rules

- Read `ops/STATUS.md` at the start of every session.
- Update `ops/STATUS.md` at the end of every session.
- Write every new file inside this repo root (`D:\AI\vscode\web\hugo-blog`) only.
- Commit without pushing unless the owner says otherwise.

## Language rule

- Write all code in Rust. Never use Python, even for small scripts or tools.
- Use Cargo for projects (`cargo new`, `cargo build`, `cargo run`, `cargo test`).
- If a task would normally use Python, solve it in Rust instead.
- Only use another language if the owner explicitly asks for it.

## Niche

**Retro handheld gaming** — dedicated handheld emulation devices (Anbernic, Retroid, Miyoo, AYN, TrimUI), firmware, and emulator performance. Approved 2026-12-10; full analysis in `ops/niche-decision.md`.

**Target reader:** 28–45, lapsed gamer with nostalgia for GBA/PS1/GBA-era titles. Pain points: too many near-identical models, firmware jargon, fear of buying a dud. Desires: one honest "buy this one" answer and a device working within 20 minutes. Clicks "which one for my budget"; shares "it plays everything for $60".

**Content pillars:**
1. Device buying guides by budget and use case.
2. Firmware and setup walkthroughs (OnionOS, muOS, MinUI).
3. Emulator and console compatibility/performance references.
4. Head-to-head device comparisons.
5. Retro game roundups that also feed X threads and Reels scripts.

## Content rules

- Never link to ROMs or BIOS files.
- Never claim hands-on testing, ownership, or photography of a device.
- Write spec-based comparisons, news, and guides only, and cite a public source for every factual claim.
- Label any paid or loaned review unit, and never accept payment for a ranking.
