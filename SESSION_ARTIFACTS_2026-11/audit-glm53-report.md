# Swiss Gambit Continuity Audit — GLM-5.3
Agent: 84cef16e-5d3c-4fd1-811c-aa1e1fb8490c · Model: opencodego/glm-5.3 · Completed ~18:02 +08:00, elapsed 818s

All files read (top-level notes, lore/, chapters/, all 16 scene notes, archive skim, old-draft skim).

## HIGH

**H1. The first pawn-shop "fumble" exists in three different calendar slots.**
- `lore/TIMELINE_AND_BACKSTORY.md`: "the fumble (first accidental pawn sale -> macbook, ~month 5–6)" — mid-spring-semester.
- `arc_1_middle/[START HERE] SWISS_MANAGEABLE_PHASE_SCENE_NOTE.md`: fumble anchored to **finals** ("finals -> the box motive -> the first pawn shop -> the macbook"), with Callback 1 already at month 3–4 "late fall, just before finals" — finals land at month ~4 or ~8–9, never 5–6.
- `SWISS_SUMMER_PHASES_AND_LOGISTICS_NOTE.md`: "Stage 1: The Fumble (Week 1)" restages the identical beat (watch + $500 ring, gold bar refused) as **summer week 1**, while `SWISS_FIRST_CALLBACK_SCENE_NOTE.md` locks Callback 1 to late fall.
- **Fix:** Pick one date (spring finals, ~month 8) and update the TIMELINE table and the Summer note's Stage 1 to reference it instead of restaging it.

**H2. Locked "receive-only" mirror stone is used as a two-way pager all summer.**
- `lore/MAGIC_SYSTEM.md`: "receive-only + vague status glow; **no outgoing channel** (he cannot easily talk back)."
- `SWISS_SUMMER_PHASES_AND_LOGISTICS_NOTE.md` Rhythm A step 6 and `SWISS_SUPPLY_LINE_SCENE_NOTE.md` §3: the entire weekly cargo dock runs on "**ping the mage on the mirror stone**" — an outgoing channel the locked rule forbids.
- **Fix:** Either add a locked cheap one-way "knock/signal" function to the mirror stone in MAGIC_SYSTEM.md, or route the ping through the cargo circle instead.

**H3. The escape anchor is etched under the bed in Callback 1 but "painted under a rug" in the escape.**
- `SWISS_FIRST_CALLBACK_SCENE_NOTE.md`: "He drags the bed aside… **etches** the circle into bare floorboard" (and `MAGIC_SYSTEM.md` "Newly locked" agrees: "drag the bed aside, etch the anchor"); `SWISS_SUPPLY_LINE_SCENE_NOTE.md` confirms "the apartment anchor stays as his personal/emergency line (the one the closing escape uses)."
- `arc_1_closing/[START HERE] SWISS_ESCAPE_AND_BERN_SCENE_NOTE.md` §2: "Under it is the **emergency circle he painted earlier**" — revealed by pulling back a **rug**, never established by any prior scene.
- **Fix:** Make the escape use the Callback-1 etched bed anchor, or add one line in Callback 3 prep establishing a second, painted panic circle under a rug.

**H4. Bulk antibiotics are both a locked dead-end and the Callback-2 crisis solution.**
- `SWISS_KINGDOM_SUPPLY_CATALOGUE_NOTE.md` §6: "**Antibiotics (bulk)** — Illegal without prescription. Berberine is the legal alternative."
- `SWISS_CALLBACK_2_SCENE_NOTE.md`: the $20,000 crisis buy is "ORS, **antibiotics**, water purification, IV supplies"; `SWISS_TRIAL_AND_ERROR_SCENE_NOTE.md` §6: "medicine — ORS, **antibiotics**. Works."
- **Fix:** Swap Callback 2's bulk item to berberine + ORS + IV fluids, or rewrite the catalogue dead-end to "bulk prescription antibiotics require a scripted sourcing beat."

**H5. Callback 2 / internship death lands at two different points in the semester.**
- `lore/TIMELINE_AND_BACKSTORY.md`: "~11–12 **CALLBACK 2** (cholera)… internship **abandoned at the fall-semester start**."
- `SWISS_SUMMER_PHASES_AND_LOGISTICS_NOTE.md`: the cholera/$20k overdrive is Phase 5, "**Before Midterms (Weeks 17–20)**", with the internship still part-time in Phase 4 and dying mid-crisis; `SWISS_ARC_1_PROGRESSION_NOTE.md` says "abandoned at Callback 2" (i.e., midterm, not semester start).
- **Fix:** Align TIMELINE to the Summer note (Callback 2 ≈ month 12–14, internship dies mid-Phase 5) and delete "at the fall-semester start."

