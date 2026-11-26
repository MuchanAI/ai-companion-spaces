# Time Blind Box Prediction Space Build Diary

> Bet first, seal it, score it when due — a cure for hindsight bias.
> Facts current as of 2026-11-27.
>
> **🔮 [Open the public demo](https://muse.ai/s/shi-jian-mang-he-yu-ce-kong-jian-gong-xsxf7fxhxfl5xxxqc/HfnRkPsfsHwjTFn9rHdcexbJSJUDNPTQ93yx-jb1uHw)** — sample data, all predictions fictional.

## What this space is for

One sentence: **to sharpen my real-world judgment — the ability to pick the right one at a glance, and dodge the wrong one at a glance.**

The core idea, in three lines I set out loud in the early hours of November 27, 2026:

- History repeats itself; human nature doesn't change; there's nothing new under the sun.
- Combine the I Ching + mathematical patterns + the human-nature insight of Dà Bīng and Chanzhong Shuozhan + big data to analyze and forecast events.
- The key mechanism: lock the AI into one moment in the past (give it only what was known then, hide everything that came after), and score it against what actually happened.

The whole concept, in eight words: **bet first, then the spoiler, then the score.**

Three lenses: the I Ching for cycles, human nature for motives, math for probabilities.

## v1: Get the smallest loop working (live 2026-11-27 00:42)

v1 had five parts:

1. **Quick Judgment:** within 10 seconds, give a "follow or avoid" call plus a confidence level on a news item or opportunity. Questions can come automatically from the day's internal briefings, or you can enter your own. The ledger tracks two lines: hit rate on picks, and hit rate on avoids.
2. **Daily Predictions:** each day, read only the five internal briefing archives (Global Big Stories, China Headlines, AI Era Watch, US–China Stocks, Big Tech Briefing) plus Yuwei monitoring flashes — never search the web for news. Layer on the Xiaohongshu Radar's sentiment scores and verbatim comments. The three lenses produce 5–7 sealed predictions.
3. **6 Time Blind Boxes:** the 2007 subprime crisis, the 2000 dot-com bubble, the 2015 leveraged bull market, New Year's Eve 2019, property developers in 2021, inflation in 2022. Only pre-cutoff clues are given; the bet is sealed, then the box is opened and scored on direction + confidence calibration.
4. **Private Prediction Lab (four modules):** finance, US–China stocks, health, and job hunting. Each takes real data from its own space and runs bold experimental predictions, all with confidence levels and settlement dates.
5. **Prediction Ledger:** daily predictions, quick judgments, blind-box records, lab results, and self-sealed future blind boxes — all settled when due (hit / partial hit / miss), checked against reality and reported honestly.

There was a teaching module at first; I had it cut — this space isn't for teaching, it's for training judgment.

One honest note I made when v1 shipped: a full archive of a trillion pages won't fit, so the smallest loop runs on curated real historical snapshots first.

One problem caught during v1 acceptance: the 2007 blind box's opening copy spoiled "Lehman" — it was rewritten in neutral language before it passed. When even the copy counts as a spoiler, you can see how strict this space is about spoilers.

## v2: Rebuilt from my long written plan (done 2026-11-27 01:30)

Less than an hour after v1 went live, I wrote a long plan — seven ideas + five rebuilds. Muse came back with six objections and rulings; I changed a few things; here's what shipped:

### The formula bug: the old formula wasn't pure Brier

This is the most valuable find in v2.

The original formula was the Brier score: betting 80% right earns 96 points. But testing showed **the old formula gave only 21 points for betting 80% wrong**, while the pure Brier formula 100×(1−(1−0.8)²) should give 36. Six test points confirmed it — pure Brier gives 96 / 36 / 75 / 75 / 100 / 0 (80% right = 96, 80% wrong = 36, 50% right or wrong = 75 each, 100% right = 100, 100% wrong = 0). The old formula didn't match, which meant it wasn't pure Brier at all — it was a linear formula, one that rewards bragging.

So v2 switched to pure Brier, and all six test points passed. The "no pain for being wrong" zero-baseline reward formula (100−400×(p−y)²) only lives on as a comparison in a new "Formula Sandbox" tab, where you can drag confidence and switch evidence tiers to see the score difference.

### Three-tier evidence circuit breaker

Every question is tagged with an evidence tier: L1 verified, L2 inferred, L3 rumor. L3 questions are hard-locked at the server to confidence ≤ 60%, and flagged with a red card: "naked rumor question, no evidence."

And one iron rule: **no prediction ever enters the evidence pool — only settled results do.** The 10 rows of speculation in the Radar on November 26, 2026 were removed outright, not discounted.

### The dumb opponent

Every question is scored against a "dumb opponent": nothing ever changes, the historical base rate. Your score minus the dumb opponent's score is your real skill. The blind boxes grew from 6 to 12; the 6 new ones are all twin false-alarm boxes: SVB, the Y2K bug, the Korean Peninsula in 2017, the leaked Evergrande document, the second COVID wave, the October 2018 market crash. If you recognize a box, say so yourself — it goes in a separate "known questions" list.

### You bet first + two ledgers

A daily prediction card seals your confidence and your "follow / wait / don't touch" call before the AI's answer is unsealed. The head-to-head bill lists Brier scores for you, the AI, and the dumb opponent.

Two ledgers, kept separate:

- **Judgment ledger:** confidence is required; scored by Brier.
- **Action ledger:** follow / wait / don't touch + a counterfactual account. Three tiers of rewards and penalties for waiting go only in the action ledger: a calm wait earns +15 restraint points, dodging a noisy trap earns +40 trap-dodge points, missing a proven opportunity costs −15 missed-boat points.

Picking right at a glance and dodging at a glance are recorded in the action ledger.

### Grading locked down

Grading criteria, tripwires, and the seal fingerprint are all fixed when the question is written. Grading adds a tripwire autopsy: right logic + right outcome is full marks; wrong logic + lucky outcome is "poisoned milk" — flagged yellow, not discounted. Settlement cycles now come in three tiers: fast variables 1–7 days, medium variables 1–3 months, slow variables 3–12 months.

### What got cut

The v2 discussion cut more than it added: three-school blind writing, the second look in Quick Judgment, a weekly 100-point energy chip budget, the poisoned-milk / five-poison monthly roundups, and a prediction-market price opponent (empty on China topics). The reasons for each cut are written in the docs — none of it was decided on a whim.

## "I don't get this": the bet-first card rewritten in plain words (2026-11-27 01:39)

After v2 went live, I opened it on my phone, looked at the "bet first" card, took a screenshot, and sent one line:

> "I don't get this. Make it simpler."

The card in the screenshot said "Bet first: seal your judgment, the AI's answer only unseals after sealing" and "How confident are you that this prediction will come true: 50% (50% means wait-and-see; the judgment ledger still scores by Brier)", with a slider below, three buttons (follow / wait / don't touch), and a red button ("Seal my judgment · Unseal the AI's answer").

I replied "yes, change it," and the card became the plain-words version:

- The title became **"You guess first, then see the AI's"**;
- The confidence slider became three big buttons: **"Unlikely" / "Fifty-fifty" / "Very likely"** (the backend still scores them as 25 / 50 / 80);
- "Follow / wait / don't touch" became **"I'm in on this" / "Wait and see" / "Not touching it"**;
- The submit button became **"Written. Now show me the AI's answer"**;
- The whole card no longer contains the words Brier, judgment ledger, action ledger, seal, unseal, or confidence. The status line after answering, and the "grading criteria / tripwire / seal fingerprint" labels inside the question box, were also rewritten as "how we count it right / the reasons written down at the time / a number — once written, it can't be changed."

Everything else — the other sections and the backend scoring — stayed untouched. **Plain words on the surface, hard scores underneath** — that's a standing rule for this space.

## Quick Judgment: first glance + next-day settlement

Quick Judgment keeps only the first glance (within 3 seconds) plus a default next-day settlement; the second look was cut. My words: "I think this Quick Judgment is great — the next day or later, we can settle it and see whether my call was right."

Quick Judgment tracks two lines: how often you picked right (precision) and how little you missed (recall), plus three tiers of response time (within 3 seconds / 4–10 seconds / over 10 seconds).

## Daily generation switched to manual pull (2026-11-27)

Daily predictions used to generate automatically at 13:00 every day. On November 27 I changed my mind: **make it a manual pull I trigger myself** — the Yuwei News monitoring too — "otherwise you search it and I never look at it." When I pull, it backfills anything missed since last time: if I didn't look yesterday, the pull brings yesterday along too.

Later, Yuwei monitoring went back to automatic (every 6 hours), but the Prediction Space's daily generation stayed manual. Stocks unchanged.

## Why it was changed this way (design principles)

1. **The scariest thing isn't guessing wrong — it's leaving yourself a back door.** "Partial hit" is a back door. "Listen to whichever sounds nice" is a back door. Reading someone else's answer first and then saying "I thought so too" is a back door.
2. **Set the standard first, then look at the result.** Grading criteria are locked when the question is written; grading only looks at the criteria and the outcome.
3. **If you can't beat the dumb opponent, it's not skill.** A score with no opponent is just cheering for yourself.
4. **Plain words on the surface, hard scores underneath.** A card nobody understands is useless, no matter how correct its formula is.
