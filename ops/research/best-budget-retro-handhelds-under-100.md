# Brief: Best Budget Retro Handhelds Under $100

## Sources

1. **RetroDodo: "ANBERNIC RG35XX Plus Review - A Near Flawless $65 Handheld"** — retrododo.com/anbernic-rg35xx-plus-review/ — RetroDodo — date unknown (2024) — RG35XX Plus price (~$65), "near flawless" verdict, Dreamcast performance claim
2. **RetroDodo: "ANBERNIC RG40XX H Review - A Reliable Budget Retro Handheld"** — retrododo.com/anbernic-rg40xx-h-review/ — RetroDodo — date unknown (2024) — RG40XX H price ($69.99), comfort 9.5/10, UX 5/10
3. **RetroDodo: "Miyoo Mini Plus Review - Is Bigger Actually Better?"** — retrododo.com/miyoo-mini-plus/ — RetroDodo — date unknown (2024) — Miyoo Mini Plus specs (SSD202D, 128MB RAM, 3.5" 640×480, 3000mAh), OnionOS context
4. **RetroDodo: "TRIMUI Brick Review - A Superb EDC Retro Handheld"** — retrododo.com/trimui-brick-review-a-superb-edc-retro-handheld/ — RetroDodo — date unknown (2024) — TrimUI Brick specs (A133P, 1GB RAM, 3.2" 1024×768, 3000mAh), MinUI/NextUI support
5. **RetroDodo: "The Smart Pro is Trimui's New BIG Console"** — retrododo.com/trimui-smart-pro/ — RetroDodo — date unknown (2024) — TrimUI Smart Pro specs (A133 Plus @2.0GHz, 1GB RAM, 5" 1280×720, 4000mAh)
6. **RetroDodo: "Retroid Pocket 2S Specs, Pricing & Release Date Revealed"** — retrododo.com/retroid-pocket-2s-specs-price-release-date/ — RetroDodo — date unknown (2024) — Retroid Pocket 2S specs (Unisoc T610, 3/4GB RAM, 3.5" 640×480, 4000mAh, Android 11, $99)
7. **RetroDodo: "Retroid Pocket 2S Review - The Best Handheld Under $100?"** — retrododo.com/retroid-pocket-2s-review/ — RetroDodo — date unknown (2024) — RP2S positioning, performance context
8. **OnionUI Wiki: "2. Emulators and Ports"** — github.com/OnionUI/Onion/wiki/2.-Emulators-and-Ports/cc618fbe8cc1f4de88e138e6fd6b042378d987ed — OnionUI — date unknown — Miyoo Mini Plus cores: GBA (lr-gpsp, lr-mgba), PS1 (lr-pcsx-rearmed), N64 (not listed), Dreamcast (lr-vemulator VMU only)
9. **GitHub: "mr-finster/miyoo64 - N64 games for Miyoo Mini via decomp ports"** — github.com/mr-finster/miyoo64 — mr-finster — date unknown — 15 native N64 decomp ports (Mario 64, OoT, MM, DKR, etc.) running 20-30fps on Miyoo Mini/Plus
10. **GitHub: "OnionUI/Onion Discussion #635 - Performance regression in 4.1.0 due to gpSP → mGBA"** — github.com/OnionUI/Onion/discussions/635 — OnionUI — date unknown — GBA core switch caused regressions; gpSP runs ~59.7fps, mGBA struggles on demanding titles
11. **GitHub: "OnionUI/Onion Issue #768 - implement an 'on the fly overclock feature'"** — github.com/OnionUI/Onion/issues/768 — OnionUI — date unknown — Miyoo Mini Plus overclock to ~1900MHz (1800MHz stable), ~20% uplift
12. **Anbernic Official: "ANBERNIC RG35XX Plus" product page** — anbernic.com/products/rg35xx-plus — Anbernic — 2023-11 — H700 quad-core A53 @1.5GHz, Mali-G31 MP2, 1GB LPDDR4, 3.5" 640×480 OCA, 3300mAh, Linux, 5GHz WiFi/BT, $55-65
13. **Anbernic Official: "ANBERNIC RG40XX H" product page** — anbernic.com/products/rg40xx-h — Anbernic — 2024 — H700 quad-core A53 @1.5GHz, Mali-G31 MP2, 1GB LPDDR4, 4.0" 640×480 OCA, HDMI via USB-C, dual TF slots, Hall sticks
14. **GitHub: "symbuzzer/anbernic-h700-fw-comparing - Firmware comparison for H700 devices"** — github.com/symbuzzer/anbernic-h700-fw-comparing — symbuzzer — 2026-02-16 — muOS stable for RG35XX Plus/H/SP, RG40XX H/V; HDMI support, WiFi/WPA3, no Bluetooth; PortMaster support
15. **MustardOS Docs: "MuOS Systems and Emulator Cores"** — muos.dev/systems — MustardOS — date unknown — muOS supports PS1 (PCSX ReARMed default, DuckStation, Beetle, SwanStation), N64 (Mupen64Plus Next default, ParaLLel, standalone), Dreamcast (Flycast VL default, Flycast, Flycast Xtreme, Morpheuscast, standalone)
16. **Retro Game Corps: "Retroid Pocket 2 Starter Guide"** — retrogamecorps.com/2022/01/16/retroid-pocket-2-starter-guide — Retro Game Corps — 2022-01-16 — RP2S: DuckStation (PS1), Mupen64Plus FZ (N64), Redream (Dreamcast, frameskip ON, 480p for RP2+)

## Claims

| Claim | Source | Confidence |
|-------|--------|------------|
| Anbernic RG35XX Plus: Allwinner H700 (4× A53 @1.5GHz), Mali-G31 MP2, 1GB LPDDR4, 3.5" 640×480 OCA, 3300mAh, Linux, 5GHz WiFi/BT, $55-65 | 12 | High |
| Anbernic RG40XX H: H700, Mali-G31 MP2, 1GB LPDDR4, 4.0" 640×480 OCA, HDMI via USB-C, dual TF slots, Hall sticks with RGB | 13 | High |
| RG35XX Plus price ~$65; RetroDodo calls it "near flawless" with Dreamcast performance | 1 | Medium (reviewer claim, not measured) |
| RG40XX H price $69.99; comfort 9.5/10, UX 5/10 | 2 | Medium |
| Miyoo Mini Plus: SigmaStar SSD202D dual A7 @1.2GHz, 128MB RAM, 3.5" 640×480, 3000mAh, no GPU (raw framebuffer) | 3, 8 | High |
| OnionOS on Miyoo Mini Plus: GBA cores lr-gpsp (fast, ~59.7fps) and lr-mgba (accurate, slower); PS1 core lr-pcsx-rearmed; N64 not listed; Dreamcast only VMU (lr-vemulator) | 8 | High |
| Miyoo Mini Plus N64 via native decomp ports (miyoo64): 15 games (Mario 64, OoT, MM, DKR, etc.) at 20-30fps | 9 | High |
| OnionOS 4.1+ switched GBA default from gpSP to mGBA causing regressions on demanding titles | 10 | High |
| Miyoo Mini Plus overclock to ~1900MHz (1800MHz stable) yields ~20% uplift | 11 | Medium |
| TrimUI Brick: A133P @1.8GHz, PowerVR GE8300 @660MHz, 1GB LPDDR3/4x, 3.2" 1024×768, 3000mAh, 8GB eMMC + microSD | 4 | High |
| TrimUI Smart Pro: A133 Plus @2.0GHz, PowerVR GE8300 @660MHz, 1GB LPDDR3/4x, 5" 1280×720, 4000mAh, 8GB eMMC + microSD | 5 | High |
| TrimUI Brick/Smart Pro: MinUI Legacy support, NextUI active development (LoveRetro/NextUI) | 4, 5 | High |
| Retroid Pocket 2S: Unisoc T610 (2×A75 + 6×A55 @1.8GHz), Mali G52 MC2, 3/4GB RAM, 3.5" 640×480 touch, 4000mAh, Android 11, HDMI 480p, $99 | 6, 7 | High |
| RP2S PS1: DuckStation; N64: Mupen64Plus FZ; Dreamcast: Redream (frameskip ON, 480p) | 16 | Medium (guide for RP2, applicable to RP2S) |
| muOS on H700 devices (RG35XX Plus, RG40XX H): stable, HDMI support, WiFi/WPA3, no native Bluetooth, PortMaster support | 14 | High |
| muOS PS1 cores: PCSX ReARMed (default), DuckStation, Beetle PSX, SwanStation | 15 | High |
| muOS N64 cores: Mupen64Plus Next (default), ParaLLel N64, Mupen64Plus, Ludicrous N64, standalone variants | 15 | High |
| muOS Dreamcast cores: Flycast VL (default), Flycast, Flycast Xtreme, Morpheuscast, standalone Flycast | 15 | High |

## Open Questions

1. **Anbernic RG35XX Plus / RG40XX H actual PS1/N64/Dreamcast frame rates on muOS** — muOS docs list cores but no performance numbers. Need benchmarks from Retro Game Corps or similar for H700 devices on muOS.
2. **TrimUI Brick/Smart Pro PS1/N64/Dreamcast performance on NextUI** — NextUI repo claims "rebuilt emulator cores" but no public benchmark data found.
3. **Retroid Pocket 2S Dreamcast Redream real-world compatibility list** — Redream compatibility varies by title; need specific game results for RP2S Unisoc T610.
4. **Miyoo Mini Plus Dreamcast Flycast standalone performance** — Onion Wiki only lists VMU emulator; need confirmation Flycast standalone is unusable on SSD202D.
5. **muOS Bluetooth via third-party apps: which apps work** — muOS comparison says "possible with 3rd party apps" but doesn't name them.
6. **Retroid Pocket 2S vs Anbernic H700 devices head-to-head on N64/Dreamcast** — Unisoc T610 significantly more powerful than H700; need comparative data.
7. **Anbernic RG28XX ($40) specs and emulation limits** — Mentioned in RetroDodo roundup but no detailed source captured; no shoulder buttons, no analog stick.
8. **Current street prices (Dec 2026) for all devices** — All sources appear 2024; prices may have shifted.