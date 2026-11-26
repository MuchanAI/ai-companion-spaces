# Health Monitor Space Build Diary

> Synced daily. Presented, never diagnosed. The roast is funny only — never at the expense of an abnormal reading.
> Facts current as of 2026-11-27.

## What this space is for

A 3D Muse figure (round head, cream-white shell, dark face screen with glowing eyes + a smile, a small spark on its chest) stands in the middle of the screen, rotating freely in every direction. Around it are 8 health indicators, synced twice a day — 08:00 in the morning and 14:00 in the afternoon.

The 8 indicators: HRV (heart rate variability), resting heart rate, steps, blood oxygen, breathing, active energy, weight, and sleep.

## Design principles: three lines

### 1. Present only, never diagnose

HRV reads the tension–recovery state of the autonomic nervous system — it isn't your mood itself. Blood oxygen, breathing, and the rest are listed as numbers and changes; the space never concludes "sick / not sick." A one-word daily mood is used only for calibration, never for verdicts.

The weekly summary adds an HRV stress curve cross-checked against mood, plus a passage of general health information based on that week's real data — general information, not a diagnosis.

### 2. The HRV comparison zone: compare yourself to yourself, not to others

The space has an HRV comparison zone: day by day it lists the HRV value against the 7-day baseline, the percentage, and a label — more than 15% above means leaning relaxed, within ±15% means steady, more than 15% below means leaning tense. It refreshes automatically with each sync; where data is missing, it stays blank — numbers are never invented.

Judgment is only ever against your own baseline, never against any "standard value." That's the most important design rule in the whole space: **your body is only ever compared to yesterday's you.**

### 3. Sleep is told in hours, never in minutes

A rule I set out loud on November 26, 2026: sleep duration is always given in hours, never in minutes. For example: 6.5 hours of sleep (sample) — not 390 minutes. The Health Space and the chat reports both follow this, and past nights were rewritten to match.

The reason is simple: minutes are for machines to read; hours are for people. "6.5 hours" tells me in one listen how last night went; "390 minutes" makes me do mental arithmetic.

## The sync trap: data arriving ≠ file landing

The health data chain runs watch → phone health app → sync into the space. It has thrown several "false signals": the sync side said the data had arrived, but the file hadn't actually landed on disk.

So the space has an iron rule: the real test is the modification time and contents of the files actually written by the twice-daily syncs — only after verification does a refresh go out. No verification, no refresh, no report, no invented numbers.

The same indicator can also flip several times in one day (one night's sleep once appeared in three versions). The rule: chat corrections only ever send the latest authoritative version, and say plainly which version counts — never lock in the morning version before the afternoon sync has had its say.

## The roast: rewritten every sync, no stale numbers

Under each of the 8 indicators sits a funny roast, rewritten from the new numbers at every sync — never an old roast carrying old numbers. Health roasts only tease the wording; they never joke about abnormal readings.

## Numbers as of 2026-11-27

- Data window: a rolling window of several weeks (sample).
- Sync frequency: twice a day (08:00, 14:00).
- Indicators: 8.

The actual values are personal health data and are not published in this repo. If you want to reproduce it, use your own devices and your own data, and build the same structure.
