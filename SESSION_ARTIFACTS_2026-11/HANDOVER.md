# HANDOVER — Swiss Gambit Audit & Fix Session (2026-11-26 ~12:00 +08:00)

**For:** whoever (human or agent) picks this up after the quota reset / month's end.
**Repo state at handover:** `main` pushed to origin through `1c151f3` — working tree clean except **The Twilight Emperor** folder, which belongs to a *separate concurrent session* ("Auditing .MD"); do not commit those from here.

## What this session accomplished (5 commits, all on origin)

1. `d7465d4` — user's Swiss WIP: named cast (Marquard, Adelheid, Rieke, Kaspar, Maren), three-bucket supply filter, two new middle scene notes
2. `07244cb` — the other session's completed Twilight Emperor line-by-line audit (committed once that session went idle)
3. `a0589f3` — AI-drafted deliverables: `chapters/Chapter 2 (AI DRAFT).md` (~4,150 words, Callback 1 novelized) + `SWISS_ARC_2_BRAINSTORM_DRAFT.md` (5 phases, payoff ledger) — both await author review
4. `1004618` — locked-decision fixes: ~14-month calendar, mirror-stone knock exception, canvas-mat anchor clause, superseded teleport banner, antibiotics→berberine, healer fraction, $24k routine spend + $20k unbudgeted crisis, seven shops, Empire→kingdom
5. `1c151f3` — scene sweeps + hygiene: Rieke-runs-Bern rewrite, gold alloy-tragedy paid off, mojibake repaired (4 closing files), golem plant, depot-only mage visit, all object counts, PROJECT_SUMMARY/progression refresh, `arc_1_middle/SUMMARY.md` created

## The three canon decisions LOCKED with the author (do not relitigate)

1. **Calendar:** Arc 1 = ~14 months; the scene layer is the calendar of record (return late Aug/Sep → CB1 late fall → fumble at December finals → 20-week summer → CB2 at October midterms → trace+CB3 weeks later → Bern ~month 14). "Away 2 years / back 2 years" symmetry is now pure theme, not arithmetic. The kingdom's "a year or more" of coalition-watching is satisfied by the decay chain + the pre-warmed wartime pact.
2. **Gold** (amended 2026-11-26 after the web-search fact-check — see `web-search-results-us-realism.md` and `PENDING_CHANGES_AND_PLAN.md`): early sales stay 24k → the smith alloys new batches to ~18k mid-summer → too late, permanently. The tripwire set is: early-24k records + mid-summer karat shift + volume + the deposit pattern (SARs, pulled once the case has a predicate) — with the foreign trace-element signature confirmed post-knock by lab assay on refiner-retained samples, never at a counter. "You cannot un-log data" is the beat. The dealer pool is a CHOICE, not a constraint (the metro has dozens of buyers; city pawnshops all report daily to LeadsOnline; chains share logs): town anchor + ~5 independent metro shops, ~monthly per shop by Stage 3; the Summer note's "Dealer's read" column is a composite per-dealer POV.
3. **Bern:** Rieke runs ALL transits from the kingdom side through the keyed two-way circle (three arrive: Colin, envoy, Rieke; she runs the night's shuttle hops; Colin etches, keys, translates). No Colin passenger teleports, ever.

## Open follow-ups (in priority order)

1. **Web search queue** — saved at `files/WEB_SEARCH_QUEUE.md` (10 items; item #1 is the author's own question: are US pawn shops effectively legit today?). Author wants it delegated to a research sub agent (**GPT-5.6-Luna or GPT-6.1-Terra**) when unlocked. No web searches were done before the reset per author order.
2. **Psychic Revolution Phase B — PARKED** by author, resuming at month's end. Full deep-dive at `files/psychic-deep-dive-report.md`. The keystone first step is **"The Great Refit note"** (Suez/1941 mica capture re-staged in current canon — it's currently canon-by-reference-only, the CRITICAL continuity warning) with the Westphal's-ledger scene attached; then a LIVE/DEAD/NEEDS-REWORK triage header on `RAW_BRAINSTORM.md` (~80% dead v1 timeline).
3. **Author review** of `Chapter 2 (AI DRAFT).md` and `SWISS_ARC_2_BRAINSTORM_DRAFT.md` — Chapter 2 already matches every locked decision (its header lists them).
4. **Rival-faction working name** — still "'Alaric Empire' type (placeholder)" in lore; the Arc 2 draft uses "the Iron Ring". Author should pick; do not hard-lock it for them.
5. **Subagent economics** (author preference): file-change/delegated work → `opencodego/deepseek-v4.1-flash` (cheap); premium models (Argon/Qwen/GLM) reserved for analysis and generation. Kimi models are BROKEN in this environment (extension issue). Model-comparison results from this session: AA intelligence did NOT predict audit depth — Qwen4 Max (AA 43) found 37 findings incl. all math bugs; Argon (AA 51) was 4× faster but least exhaustive; GLM-5.3 caught a rule violation both missed.

## Where everything lives

Session-state folder (`~/.copilot/session-state/63ad7824-864e-4625-9174-7b8394424dbc/files/`):
- `QUOTA_BURN_PLAN_AND_LOG.md` — full running log incl. quota mechanics research (opencode Go: one shared monthly allowance, 20%/5h window, 50%/week; premium output tokens are what actually drains it)
- `audit-argon-report.md`, `audit-glm53-report.md`, `audit-qwen4max-report.md` — the three raw Swiss Gambit audits
- `swiss-audit-synthesis.md` — consolidated findings + per-model catch/miss comparison + reconciliation order
- `psychic-deep-dive-report.md` — the Psychic Revolution strategic report (board, collapse clock, cascades, rungs, three ranked arc directions, 15 continuity warnings)
- `WEB_SEARCH_QUEUE.md` — parked research items

All Swiss Gambit fixes are IN THE REPO (commits 4–5 above) — the canon files are the source of truth; the session-state files are analysis history.

## Standing instructions from the author (this session)

- Commit often; don't push without approval (approval was given once, 11:46, for this batch only)
- No web searches until told; no Kimi agents ever
- Prefer discussion-before-action on canon decisions; ask before launching subagents
- Keep writing decisions in the repo's plain scene-note style; AI drafts get "(AI DRAFT)"/"(DRAFT)" labels pending review
