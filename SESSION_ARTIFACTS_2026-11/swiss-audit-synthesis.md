# Swiss Gambit Audit — Consolidated Synthesis & Model Comparison
Written by the orchestrator, 2026-11-25 ~18:10 +08:00
Sources: audit-argon-report.md (Gemini 4 Argon), audit-glm53-report.md (GLM-5.3), audit-qwen4max-report.md (Qwen4 Max) — same prompt, same 25-file scope.

## PART 1 — CONSENSUS FINDINGS (found by all three models)

These are the certain bugs — three independent auditors agree:

1. **Arc duration / calendar clash.** `lore/TIMELINE_AND_BACKSTORY.md` says Arc 1 spans ~18–24 months; the scene notes + summer note run a ~5–9 month single-academic-year calendar (return late summer/fall → finals fumble → 20-week summer schedule → fall midterms CB2/CB3/Bern). Qwen adds the sharpest angle: months 12–20 are simply *never depicted*, and the "~2 years each" thematic resonance depends on that missing span.
2. **Colin solo-teleports passengers in the Bern closing**, violating the locked "Rieke is the only teleporter / kingdom mage does heavy transit" rule (DIPLOMATIC_OPENING §6–10 vs opening+closing SUMMARY locks). All three suggest the same two fixes: either a locked "Colin can do costly amateur single jumps" graduation beat, or Rieke executes the passenger legs via the two-way circle.
3. **Bulk antibiotics are bought** (CB1 souvenir gift, Trial-and-Error "ORS, antibiotics", CB2's $20,000 crisis basket) while the catalogue's own §6 dead-end says "Illegal without prescription. Berberine is the legal alternative." Fix: berberine + ORS + IV (or one scripted grey-market sourcing beat + catalogue update).
4. **Rieke's secret Earth visit exists in two incompatible versions:** summer note = apartment, Phase 1, twice (first trapped visit + later boundary-respecting second visit); Supply Line scene + CHARACTERS lock = the locked 10×10 storage depot, once. All three lean depot-once as canon.
5. **The welcome-scene lineup lists five party members** ("healer, paladin, ranger, tank") — tank IS the paladin (Marquard). The mage is missing from the line. One-word fix.
6. **Apartment anchor medium:** etched into floorboard under the bed in Callback 1 (and MAGIC_SYSTEM's lock) vs "painted under a rug" in the escape scene. Fix: the rug now covers the CB1 etched circle.
7. **`ranger: gender uncommitted`** stale line in arc_1_closing/SUMMARY.md vs locked Kaspar Holzer (male).
8. **Summer spend totals disagree:** $25k (summer note: 21k routine + 4k setup) vs $30k (catalogue tier sum). Qwen adds: the catalogue's $12k Tier-2 medicine double-counts CB2's $20k crisis, which deflates the shortfall drama.
9. **PROJECT_SUMMARY.md is a stale snapshot** (unsettled protagonist background, old root filename) vs locked Colin Whitmore / renamed outdated draft.
10. **Encoding damage (mojibake)** in the arc_1_closing packet (SUMMARY, BERN_OFFICE, DIPLOMATIC_OPENING, FIELD_KIT) + missing SUMMARY.md in arc_1_middle.

## PART 2 — FOUND BY TWO OF THREE (high-confidence)

- **Gold purity contradiction** (Argon #4 + Qwen H2; GLM missed it): Manageable Phase explicitly promises the blacksmith conversation solves the *alloy* problem; Trial-and-Error only fixes *shape* ("low-quality, deliberately-inconsistent rings"); CB2 + Trace then *rely* on "999-pure unhallmarked" gold as the federal flag. Qwen calls it "the most dangerous content bug" because Beat-7 case mechanics depend on which version is true. Recommended: lock "inconsistent shape, still kingdom-pure metal" and make the trace fire on volume + foreign trace elements, not purity alone.
- **CB1 "aborted gold probe" never happens in the scenes** (GLM M2 + Qwen M7): lore says Colin tries a sale at CB1 and aborts; scenes lock the vault line as "filed but not used." First real trace = the Fumble.
- **Superseded demon-lord-war opening still in the progression note** (Argon #12 + Qwen H6) vs START HERE's "Dropped entirely."
- **Healer % breaks the caster pyramid** (GLM L2 + Qwen M5): healers alone = 1–2% of population vs 1–2% = ALL casters. At Germany-size that's ~a million healers, killing the scarcity premise.
- **Bern encampment transit accounting** (GLM M8 + Qwen M10): 25–30 kingdom-side bodies with only two scripted passenger crossings, while the note insists transit is Rieke-gated and expensive. Fix: one shuttle-schedule line.
- **Dangling golem-on-Earth reference** (GLM L4 + Qwen M9): "the last time we sent a golem here, it broke the circle" has no establishing scene.
- **`analyze` rule drift on the mana-less tablet** (Argon #8 + Qwen M15) vs MAGIC_SYSTEM's "analyze reads mana. No mana, nothing to read."
- **Kingdom naming drift** (GLM M12 + Qwen M14): "Iron Ring" vs "Alaric Empire" for the rival; "Frankoish kingdom" and "the Empire" (for Colin's own side!) colliding with the rival-empire framing.
- **Internship death timing** (GLM H5 + Qwen L6): "abandoned at fall-semester start" vs dies mid-Phase-5 at midterms.
- **"(to be written)" stale ref** for KINGDOM_SIZE_AND_STATE.md, which exists (Argon #14 + Qwen L7).
- **"50 or 100 kg" comedy beat** assigned to CB2 in lore but spoken in CB1 (Argon #7 + GLM M8 + Qwen M8 — all three, actually).
- **Shop-count drift for the gold overdrive** (all three; numbers: 6–8 vs 7–10 vs "seven").

## PART 3 — UNIQUE CATCHES (one model only, each verified against the other reports)

**GLM-5.3 unique (3 notable):**
- **H2 — Mirror-stone ping violation (the biggest miss by the other two):** the locked stone is "receive-only, no outgoing channel," yet the entire weekly cargo dock runs on "ping the mage on the mirror stone." Needs a one-way knock function or reroute through the cargo circle.
- **M10 — The dead-mana revelation happens twice** (False Reintegration's crystal fireball already proves it; Magic Experiments re-kills the same hope).
- **M9/L8 — scene-internal logic:** "we had him three hours ago" vs "five hours later"; escape note §9 vs §12 proof-order contradiction.

**Qwen4 Max unique (the accounting layer — nobody else did the math):**
- **H5 — Bern night's mana spend exceeds the field kit's own finite crystal budget** with no recharge accounting; "roughly 90 percent" should be a concrete countable crystal count.
- **M6 — Gold-selling stage tables overshoot the stated $35–40k summer gross** (~$45–70k by the table's own per-visit math).
- **L4 — Phase 5 hour-budget verdict contradiction** (73 hrs used, "Remaining 95", yet "❌ Impossible").
- **Small-object accounting:** five watches for a four-person party; "ninth and tenth" of ten when only one is missing; one phone in the bag dump vs two locked phones; "her own intern" should be "internship"; "iPad" vs the Android tablet; "temporal lock" rule appearing only in the closing; duplicate "third movement" labels.

**Gemini 4 Argon unique:**
- **#10 — The canvas floor-mat anchor rule gap:** CB3-prep commissions a portable canvas mat; MAGIC_SYSTEM never establishes whether an unrolled mat is a stable spatial anchor (and if it is, why does anyone etch floors?). Needs one locking clause either way.
- **#15 — CB3→closing coordination gap** (envoy/herald/six mages materialize with no staging note) + already-answered "Open Questions" still listed as open.

## PART 4 — MODEL COMPARISON (the actual experiment)

| | Gemini 4 Argon | GLM-5.3 | Qwen4 Max |
|---|---|---|---|
| Wall time | **199s** (4× faster) | 818s | 825s |
| Findings | 15 (5H/7M/3L) | 24 (5H/12M/7L) | **37 (8H/15M/14L)** |
| Consensus core (10) | 10/10 | 9/10 (missed gold purity) | 10/10 |
| Best unique work | Anchor-medium rule gap, CB3→closing seam | **Mirror-stone violation**, double revelation, scene-internal logic | **Quantitative accounting** (mana budget, money math, object counts) |
| Style | Clean, tightly evidenced, prose-ready fixes | Balanced narrative + rules view | Exhaustive, spreadsheet-brained, arithmetic-checked |

**Takeaway: the AA Intelligence Index did NOT predict audit depth.** Argon (AA 51) was fastest and caught everything consensus but was the least exhaustive; Qwen4 Max (AA 43, "below average in intelligence" per AA) found 2.5× as much, including the only math-checked findings; GLM-5.3 (AA 32, the cheapest of the three) caught a major rule violation the other two missed. For continuity-audit-style work in this library: **Qwen4 Max for exhaustive passes, Argon when speed matters, GLM-5.3 as a solid budget option.**

## PART 5 — RECOMMENDED RECONCILIATION ORDER (if fixing later)
1. Lock ONE calendar (compress TIMELINE to ~12–14 months OR write the months 12–20 interlude note) — resolves H-tier findings in three files at once.
2. MAGIC_SYSTEM.md one-pass: mirror-stone knock function, canvas-mat anchor clause, analyze wording, "superseded" banner over the Fiverr-mural retained text, Colin's amateur-jump graduation beat (or reroute Bern passenger legs to Rieke).
3. Supply catalogue: antibiotics→berberine everywhere, healer fraction of caster %, spend total reconciliation ($25k), Tier-2 double-count removal.
4. Gold strategy decision (shape vs purity) — pick one, then align Trial-and-Error / CB2 / Trace / Beat 7.
5. Closing packet sweep: party lineup word, Kaspar/gender line, etched-vs-painted anchor, encampment shuttle line, golem plant, elapsed-time line, UTF-8 re-save.
6. Lore hygiene: progression-note opening, naming purge (Frankoish/Empire/Alaric/Iron Ring), PROJECT_SUMMARY refresh, stale refs.
