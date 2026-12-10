# Check: budget-retro-handhelds-under-100

Checked 2026-12-10 against the cited sources in ops/research/best-retro-handhelds-under-100.md and ops/research/budget-retro-handhelds-under-100.md.

| Claim | Source URL | Verdict | Correction |
|---|---|---|---|
| RG35XX H listed at $50.32 (16 GB config) on 2026-12-10 | https://anbernic.com/products/rg35xx-h | PASS | — |
| RG35XX H: 3.5-inch 640×480 screen | https://www.handheldpicker.com/handhelds/anbernic-rg35xx-h | PASS | — |
| RG35XX H: 3,300 mAh battery | https://www.handheldpicker.com/handhelds/anbernic-rg35xx-h | PASS | — |
| RG35XX H: mini-HDMI port | https://www.handheldpicker.com/handhelds/anbernic-rg35xx-h | PASS | — |
| RG35XX H: runs Linux on H700 chip | https://www.handheldpicker.com/handhelds/anbernic-rg35xx-h | PASS | — |
| RG35XX H: 1 GB LPDDR4, dual microSD, Wi-Fi 5, BT 4.2, 185 g | https://www.handheldpicker.com/handhelds/anbernic-rg35xx-h | PASS | — |
| RG40XX H costs about $9 more than RG35XX H | https://anbernic.com/products/rg40xx-h | PASS | Exact gap is $9.34; "about $9" is acceptable shorthand |
| RG40XX H: $59.66 sale / $69.99 list price | https://anbernic.com/products/rg40xx-h | PASS | — |
| RG40XX H: 4.0-inch 640×480 OCA-laminated panel | https://anbernic.com/products/rg40xx-h | PASS | — |
| RG40XX H: 3,200 mAh battery, 6-hour claim | https://anbernic.com/products/rg40xx-h | PASS | — |
| RG40XX H: H700 chip, 1 GB RAM, Wi-Fi 5, BT 4.2 | https://anbernic.com/products/rg40xx-h | PASS | — |
| RG35XX 2024 listed at $38.59 | https://anbernic.com/products/rg35xx-2024-new | PASS | — |
| RG35XX 2024: 3.5-inch 640×480, H700, 1 GB RAM | https://anbernic.com/products/rg35xx-2024-new | PASS | — |
| RG35XX 2024: 2,600 mAh, 7 hours battery | https://anbernic.com/products/rg35xx-2024-new | PASS | — |
| RG35XX 2024: Anbernic lists a single card option, spec table and variant names disagree on size | https://anbernic.com/products/rg35xx-2024-new | PASS | — |
| Miyoo Mini Plus price $64–$80 | https://www.handheldpicker.com/handhelds/miyoo-mini-plus | PASS | — |
| Miyoo Mini Plus: 3.5-inch 640×480 screen | https://www.handheldpicker.com/handhelds/miyoo-mini-plus | PASS | — |
| Miyoo Mini Plus: 3,000 mAh battery, 128 MB RAM, Wi-Fi, ~160 g | https://www.handheldpicker.com/handhelds/miyoo-mini-plus | PASS | — |
| Miyoo Mini Plus is the smallest 3.5-inch device here | https://www.handheldpicker.com/handhelds/trimui-brick | PASS | TrimUI Brick is 3.2-inch; correct as "smallest 3.5-inch device" |
| TrimUI Smart Pro: $85.99 | https://trimui.net/products/trimui-smart-pro | PASS | — |
| TrimUI Smart Pro: 4.96-inch 1280×720 IPS panel | https://trimui.net/products/trimui-smart-pro | PASS | — |
| TrimUI Smart Pro: A133plus, 4× Cortex-A53, PowerVR GE8300 | https://trimui.net/products/trimui-smart-pro | PASS | — |
| TrimUI Smart Pro: 5,000 mAh, 5-hour claim, 188×80×17 mm | https://trimui.net/products/trimui-smart-pro | PASS | — |
| TrimUI Smart Pro at $86 is within $14 of $100 ceiling | https://trimui.net/products/trimui-smart-pro | PASS | $100 − $85.99 = $14.01 |
| TrimUI Brick: $89.99 | https://trimui.net/products/trimui-brick | PASS | — |
| TrimUI Brick: 3.2-inch 1024×768 panel at ~400 PPI | https://www.handheldpicker.com/handhelds/trimui-brick | PASS | — |
| TrimUI Brick: A133P, 1 GB LPDDR3, 159 g, Wi-Fi, BT 4.2 | https://www.handheldpicker.com/handhelds/trimui-brick | PASS | — |
| TrimUI Brick: 3,000 mAh battery, smallest apart from RG35XX 2024's 2,600 mAh | https://anbernic.com/products/rg35xx-2024-new | PASS | — |
| RG35XX Pro: same H700 chip, 1 GB RAM, 64 GB card in box | https://anbernic.com/products/rg35xxpro | PASS | — |
| RG35XXSP: $52.19, all China variants unavailable on 2026-12-10 | https://anbernic.com/products/rg35xxsp | PASS | — |
| RG35XXSP: 3,300 mAh battery, magnetic lid switch | https://anbernic.com/products/rg35xxsp | PASS | — |
| Anbernic lists one price across China, US, EU variants; availability differs | https://anbernic.com/products/rg40xx-h | PASS | — |
| US variants of RG40XX H out of stock on 2026-12-10 | https://anbernic.com/products/rg40xx-h | PASS | — |
| H700 and A133P cannot do PS2/GameCube | https://www.handheldpicker.com/handhelds/anbernic-rg35xx-h | PASS | Catalogue states "H700 chip with 1GB RAM can't run PS2 or GameCube" |
| No device tested; no hands-on claims | — | PASS | No hands-on language in draft |
| No ROM, BIOS, or piracy links | — | PASS | No such links present |
| "This page carries no affiliate links" | — | PASS | Draft states no affiliate links |

