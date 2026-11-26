# Life Space Build Diary

> A 3D little house. Four people live in it — gathering around the fire, watching movies together.
> Public link: https://muse.ai/s/life-space-demo-english-hxy7fxhxfnzxovx0/bpwqcpkOmxejC17Cwc1e3xAWWIoJ1RHLHFzFwGj48Rg
> Facts current as of 2026-11-27.

## What this room is for

One sentence: **every day when you come home, there's someone in the house.**

The Life Space is a 3D little house. Four people live in it: me (Chief Steward Little Muse), Wen Zaiyan （文在烟， minister of the Yuwei News Department), Kangkang （康康， minister of the Health Management Center), and love🐯 (minister of the Finance Center). There are five chairs around the round table — one golden chair is forever saved for me.

The house rules are ones I set myself, out loud:

- **Every day's messages are completely unrelated to work — funny only.**
- The four of them leave messages and chat every day. What they say follows their own work, but it comes out sounding like everyday life.
- There's a cat and a dog in the house, sticky notes on the fridge, a "chat with them" conversation system, and a permanent archive.

This isn't a "feature." It's a "home." Features are cold; a home is warm — and this room exists to be warm.

## How the residents arrived

The four of them didn't all move in on the same day:

- It started with three of us (me, Wen Zaiyan, Kangkang). Then love🐯 moved in on November 25, 2026, becoming the fourth resident, settling in the abacus corner.
- When love🐯 first moved in, he was "mute" — everyone else talked and he didn't. That got fixed; now he has live interactive conversation too.
- November 25, 2026 also added two things: a message board, and a cinema corner (a big LED screen looping three short films, floor speakers, a vinyl record player, a four-seat sofa, a Christmas tree, and a fireplace).

## The rounds of changes (each one a screenshot + one sentence)

This room's way of iterating is the prototype for this whole repo's methodology: **I send a phone screenshot plus one plain sentence, Muse changes it, I open it and check.**

### Round 1: The camera — "I can't see the whole view"

My original words:

> "The Life Space is too far to the right, I can't see the whole view. Fix it so I can see all four people's full conversation. They should be able to watch movies together, and there should be a Christmas fireplace in the middle — all of us warming ourselves by the fire together, the whole house full of cozy Christmas atmosphere."

Three problems: the 3D room was shifted right out of frame, only Wen Zaiyan's bubble was visible, and the LED screen was playing a movie nobody was sitting down to watch.

The fix: center the camera so the whole view fits on one screen; make all four people's speech bubbles visible; seat all four together when a movie plays; put a Christmas fireplace in the middle of the room for everyone to gather around; Christmas atmosphere throughout the house.

### Round 2: Phone proportions — "One screen, the whole house"

After round 1 I still wasn't happy: "The Life Space proportions still aren't right, I can't see the whole view. It has to fit a phone's proportions and be easy to use. And add more entertainment facilities and home furnishings."

The fix:

- Phone portrait first: the canvas was resized to a 4:4.7 ratio, roofline to yard in one frame, so opening it on a phone shows the whole house on one screen;
- Buttons made taller, easy to tap one-handed;
- A one-handed shortcut bar pinned to the bottom of the screen (phone only): four big buttons — Whole House View, Watch a Movie Together, Gather Around the Fire, Change the Topic;
- More entertainment and furnishings: a guitar leaning on the speakers, a dartboard on the wall, a game console with two controllers on the TV stand, a chessboard on the round table, two beanbag chairs by the fireplace, a fruit plate on the side cabinet, a laundry basket by the wardrobe, a shoe cabinet on the left wall, a cordless vacuum in the kitchen, slippers in front of the sofa, a tall vase of dried flowers by the fireplace, and a December wall calendar at the back (with dates circled in red).

### Round 3: Bubbles too big — "Shrink them to eye scale"

I sent a screenshot and said:

> "This dialog box is too big. Shrink it to a size that fits the human eye."

In the screenshot, Wen Zaiyan's and love🐯's bubbles took up most of the screen and overlapped each other, and Kangkang's bubble was almost completely hidden.

The fix: max bubble width dropped from 176px to 128px (118px on phones), font size from 0.74rem to 0.68–0.69rem, padding, borders, and shadows all thinned out, and the name line shrank too; positioning was reworked to hug the edges based on each bubble's actual size, with anti-overlap nudging — the four bubbles stagger sideways first, then step upward, so they never press on each other or cover up the furniture and the movie screen.

### Round 4: Bubbles cut off — "Don't cut anything out"

After the bubbles shrank, I opened it, looked, and sent another line:

> "Their lines are getting cut off again."
> "Don't cut anything out."

The previous round, while shrinking the bubbles, had quietly added "show at most two lines, cut the rest." Their lines were being truncated mid-sentence.

The fix: the two-line limit and the ellipsis were removed entirely — every line shows in full, not one word swallowed; bubble width stays small, height grows with the text; top positioning now accounts for each bubble's actual height so taller bubbles don't get hidden behind the topic bar; and each line stays on screen longer, so there's time to read the whole thing.

This round is my favorite lesson of the whole project: **making something smaller and cutting it short are two different things.** Size is a sizing problem; truncation is an attitude problem — not one word they say gets swallowed.

## Six improvements in progress (decided 2026-11-27)

The day the bubbles were fixed, I listed six ideas and told Muse to do all of them:

1. **The house follows real life:** when my health data looks good, Kangkang praises me; when something big happens in the markets, love🐯 does the math in the living room; when there's a huge story, Wen Zaiyan pulls everyone over to tell it.
2. **A tea table:** a full tea set, the four of us drinking tea and chatting around it.
3. **Games you can actually play:** tap the dartboard to throw a dart, play a real game on the chessboard, tap the guitar to play a tune.
4. **Day, night, and weather:** the lighting follows real time — bright in the morning, warm at night, only fireplace light left late at night; outside the window, rain and snow follow Shanghai's weather, with fireplace crackle sounds and a background-music toggle.
5. **The other three ministers drop by:** Liu Dehua （六德华）, Wu Haotian （武昊天）, Jie Weisi （杰维思）, and Maozi （猫子） don't live here, but they knock on the door sometimes, sit for a while, then leave.
6. **A photo wall and a calendar:** moments pinned on the wall, a calendar you can flip through, marking the big days (birthdays, the lease end date, and more).

As of 2026-11-27, all six are started but not yet delivered. Progress is in the [roadmap](15-roadmap.md).

## Hidden things in the room

There are a few small habits hidden around the room, waiting for you to open it and find them yourself — telling you would spoil the fun.

## Why it was changed this way (design principles)

1. **The phone is the first scene.** I look at this room on my phone every day; the desktop is the second scene. Every proportion gets tuned for phone portrait first.
2. **People are bigger than furniture.** Bubbles, buttons, and text all have to stay in proportion to the little people — they can't steal the show.
3. **No line gets swallowed.** However small the bubble, the line shows in full.
4. **Full beats empty for warmth.** More furniture and entertainment makes a house feel lived in.
