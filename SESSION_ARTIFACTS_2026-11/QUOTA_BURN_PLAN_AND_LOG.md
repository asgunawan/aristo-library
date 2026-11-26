# Quota Burn — Orchestration Log

**Written by:** the orchestrator agent (GLM-5.3 session), 2026-11-25 ~17:45 +08:00
**Why this file exists:** user is away and their opencode go quota (~24% left, renews in ~18h) might abruptly stop this session. Everything needed to resume is in this file.

## User's standing instructions (from chat)
- Commit first / commit often
- Do NOT ask questions (user unavailable, heading home)
- Note things down often in case the session dies abruptly
- Kimi models (all of them) are BROKEN in this environment (extension issue) — never launch Kimi agents
- Phase 3 (volume burn) is up to the orchestrator's judgment

## Quota mechanics (researched, Nov 2026 sources)
- OpenCode Go $10 plan: ONE shared monthly allowance (~$15 worth of usage) across all paid models; every request charged at that model's token price. NOT request-counted.
- Caps: 20% of monthly allowance per 5-hour window; 50% per week (resets Mon 00:00 UTC). So burning must be spread over ≥2 five-hour windows tonight.
- Burn speed ranking: Kimi K3.1 Pro ≫ Gemini 4 Argon > GLM-5.3 / Qwen3.8 Max / Grok 4.7 > Step 5 > GPT-6 Luna / Haiku / M3.1 Flash ≈ negligible > DeepSeek V4.1 Flash (basically free). OUTPUT tokens are the expensive part ($10–20/M out on premium models).
- Quality: Kimi K3.1 Pro best on Go (TB 67.2%) but broken here. Gemini 4 Argon AA 51. GLM-5.3 mid (TB 41.9%, AA 32, slow). GPT-6 Luna weak agentic (TB 12.6%). Qwen4 Max AA 43.
- GLM-5.3 promo limits expired Nov 22; current ~60% discount is Console pay-as-you-go only, doesn't change Go allowance metering.

## Phase 1 — Swiss Gambit multi-model audit (RUNNING, launched ~17:38)
Identical full-project read-only audit prompts. Project: "Swiss Gambit Dragon Opening" (~25 md files).
| Agent | Model | Agent ID | Status |
|---|---|---|---|
| audit-argon | opencodego/gemini-4-argon | 99b6e350-6085-4c84-ba57-8ebae472bb01 | running |
| audit-glm53 | opencodego/glm-5.3 | 84cef16e-5d3c-4fd1-811c-aa1e1fb8490c | running |
| audit-qwen4max | opencodego/qwen4-max | 1e2d30a5-1c19-4d04-8056-a23e0ddec341 | running |
Audit categories: timeline, magic rules vs MAGIC_SYSTEM.md, characters/gear, supply numbers vs catalogue, archive leakage, dangling refs, arc structure.

Known hazard: agent harness reserves 1M output tokens; on 1M-context models this errored before (Kimi attempt, aborted). If qwen4max (984k ctx) fails the same way, fall back to opencodego/gpt-6-luna or drop to 2-way comparison.

## Plan after Phase 1
1. Synthesize the 2–3 audit reports into one consolidated findings list + per-model catch/miss comparison. Save synthesis to THIS session-state folder (not the repo).
2. Phase 2: Psychic Revolution deep dive on the sharpest model from Phase 1 (folder: "Psychic Revolution and its Consequences").
3. Phase 3 (volume burn, my call): draft scene notes into chapter prose + arc-2 beat sheets, as later waves to respect the 5-hour window cap.

