# Promotion: Where to Post, Who It's For

> Promotion isn't shouting. It's bringing the right people to the right door.

## Where to post

| Channel | Post what | Why |
|---|---|---|
| GitHub | The whole repo | Home base. Paste the link directly when job hunting. |
| X | The launch post below + the repo link | The English abstract in the README pastes straight in. Good for AI-building and build-in-public crowds. |
| Hacker News | A Show HN post: the method + the Life Space link | Readers here care about "screenshot-driven development" and "anti-hindsight-bias scoring." Lead with the method, not the vibe. |
| Reddit | r/SideProject, r/ChatGPT, r/productivity, r/selfhosted-adjacent subs (check each sub's rules first) | Different subs want different angles: SideProject wants the build story, ChatGPT wants the AI-collaboration method, productivity wants the judgment training. |
| Product Hunt | A launch listing: Life Space link as the demo, repo as the "product" | The 3D house is the demo people can open in one click. Frame it as "a home you build with an AI," not as a SaaS. |

(The Chinese version of this doc also lists V2EX, Xiaohongshu, Jike, ShaoShupai, and Zhihu — same playbook, Chinese-speaking audiences.)

## Best posting times (suggestions, not guarantees)

- **X:** weekday mornings US time (08:00–10:00 ET) or Sunday evening US time, when build-in-public posts get the most replies. Post the launch thread, then reply to your own thread with the Life Space link so the link doesn't get buried.
- **Hacker News:** weekday mornings US Pacific time (08:00–10:00 PT), when Show HN posts get their first readers. Don't post on Friday afternoon — it slides off the front page over the weekend.
- **Reddit:** weekday mornings US Eastern time (09:00–11:00 ET) for r/SideProject; each sub has its own rhythm, so check the sub's "best time" norm and its self-promotion rules before posting.
- **Product Hunt:** launch at 00:01 PT (midnight Pacific) so the listing gets the full 24 hours; line up the first comments and the X thread for the same morning.

These are commonly suggested windows — treat them as a starting guess, not a promise. If a post flops, repost with a different hook a week later rather than the same text the next day.

## Who it's for

### 1. Job hunting: hiring managers for AI product / ops / content / ed-tech roles

Show them three things:

- **The README:** one sentence that says what this is;
- **The Prediction Space build diary:** the Brier-formula bug hunt, sealed scoring, the evidence circuit breaker — that's product sense and methodology;
- **The Life Space link:** open it and play with it. That's the portfolio piece.

One-line version: **"With my AI assistant, I used screenshot-driven development to build a personal system of nine spaces — including a prediction dojo that stops hindsight bias, and a 3D healing cottage."**

### 2. Fellow builders: people into AI collaboration, personal knowledge management, and healing products

Show them the methodology and the healing list. They don't care whether you're job hunting — they care "can I build one of these too?" The answer is in [how to reproduce it](13-reproduce.md).

### 3. Classmates and friends

Just show them the Life Space link. Open it, gather around the fire, watch the four of them talk. Nothing needs explaining.

## Three title hooks

1. **"I built a house with my AI — four roommates live in it, and one chair is always saved for me."**
2. **"My AI scores my predictions with a Brier formula — so I can never say 'I knew it all along' again."**
3. **"My spec doc is a phone screenshot and one sentence. I cut four features in one day — and the project got better."**

## Launch post draft (X / Hacker News / Reddit — adapt the first line per channel)

> I didn't build an app. I built a house — with my AI.
>
> Nine rooms, four roommates, seven departments, one rule: bet first, then look at the answer.
>
> The Life Space is a 3D cottage where four virtual roommates live: a news minister, a health minister, a finance minister, and me. They leave funny messages every day (never about work), gather around a Christmas fireplace, and watch movies together. One golden chair at the table is always saved for me — nobody else sits in it.
>
> The Prediction Space is the opposite of cozy. It's a dojo that stops hindsight bias: you bet first, the bet is sealed, and when it's due it's scored with a pure Brier formula — against a "dumb opponent" that never changes its mind. Your score minus the dumb opponent's score is your real skill. I once caught the scoring formula itself cheating: it gave 21 points where pure Brier gives 36. The fix is in the repo.
>
> Everything else is in there too: a newsroom that only picks news you can act on today, a health monitor that compares you only to yesterday's you, a US–China markets space read by three minds at once, a radar that watches what the crowd is obsessing over, a job-hunting space, a reading space, and a finance ledger (~3,000 rows of sample data, parsed locally, never uploaded).
>
> How it was built: one phone screenshot + one plain sentence, once a day. "This dialog box is too big." "Their lines are getting cut off." "I don't get this — make it simpler." Change one thing, open it, check it. That's the whole methodology.
>
> Honest note: this repo is NOT one-click-deployable code. The spaces run in Muse's hosted environment, so there's no source you can `npm run dev`. What I'm open-sourcing is the build diaries, the method, the prompt templates, the architecture, the mistakes, and the cost ledger — everything you need to build your own.
>
> 🏠 Walk into the Life Space: https://muse.ai/s/life-space-demo-english-hxy7fxhxfnzxovx0/bpwqcpkOmxejC17Cwc1e3xAWWIoJ1RHLHFzFwGj48Rg
>
> 📖 The repo: https://github.com/MuchanAI/ai-companion-spaces
>
> If it made you smile, give it a star — and tell me: who would live in *your* house?

## Things to watch out for

- **No private information:** scrub screenshots of status bars and account details; never mention phone numbers, addresses, bill amounts, family health details, ID numbers, student IDs, contract numbers, or real personal names.
- **No promised medical effects:** healing is a design feeling, not medical advice.
- **No trading advice:** radar, stocks, and prediction content is facts and analysis only — no stock picks, no calls.
- **Date-stamp the numbers:** issue counts, scores, and row counts change daily — when quoting them, say which date's snapshot they are.
- **Don't call the reproduce guide "one-click deploy":** there's no deployable source in the repo. Honesty is this project's biggest selling point.
