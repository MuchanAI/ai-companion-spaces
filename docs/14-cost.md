# Cost & Token Transparency

> There's no per-space billing breakdown — only orders of magnitude. This page lays out everything known, and says plainly what isn't.

## How much money was spent

**$0.** Free tier, no subscription.

## The usage snapshot (illustrative example)

- Weekly quota used: **over 90%** (illustrative example), resetting at the start of the month;
- Extra token pool barely touched (illustrative example), with plenty left — whether that's enough to carry over is uncertain, and I won't promise anyone it is;
- Subscription price list couldn't be retrieved, so no subscription prices are reported here.

These numbers are illustrative examples, and they change. They're here so you know the order of magnitude — not so you can budget from them.

## Where the money goes (three buckets)

Usage comes mostly from three places:

1. **Background scheduled tasks:** the daily briefings, monitoring, and refreshes;
2. **Space building:** every redesign is a build, and redesign nights burn the most;
3. **The main chat's long context:** the longer the conversation runs, the longer the context gets.

## Which space burns the most tokens (order of magnitude, not exact shares)

The system doesn't provide per-task / per-space token billing, so only magnitudes can be given:

1. **Yuwei News monitoring** (one round every 6 hours): the biggest share right now;
2. **Stocks Space:** the daily 08:50 full update of 55 companies + refreshes during trading;
3. **Xiaohongshu Radar:** one browser sweep a day;
4. **Prediction Space daily generation:** one background generation a day (now switched to manual pull);
5. **Zhihu reminders and Job-Hunting Space refreshes:** once a day each, relatively small.

A single big space rebuild on a redesign night burns the most in one go — one major rebuild costs as much as several days of scheduled tasks.

## Three ways to save tokens (all genuinely used in November 2026)

1. **Manual pull:** the Prediction Space's daily generation went manual — if I don't look, it doesn't generate. Yuwei monitoring was manual for a while too (then went back to automatic every 6 hours, because unread news goes stale, while unread predictions can be backfilled).
2. **Cut auto-generation:** on November 27, 2026, four scheduled tasks were cut in one day (daily AI ground-school polishing, the weekly conversation digest, the daily detail-chasing list, the news illustration backfill).
3. **12-hour refreshes:** a long-term rule set November 25, 2026 — all spaces refresh every 12 hours; daily and lower-frequency refreshes stay as they are.

And one more: **change one thing at a time.** Rework is the biggest token burner there is. Changing ten things, getting five wrong, and reworking three rounds costs far more than changing one thing and getting it right once.

## Honest statement

- There's no per-space billing breakdown, so any claim like "space X is Y% of usage" would be invented. This repo doesn't invent.
- The "over 90%" figure above is an illustrative example — the real quota changes every week.
- If you reproduce this, start with one space, not all nine at once. I've already paid the bill for opening all nine together.