## MEDIUM

**M1. The mage's secret-visit set piece is duplicated with contradictory boundary logic.**
- Summer note "The Mage's Visits": Phase 1 apartment visit, trigger "**ten piles of clothes**", message "double check next time", Colin "Sets boundary"; Phase 2 storage visit — "She **respects the boundary**."
- `SWISS_SUPPLY_LINE_SCENE_NOTE.md`: the depot visit uses the **same ten-piles trigger and same message**, and the boundary is created *by this visit* ("The boundary gets set — 'you can't just do that'").
- **Fix:** Give the depot visit a different trigger (e.g., curiosity about the gold shelf) and keep the clothes-count trigger on the Phase 1 apartment visit.

**M2. Lore progression note still claims Callback 1 contains a gold-sale attempt the scenes removed.**
- `SWISS_ARC_1_PROGRESSION_NOTE.md`: "callback 1: … gold-selling probe that **he aborts** (first trace)…"
- `SWISS_FIRST_CALLBACK_SCENE_NOTE.md` / opening `SUMMARY.md`: no sale is attempted — the tank's "borrow a hundred kilos" line is "filed but not used"; the first actual sale is the Manageable-Phase fumble.
- **Fix:** Update to "gold temptation spoken, not attempted," and re-point Beat 7's retro-link to the fumble dealer's dormant memory.

**M3. Field kit contents diverge between lore gear note and closing kit note.**
- `lore/GEAR_AND_LOADOUTS.md` Field Kit: hidden bracer, throat charm, ring set, "prepared seals, tags, or ward slips," compact medical supplies, 1–2 mana potions.
- `arc_1_closing/SWISS_FIELD_KIT_CONTENTS_NOTE.md`: "**Nothing else.** No sword, no armor, no dimension pouch" — no bracer/seals/medical.
- **Fix:** Reconcile GEAR_AND_LOADOUTS' field-kit list to the closing canon (or explicitly label the closing kit a "reduced envoy loadout").

**M4. Colin performs a passenger teleport the same packet locks as mage-only.**
- `arc_1_closing/SUMMARY.md` System Rules: "a **kingdom-side mage does the heavy teleports, not Colin**."
- `SWISS_DIPLOMATIC_OPENING_NOTE.md` §4–9: Colin alone etches the Bern circle and ferries the envoy round-trip (the note is self-aware — "the one whose actual job the night's travel has been impersonating").
- **Fix:** Add an explicit carve-out ("Colin can run a single prepared passenger jump at high cost; sustained/heavy transit needs the mage").

**M5. Welcome-scene party lineup splits the paladin and tank into two people.**
- `SWISS_DIPLOMATIC_OPENING_NOTE.md`: "healer, paladin, ranger, **tank**" — four bodies, mage absent from the line.
- `lore/CHARACTERS_AND_PARTY.md`: "tank" = the PALADIN (Marquard), same person.
- **Fix:** Rewrite the line as "healer, mage, ranger, paladin."

**M6. Closing SUMMARY says the ranger's gender is uncommitted while the cast is locked.**
- `arc_1_closing/SUMMARY.md`: "ranger: **gender uncommitted**" vs same file's "Locked cast… Kaspar Holzer (ranger)".
- **Fix:** Delete the "gender uncommitted" line.

**M7. Kingdom-size note says the Church question resolves in Callback 3; the scenes deliberately don't.**
- `lore/KINGDOM_SIZE_AND_STATE.md`: heading "The Church's war-posture — OPEN (**resolved in Callback 3**)" vs its own body "kept open on purpose"; `SWISS_CALLBACK_3_AND_GAMBIT_PREP_SCENE_NOTE.md`: "Leave the Church's final decision **unresolved**".
- **Fix:** Change the heading to "OPEN (planted in Callback 3; resolution deferred)."

**M8. The Bern encampment implies ~10–12 unscripted living-body transits into dead-mana Earth.**
- `SWISS_DIPLOMATIC_OPENING_NOTE.md`: encampment hosts full party, six mages, envoy, "more diplomats than Colin has ever seen," all crossed that night — while the note stresses the mage's ceiling and cuts the Swiss delegation to three.
- **Fix:** Stage one line explaining a kingdom-side mage team running a shuttle schedule during the five hours, or thin the encampment to the party + envoy + Rieke.

