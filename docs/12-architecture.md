# Architecture Note (in Words)

> No architecture diagram — just a passage of plain words. Diagrams go stale. Words don't.

## Four layers

```
Layer 4: Conversation layer (main chat + reminders)
Layer 3: Scheduling layer (scheduled tasks + manual pulls)
Layer 2: Space layer (the nine spaces)
Layer 1: Data layer (briefing archives, snapshots, ledger, health data files)
```

### Layer 1: Data layer

All the spaces' data lives in files and in the spaces' own server-side data rows:

- **Briefing archives:** Global Big Stories, China Headlines, AI Era Watch, US–China Stocks, Big Tech Briefing — each day's full text is saved. The Prediction Space only reads these archives; it never searches the web for news.
- **Monitoring flashes:** each Yuwei monitoring round's flashes are deduplicated against the day's briefing archives before they're written in.
- **Radar snapshots:** one sweep a day writes the day's snapshot — asset scores, crowds, regions, phenomena, funny roasts.
- **Health data files:** watch → phone health app → synced to disk, on a rolling window covering several weeks (sample).
- **Ledger:** Alipay / WeChat CSVs parsed locally and deduplicated by transaction number — around 3,000 rows (sample data).
- **Space server-side data rows:** each space's own data (the Prediction Space's daily predictions, quick judgments, and blind-box records; the Reading Space's materials and memory entries).

### Layer 2: Space layer

The nine spaces come in two kinds:

- **Static spaces** (like the Life Space): page + data — open it and it works; changes come from rebuilding. Good for "room"-type spaces that are mostly about display and interaction.
- **Full-stack spaces** (like the Prediction Space, Radar, Job-Hunting Space, and Finance Dashboard): page + server-side actions + data rows. Actions can read data, write data, and run generation tasks. Good for spaces that "have to compute something every day."

Either way, changes to a space follow the same road: I say one sentence (or send one screenshot) → the builder changes it → I open it and check.

### Layer 3: Scheduling layer

Scheduled tasks come in three kinds:

- **Daily briefings:** Global Big Stories / China Headlines at 08:00, AI Era Watch / US–China Stocks at 08:37, Big Tech Briefing at 12:00, Radar sweep at 07:57, Stocks Space and Job-Hunting Space refresh at 08:50.
- **Refreshes:** all spaces refresh every 12 hours (a long-term rule set November 25, 2026); the Health Space syncs daily at 08:00 and 14:00.
- **Monitoring:** Yuwei News monitoring runs automatically every 6 hours (changed from 4 hours on November 27, 2026).
- **Manual pulls:** the Prediction Space's daily generation (switched to manual on November 27, 2026) — it only runs when I say so, and a pull backfills the missed days.

Reminders (classes, spending limits, "use me" reminders, Zhihu, big-drop alerts, bill / savings / lease reminders) go through chat, not through spaces.

### Layer 4: Conversation layer

The main chat is the front door: I talk, send screenshots, receive reminders, and receive the monthly / yearly letters. Briefings go to the feed only, not to chat (finalized November 18, 2026); only reminders live in chat.

## An honest boundary

This repo is **NOT one-click-deployable code**. The nine spaces run in Muse's hosted environment; the server-side actions and data rows live over there. There is no source you can `npm run dev`.

So this architecture note gives you **structure and flow**, not a deployment manual. To build your own, use your own toolchain (any AI coding tool works), follow the method in [how to reproduce it](13-reproduce.md), and start from one smallest room.

## Data flow (one full example)

Take "every morning":

1. 07:57 — the Radar sweeps Xiaohongshu / Douyin and writes the day's snapshot;
2. 08:00 — Global Big Stories and China Headlines generate and go to the feed;
3. 08:37 — AI Era Watch and US–China Stocks generate;
4. 08:50 — the Stocks Space and Job-Hunting Space refresh;
5. 12:00 — the Big Tech Briefing;
6. The Prediction Space waits for one word from me, then pulls — reading the archives above and producing 5–7 sealed predictions.

Data flows in one direction only: **archive → space → person.** No space ever writes back into an archive.