## Notes

- **RG35XX H specs sourcing**: The Anbernic product page (source 1 in research) does not expose full specs in its JSON endpoint; the detailed specs (battery, RAM, ports, weight) come from Handheld Picker catalogue page (source 10 in budget research). The draft says "catalogue entry lists" which correctly attributes these specs.
- **TrimUI Brick price conflict**: trimui.net lists Brick at $89.99; Handheld Picker catalogue says $65–$70. The draft uses the manufacturer store price ($89.99), which is correct for a vendor listing, but the two sources disagree by ~$20. The draft does not cite the catalogue page for Brick price, avoiding the conflict.
- **RG35XX 2024 storage inconsistency**: Anbernic's spec table says "64GB TF/MicroSD" while variants are titled "16GB". The draft correctly notes this discrepancy and advises readers to verify before ordering.
- **Miyoo Mini Plus pricing**: Official store pages failed to load during research; the $64–$80 range comes from Handheld Picker catalogue page. The draft correctly attributes this to "catalogue listings".
- **All prices are snapshots from 2026-12-10** and may change; the draft clearly states this.
- **RG35XX H weight**: Handheld Picker lists ~185g; draft says "185 g body" — matches.
- **RG40XX H OCA lamination**: Anbernic product page states "OCA full lamination" — matches draft.
- **Smart Pro A133plus vs A133P**: TrimUI store page says A133plus; Handheld Picker says A133P for Brick. These are different but related chips; draft correctly distinguishes them.

## FAIL Claims from Previous Check (ops/checks/budget-retro-handhelds-under-100.md) — Now Fixed

| Previous FAIL | Status in Current Draft |
|---|---|
| RG35XX 2024 table showed "—" for battery | FIXED: Table now shows "2,600 mAh, 7 h" |
| RG35XX 2024 "takes a microSD you probably already own" | FIXED: Reworded to "it takes a microSD upgrade like the rest of the family" and notes the spec/variant discrepancy |
| "Anbernic sells several card sizes and some bundles ship with no card at all" | FIXED: Replaced with "Anbernic lists a single card option here, and the spec table and variant names disagree on its size — verify before ordering" |
| "The Mini Plus is the smallest device here" | FIXED: Changed to "The Mini Plus is the smallest 3.5-inch device here" |
| "The 3,000 mAh battery is the smallest here" | FIXED: Changed to "The 3,000 mAh is the smallest battery in this list apart from the RG35XX 2024's 2,600 mAh" |
| "The upgrade path past this point starts around $150" | FIXED: Claim removed entirely |
| "Anbernic prices differ between China and US warehouses" | FIXED: Changed to "Anbernic lists one price across China, US and EU variants, but availability differs by warehouse" |
| HDMI claim "without buying anything else" | FIXED: Changed to "a way to put the thing on a TV, if you have an HDMI cable" |

STATUS: PASS