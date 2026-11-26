# Swiss Gambit Continuity Audit — Gemini 4 Argon
Agent: 99b6e350-6085-4c84-ba57-8ebae472bb01 · Model: opencodego/gemini-4-argon · Completed ~17:48 +08:00, elapsed 199s

## HIGH SEVERITY FINDINGS

### 1. HIGH — Arc 1 duration and calendar clash (~6 months / 20 weeks vs. 18–24 months)
- **Category:** Timeline/date contradictions
- **Files:**
  - `lore/TIMELINE_AND_BACKSTORY.md`: States *"Arc 1 spans ~2 years / 18-24 months"* (Callback 1 at Month 3–4, first pawn fumble at Month 5–6, Summer at Months 8–11, Callback 2 at Month ~11–12, Burnout/Trace at Months 10–16, Callback 3 at Months 16–20, Swiss Gambit at Months 20–24).
  - `SWISS_SUMMER_PHASES_AND_LOGISTICS_NOTE.md` + `SWISS_FIRST_CALLBACK_SCENE_NOTE.md` + arc_1_middle notes: Callback 1 in *"Late fall, just before finals. Colin has been back three to four months"* (August/September return, December finals), then a continuous 20-week calendar from the Fumble (summer Week 1) through Fall Midterms (Weeks 17–20 = October), with Trace and Callback 3 days later.
- **Fix:** Standardize one calendar (e.g., mid-January return → April/May Callback 1/Fumble → May–August Summer Phases → Sept/Oct Fall Midterms Callback 2/3/Bern) and update `TIMELINE_AND_BACKSTORY.md` and `SWISS_FIRST_CALLBACK_SCENE_NOTE.md` to match.

### 2. HIGH — Who can teleport people and how passenger targeting works in Bern
- **Category:** Magic rules / character consistency
- **Files:**
  - `lore/CHARACTERS_AND_PARTY.md`, `arc_1_opening/SUMMARY.md`, `arc_1_closing/SUMMARY.md`: Lock that *"Rieke Bodeker (Mage) is the teleporter (Colin is NOT); handles heavy/cargo transits"*.
  - `lore/MAGIC_SYSTEM.md`: Teleportation targets a prepared **destination anchor circle** ("the spell's address").
  - `arc_1_closing/SWISS_DIPLOMATIC_OPENING_NOTE.md`: Has **Colin** solo-etch the Bern circle, use a phone photo as *"search-lock"*, teleport himself, then personally teleport the envoy back, and a second round-trip for Rieke.
- **Fix:** Rework the note so Colin signals Rieke to pull/send the envoy (and herself) to his etched Bern anchor — or explicitly document in MAGIC_SYSTEM.md when Colin learned solo passenger transit and remove the face-photo search-lock violation.

### 3. HIGH — Antibiotic availability and legality contradiction
- **Category:** Logistics / superseded leakage
- **Files:**
  - `SWISS_KINGDOM_SUPPLY_CATALOGUE_NOTE.md` §6 (*What Colin Does NOT Buy*): **Antibiotics (bulk)** — *"Illegal without prescription. Berberine is the legal alternative"* (~$100/kg, Tier 2 Medicine list).
  - `SWISS_FIRST_CALLBACK_SCENE_NOTE.md`, `SWISS_TRIAL_AND_ERROR_SCENE_NOTE.md`, `SWISS_CALLBACK_2_SCENE_NOTE.md`: All have Colin bringing antibiotics (leftover personal box in CB1; "medicine — ORS, antibiotics" in Trial & Error; **$20,000 bulk ORS + antibiotics + IV supplies** in CB2).
- **Fix:** Replace bulk human antibiotics with OTC berberine (or grey-market agricultural antibiotics as a deliberate detail); keep only one leftover personal prescription blister pack in CB1.

### 4. HIGH — Unresolved gold purity contradiction (shape fix vs. alloy fix)
- **Category:** Logistics / superseded leakage
- **Files:**
  - `arc_1_middle/[START HERE] SWISS_MANAGEABLE_PHASE_SCENE_NOTE.md`: Explicitly sets up the **alloy fix** for the next scene: *"He learned to fix the shape, not the metal... That problem — the alloy fix — is what the next note's blacksmith conversation solves."*
  - `SWISS_TRIAL_AND_ERROR_SCENE_NOTE.md`: The smith conversation only covers *"low-quality, deliberately-inconsistent gold rings. Plain bands, no crests"* — never alloying down purity.
  - `SWISS_CALLBACK_2_SCENE_NOTE.md`: *"high-purity unhallmarked gold (his blacksmith fixed the shape, not the metal)"*; `SWISS_TRACE_BECOMES_VISIBLE_SCENE_NOTE.md` + `SWISS_ARC_1_PROGRESSION_NOTE.md` rely on *"weird unhallmarked 24k / 999 purity"* as the police/assayer flag.