## Git state
- Committed d7465d4 "Name Swiss party cast and add arc middle scene notes" (user's Swiss WIP, 7 files).
- NOT committed: "The Twilight Emperor..." folder changes — those belong to a SEPARATE concurrent session ("Auditing .MD", a73839b6-c38a-4a64-a7cd-9e9f9fe92dd3) still actively writing as of 17:44. Commit them once that session goes idle; check `list_sessions` or `git status` first.
- Branch main, ahead 1 of origin/main. Do NOT push without user approval.

## Running log
- 17:32 — user request: burn quota, ideas
- 17:37 — launched 3 audit agents (incl. Kimi) → user aborted, ordered research-then-plan
- 17:38–17:42 — research: AA model pages, opencode go docs, replicas.dev comparison (findings above)
- 17:43 — plan approved (Argon + GLM-5.3; Kimi replaced by Qwen4 Max); relaunched 3 agents; user left for home
- 17:44 — committed Swiss WIP (d7465d4); discovered concurrent "Auditing .MD" session owns Twilight changes; leaving them uncommitted until idle
- ~17:48 — ARGON AUDIT DONE (199s). 15 findings: 5 HIGH. Full report saved to files/audit-argon-report.md.
- ~18:02 — GLM-5.3 AUDIT DONE (818s): 24 findings; QWEN4 MAX AUDIT DONE (825s): 37 findings. Reports saved to files/audit-glm53-report.md and files/audit-qwen4max-report.md.
- ~18:10 — SYNTHESIS WRITTEN: files/swiss-audit-synthesis.md. Consensus core = 10 findings all models agree on (calendar clash, Colin solo-teleports in Bern, antibiotics, Rieke visit versions, tank/paladin, etched-vs-painted anchor, ranger gender line, $25k vs $30k, stale PROJECT_SUMMARY, mojibake). Unique catches: GLM = mirror-stone ping violation; Qwen = mana-crystal budget accounting + money math; Argon = canvas-mat anchor rule gap. KEY RESULT: AA intelligence did NOT predict audit depth (Qwen 43 found 2.5× what Argon 51 found; GLM 32 caught a violation both missed). Recommended reconciliation order: Part 5 of synthesis.
- ~18:12 — PHASE 2 + 3 LAUNCHED (all background): psychic-deep-dive on qwen4-max (agent 2d5ecede, READ-ONLY, report output); prose-callback1 on gemini-4-argon (agent fd50514d, writes chapters/Chapter N (AI DRAFT).md with audit corrections pre-applied); arc2-beats on glm-5.3 (agent cb31d38d, writes SWISS_ARC_2_BRAINSTORM_DRAFT.md with payoff ledger for the 7 open threads).
- ~18:14 — "Auditing .MD" session finished; committed its Twilight Emperor work as 07244cb (18 files, +320/-44, line-by-line audit vs master markdown). Working tree clean. Branch main now ahead 2 of origin (d7465d4 + 07244cb). Do NOT push without user approval.
- ~18:02 — USER ORDER (not gone home yet): NO MORE SUBAGENTS after the three currently running (psychic-deep-dive 2d5ecede, prose-callback1 fd50514d, arc2-beats cb31d38d). Let those finish, collect, commit, wrap up. Orchestrator (cheap GLM-5.3) continues solo. Dashboard at this point: monthly 87% (was 73% at start — ~14 points burned), 5h window 78% (resets ~19:40), weekly 54%, monthly renewal in ~18h. User has a few hours tomorrow before reset if anything needs a rerun.
- ~18:20 — PROSE-CALLBACK1 DONE (Argon, 223s): created "Swiss Gambit Dragon Opening/chapters/Chapter 2 (AI DRAFT).md" (~4,150 words). Judgment calls: crystal-pulse three-tap knock for the receive-only stone; Kaspar included for the Spotlight Map beat.
- ~18:22 — ARC2-BEATS DONE (GLM-5.3, 263s): created "Swiss Gambit Dragon Opening/SWISS_ARC_2_BRAINSTORM_DRAFT.md" (5 phases, payoff ledger, 3 new callback formats, 6 tonal risk guardrails, 3 title candidates: Swiss Framework Iron Ring / Bern Anchor Dragon Strait / Swiss Ledger Church Winter).
- ~18:25 — Both committed as a0589f3. Working tree clean; branch main ahead 3 of origin (d7465d4, 07244cb, a0589f3). NOT pushed.
- ~18:35 — PSYCHIC DEEP-DIVE DONE (Qwen4 Max, 640s): 48KB report saved to files/psychic-deep-dive-report.md (fixed a UTF-8 mojibake issue on first save). Contents: full board state for all 6 major powers + minors, collapse-clock ranking (Germany = designed expiry date, first), 3 collapse cascades, 5 escalation rungs, 3 ranked arc directions (A "The Refit Winter" Germany 1941-43; B "The Watchman's Shift" Britain; C "The Harvest" USSR), continuity warnings incl. archive dependencies, and a single recommended next writing step: the Suez/Great Refit note (Westphal's ledger scene) — the load-bearing event current canon references but doesn't contain.
- ~18:40 — ALL AGENTS COMPLETE. No subagents running. Final state: 3 commits ahead of origin (d7465d4, 07244cb, a0589f3), working tree clean, nothing pushed. Session-state deliverables: 3 audit reports + synthesis + psychic deep-dive + this log. WRAPPED UP.

## 2026-11-26 morning session (post-research, user-directed, no subagents, no web searches)
- 09:40–11:20 — Three canon decisions discussed and LOCKED with the user: (1) calendar compressed to ~14 months, scene layer as calendar of record, symmetry line becomes pure theme; (2) gold: early sales stay 24k, smith alloys down to ~18k mid-summer, too late (permanent records + foreign trace-element signature + cross-shop karat shift + volume spike are the tripwires); (3) Bern: Rieke runs ALL transits from the kingdom side through the keyed two-way circle; Phase B (Psychic Revolution) parked. Dealer question resolved: he works a small rotating pool (~town anchor + 5 metro shops); "Dealer's read" in the summer note is a composite per-dealer POV.
- Web search queue saved to files/WEB_SEARCH_QUEUE.md (10 items, delegate to Luna/Terra research agent AFTER reset + user go-ahead; user flagged dealers-are-legit-nowadays question as item #1).
- 11:33 — user approved full fix plan. Commit 1004618 (① calendar + ② magic rules + ③ medicine/economics): timeline table rewritten to ~14 months; mirror-stone knock exception; canvas-mat anchor clause; superseded banner over retained teleport text; antibiotics→berberine everywhere except CB1's one personal blister pack; healer fraction of caster 1–2%; summer spend reconciled ~$24k routine + $20k unbudgeted CB2 crisis; shop count locked at seven; Empire→kingdom naming; Stage 0 fumble relabel; Stage-4 per-trip clarification.
- ~11:35–12:05 — Commit 1c151f3 (④ scene sweeps + ⑤ hygiene): D3 Bern rewrite (three arrive, mage already here, locking-glyph phone beat replaces face-photo, shuttle line, crystal-count budget, lineup fix, "this morning" fixes); D2 gold paid in Trial-and-Error + CB2 tripwire + Trace detective speech; golem plant in Supply Line; depot-only mage visit; Magic Experiments reframed to emotional confirmation; watch/clothes/phone/movement/internship/quip fixes; mojibake repaired in 4 closing files (em-dashes + arrows); PROJECT_SUMMARY + progression note refreshed; Church heading, GEAR annotations, Maren age-17 line, Frankoish purge; arc_1_middle/SUMMARY.md written. Verified no targeted stragglers remain in current canon.
- Branch main now 5 commits ahead of origin (d7465d4, 07244cb, a0589f3, 1004618, 1c151f3). NOT pushed (needs user approval). Working tree has only the other session's Twilight Emperor changes.
- 11:46 — PUSHED to origin (e020dda..1c151f3, all 5 commits on main). User preference recorded: for future file-change/delegated work, prefer opencodego/deepseek-v4.1-flash sub agents (cheap); premium models reserved for analysis/generation where quality matters.
- 11:50 — SESSION CONCLUDED at author's request (quota running out; resuming after month's end). Handover written to files/HANDOVER.md — covers git state, the 3 locked canon decisions, open follow-ups (web search queue, Phase B keystone = Great Refit note, Arc 2/Chapter 2 review, rival naming, subagent economics), artifact locations, and the author's standing instructions.
