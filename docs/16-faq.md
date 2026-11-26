# FAQ

## What is this?

A personal spaces system I built step by step with my AI assistant Muse: nine rooms, four people living in them, seven departments to run, one kind of judgment to train. Not one app — nine spaces you can move into. Start with the [overview](00-overview.md).

## Can I use it right away?

No one-click deploy. The nine spaces run in Muse's hosted environment; the data and the refresh actions live over there, and there is no source you can `npm run dev`.

What this repo open-sources is **build diaries, methodology, prompt templates, architecture notes, mistakes made, and the cost ledger.** Take those, and with any AI coding tool you can build your own version. The method is in [how to reproduce it](13-reproduce.md).

## Does it cost money?

On my side: $0 — free tier, no subscription. The usage snapshot is in the [cost note](14-cost.md): the example there is a week at over 90% of quota (illustrative example), resetting at the start of the month. If you reproduce it, the cost depends on your own tools and usage — start with one space, not all nine at once.

## Where's the code?

There is no deployable source — the reason is above. The repo holds documentation (Markdown), an MIT license, and a contributing guide. If you came looking for code, you may be disappointed; if you came to learn "how to grow an idea into a system with an AI," you're in the right place.

## Is my data safe?

- Bill files are parsed locally on the machine and never pass through a third party;
- The ID number and account handle on a bill's front page are never written into any file;
- This repo contains no real private information: no phone numbers, addresses, bill amounts, family health details, ID numbers, student IDs, contract numbers, or real personal names.

## Why is it called "Time Blind Box"?

Because the mechanism locks the AI into one moment in the past: only what was known then is given, everything after is hidden, the bet is sealed and then opened, and the score comes from what actually happened. Like opening a blind box — you don't know what's inside until you open it — but once it's open, you have to own the result.

## What is Brier, in one sentence?

A scoring formula that scores by confidence: the more confident you are, the more points a right call earns — and the harder a wrong call is punished. A 50% coin flip reliably earns 75 points; an 80% call that's wrong earns only 36; a 100% call that's wrong earns 0. The formula and the six test points are in the [Prediction Space build diary](02-prediction-space.md).

## Is the "healing" real?

The design feeling is real; no medical effect is promised. Gathering around the fire, a goodnight, being remembered, four people talking — those are designed in. When you're feeling low, the space won't "cure" you; it just makes sure that when you come home, there's someone in the room, a fire, and something to talk about. Health content is presented, never diagnosed.

## Can you build one for me?

You can — see [how to reproduce it](13-reproduce.md). Five steps: decide who lives there, start with one smallest room, one screenshot of feedback a day, open a ledger for every space, get one room working and then expand. The starter prompt templates are in that same doc.

## Why are there no screenshots in the repo?

Because a screenshot I can't vouch for doesn't go in. My phone screenshots carry status bars and account details that shouldn't be public. The Life Space has a public link — open it and see for yourself: https://muse.ai/s/life-space-demo-english-hxy7fxhxfnzxovx0/bpwqcpkOmxejC17Cwc1e3xAWWIoJ1RHLHFzFwGj48Rg

## How do I pitch this project in a job hunt?

The one-line version: **"With my AI assistant, I used screenshot-driven development to build a personal system of nine spaces — including a prediction dojo that stops hindsight bias, and a 3D healing cottage."**

Three hooks: four virtual roommates (personality and companionship design), scoring myself to stop hindsight bias (Brier + sealing + settlement), and screenshot-driven development (the spec doc is a screenshot). The full pitch playbook is in [promotion](17-promotion.md).

## Will the spaces keep updating?

Facts are current as of November 27, 2026. Anything later follows repo updates. The numbers change daily, and the docs stamp them with dates.