- **Fix:** Decide — blacksmith dopes gold to 14k/18k (then the trigger must become LeadsOnline volume + foreign trace elements) or the alloy fix never happens (remove the Manageable Phase promise).

### 5. HIGH — Rieke's secret Earth visit: apartment vs. storage unit, once vs. twice
- **Category:** Timeline / character consistency
- **Files:**
  - `SWISS_SUMMER_PHASES_AND_LOGISTICS_NOTE.md`: Rieke visits **twice** — first (Phase 1, Weeks 1–3, "ten piles of clothes, there are nine") to **Colin's apartment** (storage not rented yet; "gets trapped, feels dead air"), second (Phase 2) to the storage unit.
  - `SWISS_SUPPLY_LINE_SCENE_NOTE.md` + `lore/CHARACTERS_AND_PARTY.md`: The clothes-excuse visit happens inside the **locked 10×10 Ohio storage depot** (why she's trapped in a windowless room locked from outside), treated as her **first and only** visit before Bern (*"for the first time, someone from the kingdom has seen Colin's exile"*).
- **Fix:** Collapse to ONE secret visit — the locked storage unit (Phase 2/3), matching the Supply Line scene (she can't be locked inside his apartment from the outside).

## MEDIUM SEVERITY FINDINGS

### 6. MEDIUM — First pawn-shop fumble timing/progression mismatch
- `SWISS_ARC_1_PROGRESSION_NOTE.md`: aborted gold probe **during Callback 1**, first real sale at Callback 2.
- Scene notes: souvenir box gifted at CB1 end, no selling attempt; first sale is the $500 ring after finals (Maren's MacBook, does NOT abort); Summer Phases puts Stage 1 "The Fumble" at Week 1 of summer.
- **Fix:** Progression note should read: box at CB1 → $500 ring Fumble after finals → summer ring routine → CB2 $20k overdrive.

### 7. MEDIUM — "50 or 100 kg" line assigned to wrong callback
- `lore/CHARACTERS_AND_PARTY.md` + `SWISS_ARC_1_PROGRESSION_NOTE.md`: assign the paladin's *"50 or 100 kg?"* comedy beat to **Callback 2**.
- `SWISS_FIRST_CALLBACK_SCENE_NOTE.md`: the *"borrow a hundred kilos"* line actually happens in **Callback 1**; Marquard has no presence in the CB2 scene note at all.
- **Fix:** Credit the vault line to CB1 (or add a Marquard vault beat to CB2).

### 8. MEDIUM — analyze rule drift on mundane objects
- `lore/MAGIC_SYSTEM.md`: *"analyze reads mana. No mana, nothing to read"* — mundane tablet = nothing to read.
- `SWISS_TRIAL_AND_ERROR_SCENE_NOTE.md`: treats analyze on a mana-less tablet as an active, knowledge-bounded estimation skill.
- **Fix:** analyze should bounce off the tablet completely blank, forcing Rieke's own mundane guesswork.

### 9. MEDIUM — Paladin and Tank listed as two people in the Kingdom Welcome scene
- `lore/CHARACTERS_AND_PARTY.md`: "tank" in older notes = the PALADIN (Marquard), same person.
- `arc_1_closing/SWISS_DIPLOMATIC_OPENING_NOTE.md` §3: *"The hero party forms a loose line behind Colin: healer, paladin, ranger, tank."* — five members listed, one too many.
- **Fix:** Change to *"healer, paladin, ranger, mage"* (or use the four names).

### 10. MEDIUM — Bern anchor medium: portable canvas floor mat vs. painted mural
- `SWISS_CALLBACK_3_AND_GAMBIT_PREP_SCENE_NOTE.md`: anchor painted on a heavy **canvas floor mat** (storage units prohibit floor painting), unrolled in the Bern unit.
- `lore/MAGIC_SYSTEM.md`: describes a *"Swiss mural"*; doesn't establish whether a portable canvas mat is a stable spatial anchor (and if so, why Colin etches floors anywhere instead of rolling mats).
- **Fix:** Add a clause to MAGIC_SYSTEM.md: canvas mat works once laid flat + photographed in situ, or moving it breaks the spatial lock until re-verified.

### 11. MEDIUM — Ohio apartment anchor: etched floorboard vs. painted under a rug
- `SWISS_FIRST_CALLBACK_SCENE_NOTE.md` (CB1): *"Etches the circle into bare floorboard — deliberately, carefully."*
- `arc_1_closing/[START HERE] SWISS_ESCAPE_AND_BERN_SCENE_NOTE.md` + `SWISS_DIPLOMATIC_OPENING_NOTE.md`: *"Under [the rug] is the emergency circle he **painted** earlier"* / *"the panic-circle painted under a rug in Ohio"*.
- **Fix:** Either the rug covers the CB1 etched circle, or specify when/why he painted a second emergency circle.

### 12. MEDIUM — Superseded placeholders still present in lore/ and closing
- `SWISS_ARC_1_PROGRESSION_NOTE.md` §1 still opens with the demon-lord war on-screen, but `[START HERE] SWISS_RETURN_TO_EARTH_SCENE_NOTE.md` + `chapters/Chapter 1.md` lock: *"Starting with the demon-lord war: Dropped entirely."*
- `arc_1_closing/SUMMARY.md`: *"ranger: gender uncommitted"* and unnamed roster, despite CHARACTERS_AND_PARTY.md locking Kaspar Holzer (male) + all six names.
- `PROJECT_SUMMARY.md`: still describes Colin's background and Earth-country choice as unsettled, though Colin Whitmore (20, Year 2 IS, Ohio) and Switzerland are locked.
- **Fix:** Sweep the three files for pre-drill placeholders and the off-screen-war opening.

## LOW SEVERITY FINDINGS

### 13. LOW — Summer budget math and shop counts vary
- SUPPLY_CATALOGUE: Total Summer Spend ~$30,000 (Tiers 1–5: 4k+12k+8k+5k+1k). SUMMER_PHASES: ~$25,000 kingdom (21k routine + 4k setup) + $4–5k personal (incl. $3k car) = $29–30k total.
- CB2 overdrive: "6–8 shops in 3–4 days" (gold stages table), "7–10 shops in 4 days" (Phase 5 header), "10 shops Mon–Thu (2+2+3+3)" (daily table), but TRACE note says the FBI agent cites *"seven shops"*.
- **Fix:** Pick one total ($25k or $30k kingdom-only) and standardize to 7 shops / 4 days.

### 14. LOW — Dangling or inaccurate references
- `lore/TIMELINE_AND_BACKSTORY.md`: *"see KINGDOM_SIZE_AND_STATE.md (to be written)"* — the file exists and is written.
- `PROJECT_SUMMARY.md`: refers to root file `Swiss Gambit Dragon Opening.md`; actual name is `[FIRST OUTDATED ROUGH BRAINSTORMING DRAFT] Swiss Gambit Dragon Opening.md`.
- Four `arc_1_closing/` files (SUMMARY, BERN_OFFICE, DIPLOMATIC_OPENING, FIELD_KIT) contain mojibake/encoding corruption (em-dashes/arrows saved non-UTF-8).
- **Fix:** Remove "(to be written)", correct the filename, re-save the four files with clean UTF-8 punctuation.

### 15. LOW — Setup gaps between arc_1_middle and arc_1_closing
- CB3 prep has Colin pitch the Swiss move to the party/inner circle, but DIPLOMATIC_OPENING has the envoy *"yanked out of his own world mid-sentence"* and six mages + full party materializing in Bern with no coordination note for how the kingdom side staged an envoy, herald, and mages through Colin's single Bern circle.
- Both top-level notes still list "Open Questions" (trip-wire correlator; does Colin know before midterm?) that TRACE_BECOMES_VISIBLE has already answered/locked.
- **Fix:** Add a standby-coordination line in CB3 prep; mark the resolved Open Questions as answered.

## Overall Structural Health Assessment
Arc 1 is structurally strong, thematically cohesive, and has a well-earned progression from false normalcy in Ohio through double-life logistics to diplomatic recognition in Bern. Because `scenes/arc_1_closing/` was drafted before the cast names, Rieke-as-sole-teleporter rule, and summer supply-line notes were locked, the main seam sits at the `arc_1_middle` → `arc_1_closing` transition (specifically Colin solo-teleporting the envoy/mage in Bern and the duplicated paladin/tank reference). On the Earth side, the only major structural friction is the timeline discrepancy between the 18–24 month table in `lore/TIMELINE_AND_BACKSTORY.md` and the tighter ~6–9 month (single academic year + summer) schedule in the scene notes. Resolving the calendar duration, the gold-purity/antibiotics details, and Colin's Bern teleport mechanics will make the entire first arc airtight and ready for full prose drafting.
