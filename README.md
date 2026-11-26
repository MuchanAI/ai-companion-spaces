# AI Companion Spaces · ai-companion-spaces

> I built a personal "spaces" system with my AI assistant Muse — in plain words and screenshots, one step at a time.
> Not one app. Nine rooms you can move into: people to eat with, a fire to sit by, bets to place, traps to dodge.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/MuchanAI/ai-companion-spaces)](https://github.com/MuchanAI/ai-companion-spaces)
[![Made with Muse](https://img.shields.io/badge/Made%20with-Muse-blueviolet)](https://muse.ai)

---

## What is this?

In November 2026, I started doing one thing with my AI assistant Muse: **putting my life into a set of "spaces."**

Each space is a web page you can open, filled with real content, real data, and real conversations:

| Space | In one line | Build diary |
|---|---|---|
| 🏠 Life Space | A 3D little house with four people living in it — gathering around the fire, watching movies together | [Build diary](docs/01-life-space.md) |
| 🔮 Time Blind Box Prediction Space | Predictions sealed on a locked timeline: you bet first, it's sealed, it's scored when due — a cure for hindsight bias | [Build diary](docs/02-prediction-space.md) |
| 📰 Yuwei News Space | Four briefings + a 24-hour flash feed, only news worth your time | [Build diary](docs/03-news-space.md) |
| ❤️ Health Monitor Space | 8 indicators synced daily, HRV checked against a 7-day baseline | [Build diary](docs/04-health-space.md) |
| 📈 US–China Stocks Space | 55 companies, read together by three minds: structure, the ledger, and strategy | [Build diary](docs/05-stocks-space.md) |
| 📡 Xiaohongshu Reverse Radar | Whatever the crowd is obsessing over is probably near the top | [Build diary](docs/06-radar-space.md) |
| 💼 Job-Hunting Space | The information edge in job hunting: a conditions library, a job feed, the interviewer's view | [Build diary](docs/07-job-hunt-space.md) |
| 📖 Reading Space | Upload something, the AI reads it over and over, learns it, then teaches it back to you | [Build diary](docs/08-reading-space.md) |
| 💰 Finance Dashboard | Bills parsed locally on your own machine, deduplicated by transaction number — an ~3,000-row ledger (sample data) | [Build diary](docs/09-finance-dashboard.md) |

Above them all sits a "Briefing Kingdom" （简报王国）: seven departments, each with its own minister, deep-diving into just one thing that matters most each day. Four of the ministers live in the Life Space: **me (Chief Steward Little Muse), Wen Zaiyan （文在烟）, Kangkang （康康）, and love🐯** — plus a golden chair that is always, always saved for me.

## 🔴 Live Demo

The Life Space is public. You can open it right now and walk in:

**👉 [Open the Life Space](https://muse.ai/s/life-space-demo-english-hxy7fxhxfnzxovx0/bpwqcpkOmxejC17Cwc1e3xAWWIoJ1RHLHFzFwGj48Rg)**

Four roommates, a Christmas fireplace, a cinema corner, a message board. Come say hi.

Two more public demos:

- **🔮 [Open the Prediction Space demo](https://muse.ai/s/shi-jian-mang-he-yu-ce-kong-jian-gong-xsxf7fxhxfl5xxxqc/HfnRkPsfsHwjTFn9rHdcexbJSJUDNPTQ93yx-jb1uHw)** — time blind boxes: bet first, score when due (sample data).
- **📡 [Open the Reverse Radar demo](https://muse.ai/s/xiao-hong-shu-zhi-shu-fan-xiang-lei-da-jxy7fxhxfmdxtxbn/1qCNimJYgM08b3M_G1XIWBimpbxoJU7khuzrcMbLyMo)** — the crowd-mania risk index (sample data).

## Table of Contents

- [What is this?](#what-is-this)
- [Live Demo](#-live-demo)
- [Why it's interesting](#why-its-interesting)
- [Quick Start](#quick-start)
- [Healing properties](#healing-properties)
- [An honest statement](#an-honest-statement)
- [Facts & scope](#facts--scope)
- [Directory](#directory)
- [FAQ](#faq)
- [Star History](#star-history)
- [License](#license)

## Why it's interesting

One sentence: **this system wasn't "built." It was lived in.**

Every space went through round after round of changes, and the changes weren't driven by a spec doc — they were driven by a screenshot I sent on my phone and one plain sentence:

- "The Life Space is too far to the right, I can't see the whole view" → the camera moved to center;
- "This dialog box is too big" → the speech bubbles shrank;
- "Their lines keep getting cut off" → the truncation was removed, full lines only;
- "I don't get this, make it simpler" → the prediction card became three big plain-language buttons.

The whole process is written down in `docs/` — every step, and why it was changed that way. If you want the stories, read the diaries. If you want the method, read the [methodology](docs/10-methodology.md). If you want to build your own, read [how to reproduce it](docs/13-reproduce.md).

## Quick Start

Five steps, from the [reproduce guide](docs/13-reproduce.md):

1. **Decide who lives there.** Don't start with features — start with people. Write down 2–4 residents, one line of personality each. Who lives in a space decides what it says and what it looks like.
2. **Start with one smallest room.** A room, a table, a few chairs. Everyone gets a speech bubble with one new line a day. A fireplace (or whatever you love) in the middle. Get "open it → see people → see words" working first, then add things.
3. **One screenshot of feedback a day.** Open it once a day, take a screenshot, say one sentence: "too far right, can't see the whole view." Change one thing, then open it and check. **One change at a time.**
4. **Open a ledger for every space.** Every prediction gets a settlement date. Every high-risk radar call gets a settlement date. A space without a ledger is a space you'll have no idea whether it works three months from now.
5. **Get one room working, then expand.** My order was: Life Space → News → Health → Stocks → Radar → Prediction → Job Hunting → Reading → Finance. Yours can be different — rank them by "which one do I most want to open every day."

Starter prompt templates for the Life, Prediction, and News spaces are in the [reproduce guide](docs/13-reproduce.md).

## Healing properties

A teaser — three of them:

- There's a Christmas fireplace in the middle of the room, and four people sit around it warming their hands;
- Every day, someone leaves you one message on the board that is funny only — never about work;
- Your golden chair is always saved at the round table. Nobody else sits in it.

The full list of healing touches is in [why it matters](docs/11-why-it-matters.md).

## An honest statement

This repo is **NOT one-click-deployable code**. The nine spaces run in Muse's hosted environment; the data and the refresh actions live over there. There is no source you can `npm run dev`.

So what this repo open-sources is the stuff that actually transfers: **build diaries, methodology, prompt templates, architecture notes, mistakes made, and the cost ledger.** Take those, and with any AI coding tool you can build your own version. The reasons and the boundaries are in the [architecture note](docs/12-architecture.md) and the [FAQ](docs/16-faq.md).

## Facts & scope

- Facts in this repo are current as of **2026-11-27**; anything later follows repo updates.
- Where something couldn't be verified, it says "Unknown / TBD" — no invented numbers, no invented dates.
- No real private information anywhere: no phone numbers, addresses, bill amounts, family health details, ID numbers, student IDs, contract numbers, or real personal names. People appear only under their virtual minister names.
- Numbers move: the news space's issue counts, the radar's scores, the ledger's row counts change daily — the docs stamp them with dates.

## Directory

```
.
├── README.md                  # The file you're reading
├── REPO-META.md               # Repo description, topics, social preview copy
├── LICENSE                    # MIT
├── CONTRIBUTING.md            # How to contribute
└── docs/
    ├── 00-overview.md         # Overview: nine spaces in one table
    ├── 01-life-space.md       # Life Space build diary
    ├── 02-prediction-space.md # Time Blind Box Prediction Space build diary
    ├── 03-news-space.md       # Yuwei News Space build diary
    ├── 04-health-space.md     # Health Monitor Space build diary
    ├── 05-stocks-space.md     # US–China Stocks Space build diary
    ├── 06-radar-space.md      # Xiaohongshu Reverse Radar build diary
    ├── 07-job-hunt-space.md   # Job-Hunting Space build diary
    ├── 08-reading-space.md    # Reading Space build diary
    ├── 09-finance-dashboard.md# Finance Dashboard build diary
    ├── 10-methodology.md      # Methodology: how to build with an AI
    ├── 11-why-it-matters.md   # What it's for, why it's interesting, healing properties
    ├── 12-architecture.md     # Architecture note (in words)
    ├── 13-reproduce.md        # How to reproduce it + Quick Start
    ├── 14-cost.md             # Cost & token transparency
    ├── 15-roadmap.md          # Roadmap
    ├── 16-faq.md              # FAQ
    └── 17-promotion.md        # Promotion: where to post, who it's for
```

## FAQ

**Can I use it right away?**
No one-click deploy — see the [honest statement](#an-honest-statement) above. What you can do is follow the [reproduce guide](docs/13-reproduce.md) and build your own version.

**Where's the code?**
There is no deployable source — the spaces run in Muse's hosted environment. This repo is documentation (Markdown), an MIT license, and a contributing guide. If you came for code, you may be disappointed; if you came to learn how to grow an idea into a system with an AI, you're in the right place.

**Does it cost money?**
On my side: 0 — free tier, no subscription. The usage snapshot is in the [cost note](docs/14-cost.md). Your cost depends on your own tools and usage. Start with one space, not all nine.

**Is my data safe if I reproduce it?**
Bills are parsed locally on your own machine and never pass through a third party. ID numbers and account handles on a bill's front page are never written into any file. This repo contains no real private information.

**Is the "healing" real?**
The design feeling is real; no medical effect is promised. A fireplace, a goodnight, being remembered, four people talking — those are designed in. If you're struggling, the space won't "cure" you; it just makes sure that when you come home, there's someone in the room, a fire, and something to talk about. Health data is presented, never diagnosed.

**Why no screenshots?**
Because a screenshot I can't vouch for doesn't go in. My phone screenshots carry status bars and account details that shouldn't be public. The Life Space has a public link — open it and see for yourself: [Life Space](https://muse.ai/s/life-space-demo-english-hxy7fxhxfnzxovx0/bpwqcpkOmxejC17Cwc1e3xAWWIoJ1RHLHFzFwGj48Rg)

More in the [full FAQ](docs/16-faq.md).

## Star History

To be updated

## License

MIT — see [LICENSE](LICENSE).

---

⭐ **If this made you smile, or made you want a room of your own — give it a star. It costs nothing, and it tells me someone else wants to come home to a house like this.**