**M9. "We had him three hours ago" breaks the night's elapsed time.**
- `SWISS_DIPLOMATIC_OPENING_NOTE.md`: "**Five hours later**" plus crossing, welcoming, signing — yet the closer says the passport desk encounter was "**three hours ago**," and the note calls it "all night."
- **Fix:** Change to "this morning"/"hours ago," or state the elapsed total explicitly.

**M10. The dead-mana revelation happens twice.**
- `SWISS_FALSE_REINTEGRATION_SCENE_NOTE.md` §6: the crystal-backed fireball already proves Earth is mana-dead.
- `SWISS_MAGIC_EXPERIMENTS_SCENE_NOTE.md` §4 then re-kills a "half-hope" that scene 2 already destroyed; opening SUMMARY describes both beats separately without noticing the overlap.
- **Fix:** Reframe the forest scene as emotional confirmation without crystal (homesickness), not the death of a hope already disproven.

**M11. Summer kingdom spend is $25k in one note and $30k in the other.**
- Summer note: "$21,000 + $4,000" (= $25k); Catalogue §5: "**Total Summer Spend: ~$30,000**."
- **Fix:** Reconcile so TRACE's "~$38,000 deposited" stays the only anchor number.

**M12. Rival-faction naming drifts across three placeholders that collide.**
- `KINGDOM_SIZE_AND_STATE.md`: rival = "the **Iron Ring**"; CB3 prep: "'**Alaric Empire**' type"; progression note: "the **Frankoish** kingdom"; catalogue calls Colin's kingdom "**the Empire**" — colliding with the rival "Empire."
- **Fix:** Pick one placeholder per side (e.g., "the Kingdom" vs "the Iron Ring") and purge "Frankoish"/"the Empire"/"Alaric" or mark TBD.

## LOW

**L1.** Gold-overdrive shop counts drift: "6–8 shops / 3–4 days" vs "7–10 shops in 4 days" vs "seven shops" (Trace). Fix: standardize one number.
**L2.** Healer prevalence conflicts with the caster pyramid: CB2 says healers are **1–2% of population**; KINGDOM_SIZE says 1–2% is *all* trained casters. Fix: healers ≈ a fraction of the 1–2%.
**L3.** Maren's "same class" arithmetic is asserted, not computed (two years younger + Colin redoing year-1 credits = a year behind, unless she enrolled early). Fix: state she started college at 17.
**L4.** The golem-on-Earth backstory ("The last time we sent a golem **here**, it broke the circle") is referenced but never established by any scene. Fix: plant it or cut it.
**L5.** Two promised payoffs never fire in Arc 1: (a) gems HELD "for later escalation" never used; (b) the mana crystal never shown to the Swiss as politically valuable (closing only demonstrates gold wealth). Fix: land both in the Bern office or re-label as deliberate Arc 2 setups.
**L6.** Dangling/stale refs: `PROJECT_SUMMARY.md` cites old root filename; `MAGIC_SYSTEM.md` retained text still says "the Swiss **Fiverr mural**" while CB3 prep solves it with a canvas mat by a "local Swiss freelance artist." Fix: update both.
**L7.** Packet hygiene: `arc_1_middle/` has no `SUMMARY.md` (opening and closing folders each have one); closing `SUMMARY.md` contains mojibake ("�" replacing arrows/dashes). Fix: add the middle summary; re-save closing summary as UTF-8.
**L8.** Escape note contradicts its own proof order: §9 has Colin drop the guard's name *first*; §12 says "Order matters: **physical trick first** gives them a box." Fix: rewrite §12 to prescribe "small trick before sidearm."

## Overall assessment
The arc's structural health is strong: the beat spine (false normalcy → three callbacks → trace → gambit → provisional recognition) is complete, every arc-level setup either lands or is explicitly deferred, and the closing packet is the most disciplined material in the project. The real damage is concentrated in the **calendar layer** — the fumble, Callback 2, and the internship's death each have two or three incompatible placements across TIMELINE, the Summer-Phases note, and the scene notes. Second is a small set of **locked-rule collisions** (mirror-stone pings, passenger teleport, bulk antibiotics) where scene-level convenience quietly overrode a MAGIC_SYSTEM or catalogue lock. None of these threaten the premise; a single reconciliation pass over TIMELINE_AND_BACKSTORY.md, the Summer note, and MAGIC_SYSTEM.md would remove almost every HIGH finding.
