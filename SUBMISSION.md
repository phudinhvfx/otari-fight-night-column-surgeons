# Submission — Column Surgeons

**Team:** Column Surgeons (team file `name: ours-v18`)
**Machine:** Mac Mini, Apple M4 Pro, 24 GB unified memory, macOS 26.6.2 (arm64), Ollama 0.40.19, Otari 0.54.0
**Model:** one model only — `qwen2.5:3b`, plain public Ollama tag, official digest `357c53fb659c`, 1.93 GB of weights. Requests served locally: 100%.

(Contact email is in the DoraHacks form, not in this public file, as instructed.)

## 1. Fight card

Pasted in full from `fight-card.md` — seed 12345, the scored config (`PRESET=medium`, `ROWS=50`). In this repo the team sits at the root (`team.yml` + `prompts/`); the card's reproduce line shows the path the file had in our working tree (`teams-ours/v18/team.yml`). The file itself is byte-identical: recomputing the referee's team hash (yml + every referenced prompt) over the copy in this repo gives `85cb87535492`, matching the card below. Stock sha256 on the card is the official `13571dac3037`, and the answer-key check is clean.

---
# Fight card: Otari Fight Night

**ours-v18** beat the stock team by **+74.0 points**: net repair 97.5% vs 23.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-01T14:02:16+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: macOS 26.6.2 (arm64)
- CPU: Apple M4 Pro
- RAM: 24 GB
- GPU: Apple M4 Pro (unified memory)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `teams-ours/v18/team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 23.5% | **97.5%** (+74.0) |
| Problems fixed | 44 / 81 | 81 / 81 |
| Clean cells broken | 25 | 2 |
| Cells exactly right (reference) | 76.6% | 99.2% |
| Duplicates kept | 0 | 0 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 28 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 43 | 34 |
| Request seconds (including failures) | 80.1 | 324.4 |
| Requests | 12 | 205 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.2 | 50.5 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 29.4%, amount 92.3%, category 46.4%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 100.0%, amount 100.0%, category 100.0%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 205 |
| Errors | 0 | 0 |
| Prompt tokens | 17572 | 130622 |
| Completion tokens | 6509 | 25317 |
| Avg gateway latency (ms) | 6624 | 1545 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop_junk | qwen2.5:3b | 1 | 3 | 1.4 | 0 | 0 |
| fix_date_map | qwen2.5:3b | 28 | 55 | 46.1 | 0 | 0 |
| fix_vendor | qwen2.5:3b | 55 | 55 | 45.6 | 0 | 0 |
| fix_amount | qwen2.5:3b | 11 | 55 | 38.6 | 0 | 0 |
| fix_category | qwen2.5:3b | 11 | 55 | 38.5 | 0 | 0 |
| fix_date | qwen2.5:3b | 28 | 55 | 48.2 | 0 | 0 |
| fix_note | qwen2.5:3b | 55 | 55 | 48.1 | 0 | 0 |
| dedup_groceries | qwen2.5:3b | 1 | 11 | 7.0 | 0 | 0 |
| dedup_dining | qwen2.5:3b | 1 | 7 | 5.2 | 0 | 0 |
| dedup_transport | qwen2.5:3b | 1 | 8 | 5.3 | 0 | 0 |
| dedup_utilities | qwen2.5:3b | 1 | 5 | 3.7 | 0 | 0 |
| dedup_rent | qwen2.5:3b | 1 | 8 | 6.2 | 0 | 0 |
| dedup_entertainment | qwen2.5:3b | 1 | 6 | 4.2 | 0 | 0 |
| dedup_health | qwen2.5:3b | 1 | 6 | 4.5 | 0 | 0 |
| dedup_office | qwen2.5:3b | 1 | 4 | 2.9 | 0 | 0 |
| dedup2_groceries | qwen2.5:3b | 1 | 9 | 5.0 | 3 | 0 |
| dedup2_dining | qwen2.5:3b | 1 | 6 | 1.7 | 4 | 0 |
| dedup2_transport | qwen2.5:3b | 1 | 7 | 2.5 | 4 | 0 |
| dedup2_utilities | qwen2.5:3b | 1 | 5 | 2.0 | 3 | 0 |
| dedup2_rent | qwen2.5:3b | 1 | 7 | 2.6 | 4 | 0 |
| dedup2_entertainment | qwen2.5:3b | 1 | 6 | 1.7 | 4 | 0 |
| dedup2_health | qwen2.5:3b | 1 | 6 | 1.6 | 4 | 0 |
| dedup2_office | qwen2.5:3b | 1 | 4 | 1.7 | 2 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| drop_junk | 267 | 108 | 0.2% | 0.4% | ollama: 1 |
| fix_date_map | 27640 | 3413 | 19.9% | 14.2% | ollama: 28 |
| fix_vendor | 34184 | 3278 | 24.0% | 14.1% | ollama: 55 |
| fix_amount | 7188 | 3174 | 6.6% | 11.9% | ollama: 11 |
| fix_category | 8051 | 3176 | 7.2% | 11.9% | ollama: 11 |
| fix_date | 25478 | 3715 | 18.7% | 14.9% | ollama: 28 |
| fix_note | 18396 | 3539 | 14.1% | 14.8% | ollama: 55 |
| dedup_groceries | 859 | 615 | 0.9% | 2.2% | ollama: 1 |
| dedup_dining | 636 | 429 | 0.7% | 1.6% | ollama: 1 |
| dedup_transport | 691 | 464 | 0.7% | 1.6% | ollama: 1 |
| dedup_utilities | 526 | 302 | 0.5% | 1.2% | ollama: 1 |
| dedup_rent | 719 | 516 | 0.8% | 1.9% | ollama: 1 |
| dedup_entertainment | 579 | 369 | 0.6% | 1.3% | ollama: 1 |
| dedup_health | 586 | 372 | 0.6% | 1.4% | ollama: 1 |
| dedup_office | 471 | 241 | 0.5% | 0.9% | ollama: 1 |
| dedup2_groceries | 693 | 434 | 0.7% | 1.5% | ollama: 1 |
| dedup2_dining | 528 | 144 | 0.4% | 0.5% | ollama: 1 |
| dedup2_transport | 581 | 216 | 0.5% | 0.8% | ollama: 1 |
| dedup2_utilities | 472 | 146 | 0.4% | 0.6% | ollama: 1 |
| dedup2_rent | 603 | 225 | 0.5% | 0.8% | ollama: 1 |
| dedup2_entertainment | 525 | 147 | 0.4% | 0.5% | ollama: 1 |
| dedup2_health | 532 | 143 | 0.4% | 0.5% | ollama: 1 |
| dedup2_office | 417 | 151 | 0.4% | 0.5% | ollama: 1 |

Most request time: **fix_date** (14.9%). Most tokens: **fix_vendor** (24.0%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 11883
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=teams-ours/v18/team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `85cb87535492`, stock `13571dac3037`.
---

### Does the delta hold? Every run of this exact team

All fights on the machine above, `PRESET=medium`, `ROWS=50`, same team file and prompts (hash `85cb87535492`). The first two are the filter seeds we tuned on; the other six are seeds this team had never run on before — the last two (555, 2026) were reserved and held out until the final crowning comparison.

| Seed | Stock net | Ours net | Delta | Fixed | Clean broken | Dup kept | Junk kept | Request sec |
|---|---|---|---|---|---|---|---|---|
| 12345 | 23.5% | **97.5%** | +74.0 | 81/81 | 2 | 0 | 0 | 324 |
| 20261120 | 47.7% | **95.5%** | +47.8 | 85/88 | 1 | 0 | 0 | 341 |
| 20261128 | 57.1% | **97.1%** | +40.0 | 102/105 | 0 | 0 | 0 | 359 |
| 4242 | 53.8% | **97.8%** | +44.0 | 92/93 | 1 | 0 | 0 | 336 |
| 777 | 58.8% | **97.6%** | +38.8 | 84/85 | 1 | 0 | 0 | 343 |
| 31337 | 59.8% | **97.7%** | +37.9 | 85/87 | 0 | 0 | 0 | 322 |
| 555 (reserved) | 48.4% | **97.9%** | +49.5 | 93/95 | 0 | 0 | 0 | 370 |
| 2026 (reserved) | 51.0% | **91.2%** | +40.2 | 95/102 | 2 | 0 | 0 | 352 |

Eight seeds: **net repair 96.5% average, delta +46.5, 0.9 clean cells broken per fight, 0 duplicates kept, 0 junk kept.** 717 of 736 problems fixed across the panel. On the two reserved seeds it had never seen: 97.9% / 91.2% net — the config generalises; it is not fitted to one seed.

**Fresh-seed verification (run 2026-12-02, after the freeze).** The frozen submission package — this exact repo content, hash unchanged — was then run on ten more seeds that had never been used in any tuning, comparison or report before that evening: 11111, 22222, 33333, 44444, 55555, 66666, 77777, 88888, 99999, 13579. This was a verification pass only; nothing in the team was changed afterwards.

| Seed | Stock net | Ours net | Delta | Fixed | Clean broken | Dup kept | Junk kept |
|---|---|---|---|---|---|---|---|
| 11111 | 43.7% | **95.4%** | +51.7 | 83/87 | 0 | 1 | 0 |
| 22222 | 54.7% | **94.7%** | +40.0 | 91/95 | 1 | 1 | 0 |
| 33333 | 69.4% | **97.6%** | +28.2 | 83/85 | 0 | 0 | 0 |
| 44444 | 57.6% | **91.3%** | +33.7 | 87/92 | 3 | 0 | 0 |
| 55555 | 37.6% | **98.9%** | +61.3 | 92/93 | 0 | 0 | 0 |
| 66666 | 37.8% | **100.0%** | +62.2 | 82/82 | 0 | 0 | 0 |
| 77777 | 47.5% | **90.9%** | +43.4 | 92/99 | 2 | 1 | 0 |
| 88888 | 43.3% | **95.6%** | +52.3 | 86/90 | 0 | 1 | 0 |
| 99999 | 57.8% | **98.8%** | +41.0 | 82/83 | 0 | 0 | 0 |
| 13579 | 61.1% | **90.0%** | +28.9 | 81/90 | 0 | 1 | 0 |

Ten fresh seeds: **net repair 95.3% average, worst seed 90.0%, best seed 100.0% (a perfect fight: 82/82 fixed, 0 broken), 0.6 clean cells broken per fight, 0 junk kept in any fight.** Duplicates are not quite zero on unseen data: 1 kept in 5 of the 10 fights (0.5 per fight) — the sniper pass is very good, not perfect. The note column stays the swing column (85.1% average repair here, pulled down by one 42.9% seed).

**All 18 seeds together: net repair 95.8% average, 1,576 of 1,632 problems fixed (96.6%), worst seed 90.0%, junk kept 0 in every fight.**

For context, we also re-ran the strongest other entry we could test (Quankzx's published team) on this same machine and the same four tuning seeds: net 87.2%, delta +43.2, broken 1.75, dup kept 2.25. This team beats it on every one of those averages — net 97.0% vs 87.2%, delta +51.5 vs +43.2, broken 1.0 vs 1.75, dup kept 0.0 vs 2.25 — and on net and delta in all four individual seeds. Net repair per GB of model weights: **50.3** for this team (97.0 / 1.93 GB) vs 45.2 for that rival average.

## 2. Team

`team.yml` and every prompt it uses are in this repo. The split follows one rule, learned the expensive way: **a stage may only ever touch one column**, so a stage physically cannot break cells outside its job. The one exception runs first and is fenced in by hard copy rules and per-column votes behind it.

Stage by stage, with the measured reason each one exists:

- **Junk routing (`route` on `id`, empty → `drop_junk`, map, batch 20).** Junk rows (repeated headers, TOTAL rows, blank rows) all carry an empty id. Routing them away before any repair stage means no repair prompt ever sees them, and nothing real can be dropped by accident — a drop is only honoured for id-less rows and shared ids. Junk kept: 0 in all eight runs above.
- **Dates get two passes with two *different* prompts** — `fix_date_map` (map, batch 2) early, then `fix_date` (vote, batch 2) after the other votes. The map pass alone lifted date repair by +6 to +13 points in our tests (a focused date-only prompt, not a general clean). The second pass uses a different prompt because the errors are *systematic*, not sampling noise: when we tried 3× self-consistency voting on dates (same prompt, majority wins), date repair did not move at all (79.2 / 82.4 before and after) and cost +80 s. Two decorrelated passes beat three identical samples. New in this version: both date prompts use **2025 examples on purpose** — the old 2026 examples were acting as an attractor, pulling December dates back to January — plus an explicit "December is month 12, never 01" warning and a month self-check before answering. Date repair is now 92.6–100% across all eight seeds (100% on six of them); the December-attractor failure mode is gone.
- **`fix_vendor` (vote, batch 1) — the stage that made the difference.** At batch 5, the model harmonised a whole batch into the same mistake: ALL-CAPS vendors came back untouched, title-case ones got mangled the same way — in our first design, 15 of 20 broken cells were vendor casing. Voting one row at a time removed the shared failure mode entirely: vendor repair 66.7% → 81.0% on our worst seed, and 95.2–100% across the eight seeds of the final team.
- **`fix_amount` (vote, batch 5).** Column-locked, and swap-aware: when the generator swaps amount and category, the number is sitting in the category cell, so the prompt reads it from there and reformats it. Amount repair 94.4–100% across all eight runs.
- **`fix_category` (vote, batch 5).** Gets the synonym table and infers from the vendor when the category cell holds a number (the other half of the swap) or is blank. Category repair 95.8–100%.
- **`fix_note` (vote, batch 1, strict empty-note rule).** This stage exists in this exact form because notes were our biggest source of *broken* cells in earlier designs (see below). The prompt's hard rule: an empty note stays empty; never borrow text from another row. Result across the final team: 0.9 broken cells per fight, down from 6–13 in the generalist designs.
- **Dedup: two passes, `route` by category into 8 buckets, one map stage each (batch 25).** Duplicates share an id *and* a category, so bucketing by category puts every duplicate pair inside a single request where the model can see both copies. The first pass uses the shared `dedup.md` prompt (return the cleaned group). The second pass is new in this version and is a **sniper**: its prompt returns ONLY one flagged row per repeated id, copied exactly, and nothing else — rows it does not flag come back absent, and the referee keeps them as-is (28 such rows on the seed-12345 card, none of them damaged). The sniper catches the pairs the first pass missed: duplicates kept went from 1.0 per fight in the previous version to 0.0 on all eight seeds.

**Why there is no general `clean` stage.** Our early teams had one (a full-row map stage with all the generator facts in the prompt). Cell-level diffs showed it silently rewriting cells outside its job — worst of all, it *filled empty notes with a neighbouring row's note text*, damage no later stage could undo, because the original was simply gone. Removing it and going fully column-locked is what took broken cells from 6–13 per fight to under 1. The batch-3 note vote we tried as a patch had the same disease in miniature (it emitted literal newlines, row ids, and the text `drop: true` into empty notes) — hence the strict batch-1 note vote above.

**Why one 3B model.** Every stage runs the same `qwen2.5:3b`. A second or bigger model doubles loaded weights and halves net repair per GB; nothing we tested with extra capacity beat the batching and prompt fixes. 1.93 GB also fits the 16 GB rerun machine with room to spare.

**Honest limitations.**

- **Slow.** ~322–370 request-seconds per fight (199–227 requests), ~343 on average — roughly twice the leading rival's ~165 s on this machine. The second dedup pass costs ~30 s; we accepted the trade (net/GB 50.0 vs 48.0 for the previous version). We traded time for accuracy; the pound-for-pound seconds component favours them, the per-GB component favours us (50.0 vs 45.2).
- **Notes are now the swing column:** 62.5% note repair on reserved seed 2026 vs 100% on three seeds, and seed 2026 is the softest overall (91.2% net). Under the strict empty-note rule, a note the corruptor blanked is sometimes indistinguishable from a note that was always empty. We chose protecting clean notes over recovering every dirty one.
- **Broken cells ticked up slightly vs the previous version** (0.9 per fight vs 0.4), but fixed counts are higher on every seed and the worst seed improved (91.2 vs 85.2).
- **Dedup is one map request per bucket per pass** — a single point of failure. When that one request misses a pair, it stays missed. Measured duplicates kept: 0 on all eight seeds.
- **Dates:** the December-attractor failure mode is gone (date repair 92.6–100%), but the month self-check lives in the prompt only — nothing pins it at the gateway level.

## 3. Feedback (the friction log)

**Where did setup or the fight slow you down or break?**

Two places. Setup: Otari runs in Docker and must reach Ollama on the host; getting the container→host path right, plus a local quirk where the Docker credential helper fails inside a non-interactive SSH session, cost about the first hour before fight #1 ran. Measurement: the stock team is itself a model pipeline, so the *same seed on the same machine* produced stock net repair between 21.0% and 24.7% across runs — a ±5-point swing. Any improvement smaller than that is invisible in a single fight, so every candidate config had to be averaged over eight seeds; at ~6 minutes a fight, judging one idea cost ~50 minutes. That, more than anything, set the pace of tuning.

**What did you look for in Otari (dashboard, logs, config) and not find?**

A per-cell diff. When a stage rewrites cells outside its job — our full-row clean stage copying one row's note into the next row's empty note — the fight card only shows the damage aggregated as "clean cells broken". Nothing shows *which* cells a stage changed. We found the note leakage only by diffing stage inputs and outputs ourselves (`fight.py compare`). A built-in "show every cell this stage changed" view would have saved hours. Relatedly, nothing surfaces that a vote stage's *batch size* can change the kind of error, not just its frequency: batch-5 vendor votes failed identically on the same rows every run, which looks like a prompt problem and is actually a batching problem.

**Would you put Otari in front of your own local models after this? Why or why not?**

Yes, for batch data-repair work, with eyes open. The gateway logging, the per-stage token/time accounting on the fight card, and the verifiable "100% served locally" line are exactly what I would want in front of a local model doing unglamorous cleaning. What I would want first: the per-cell change view above, and a way to pin a stage to a single column at the gateway level instead of trusting the prompt — our column-locked votes were the most reliable stages precisely because the model *couldn't* touch anything else.

## 4. Video

**Video (2:19, screen recording with the entrant's own voice, English subtitles included):**
https://www.youtube.com/watch?v=O1DvTzT-LEA

The video runs a live fight with a seed picked during the recording (031226): net repair **94.6%** vs the stock team's 50.0% (88 of 92 problems fixed, 1 clean cell broken, 0 duplicates kept), then explains the two hardest problems (dates and duplicates) and the 18-seed average of **95.8%**.
