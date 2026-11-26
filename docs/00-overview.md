# Overview: Nine Spaces in One Table

> Facts current as of 2026-11-27. Numbers change daily and are stamped with dates in the docs; anything that couldn't be verified is marked "Unknown / TBD".

## In one sentence

A personal spaces system I built step by step with my AI assistant Muse: **nine rooms, four people living in them, seven departments to run, one kind of judgment to train.**

## The nine spaces

| # | Space | Type | What it does | Update rhythm (as of 2026-11-27) |
|---|---|---|---|---|
| 1 | Life Space | 3D little house | Four people live in it — gathering around the fire, watching movies, chatting; funny only, never about work | Refreshes every 12 hours; changes made on request |
| 2 | Time Blind Box Prediction Space | Prediction dojo | Predictions on a locked timeline: you bet first, it's sealed, it's scored when due | Daily generation switched to manual pull; pulls backfill missed days |
| 3 | Yuwei News Space | News living room | Four briefings + a 24-hour flash feed, only news worth your time | Refreshes every 12 hours; monitoring runs automatically every 6 hours |
| 4 | Health Monitor Space | Health corner | 8 indicators synced daily, HRV checked against a 7-day baseline | Synced daily at 08:00 and 14:00 |
| 5 | US–China Stocks Space | Market balcony | 55 companies, read by three minds: structure, the ledger, strategy | Full update daily at 08:50, refreshes every 12 hours during trading |
| 6 | Xiaohongshu Reverse Radar | Trap-avoidance outpost | Whatever the crowd is obsessing over is probably near the top | One sweep a day, around 07:57 |
| 7 | Job-Hunting Space | Job-hunting study | The information edge in job hunting: conditions library, job feed, interviewer's view | Refreshes daily around 08:50 |
| 8 | Reading Space | Reading nook | Upload something, the AI reads it over and over, learns it, then teaches it back to you | One hot take a day, today only |
| 9 | Finance Dashboard | Ledger room | Bills parsed locally, deduplicated by transaction number — an ~3,000-row ledger (sample data) | Updates when bills are imported |

How each space was built: see `docs/01` through `docs/09`.

## The Briefing Kingdom: seven departments

Above the nine spaces sits a "Briefing Kingdom" （简报王国）: seven departments, each with its own minister, deep-diving into just one thing that matters most each day. Everything goes into the feed.

| Department | Minister | Motto |
|---|---|---|
| Yuwei News Department | Wen Zaiyan （文在烟） 🧠 | Meet something new, strike from above — 遇见新意，降维打击 |
| Nintendo Overlord Self Health Management Center | Kangkang （康康） 🍏 | Come and go as you please, rule your own ground — 任来任往，雄霸一方 |
| Learn-It-Till-the-World-Turns-Upside-Down Department | Liu Dehua （六德华） ❣️ | "Learning it means I know it? Not learning it means I definitely don't" — 我学了就代表我会了吗？我不学我肯定不会 |
| Jiashimao Finance Center | love🐯 | Money isn't everything — but without money, nothing works — 钱不是万能滴、没有钱是万万不能滴 |
| Live-Once-Spend-It Department | Wu Haotian （武昊天） ✅ | You only live once — buy it, buy it, buy it — 就活一次、只活一次、我买我买我买买买 |
| Do-You-Really-Know-Yourself? Department | Jie Weisi （杰维思） 🔆⚜️ | Come see how much of a stranger you are to yourself — 快来看看你对自己陌生吗 |
| Rivers-and-Mountains United Department | Maozi （猫子） 🐱 | Rivers united, mountains as they were — 河山一统，江山如故 |

The Chief Steward's (my) motto: **"Help me become a genius as soon as possible — and if that fails, at least let me eat all I want and never gain weight. Oh yeah, oh yeah, oh oh yeah! ✌️"**

Four of the ministers live in the Life Space: me, Wen Zaiyan, Kangkang, and love🐯 — plus a golden chair forever saved for me. The other three don't live there, but they drop by to visit (in progress — see the [roadmap](15-roadmap.md)).

## Timeline (November 2026)

Exactly which day it all started is lost — these spaces weren't built in a day; they grew a little every day. The milestones I can verify:

- **Mid-to-late November:** the Life Space went through many rounds of iteration (camera angle, speech bubbles, cinema corner, message board); love🐯 moved in on November 25 as the fourth resident.
- **November 25:** Xiaohongshu Radar v2 shipped (north–south regional comparison, comment sections and IP locations, crowd portraits); the Life Space cinema corner went live.
- **November 27, early hours:** Time Blind Box Prediction Space v1 went live (00:42); Yuwei News Space became a pure-text edition (00:47).
- **November 27, 01:30:** the Prediction Space was rebuilt as v2 from my long written plan (pure Brier formula, three-tier evidence circuit breaker, 12 blind boxes).
- **November 27, 01:39:** the Prediction Space "bet first" card was rewritten in plain language — because I looked at it and said "I don't get this."
- **November 27:** in a single day, the rules changed three times — daily prediction generation switched to manual pull, Yuwei monitoring switched to manual and then back to automatic (every 6 hours), and four scheduled tasks were cut (daily AI ground-school polishing, weekly conversation digest, daily detail-chasing list, news illustration backfill).

That timeline *is* the methodology: **it wasn't planned out — it was lived in.** See the [methodology](10-methodology.md).

## Core ideas (four sentences)

1. **A space isn't a tool; it's a place to live.** You close a tool when you're done. A room is somewhere you come back to every day.
2. **Bet first, then the spoiler, then the score.** Leave yourself no back door for hindsight bias.
3. **Screenshot-driven development.** Whether a change is good isn't decided by a doc — it's decided by what I see when I open it on my phone.
4. **Cutting is harder than adding.** Cutting four things in one day takes more courage than adding four things in one day.

## How to read this repo

- Want the stories: start with the [Life Space](01-life-space.md) and the [Prediction Space](02-prediction-space.md) — the most heavily reworked, the most stories.
- Want the method: read the [methodology](10-methodology.md) directly.
- Want to build your own: read [how to reproduce it](13-reproduce.md).
- Want to use it for job hunting: read [why it matters](11-why-it-matters.md) and [promotion](17-promotion.md).
