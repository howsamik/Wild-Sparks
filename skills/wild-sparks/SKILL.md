---
name: wild-sparks
description: "Use when the user asks for wild ideas or unexpected directions for a project, a Wild Sparks run, or to judge sparks that are waiting. Real random draws from a Zwicky box plus twist cards, ranked, parked in a tray until the user judges them."
license: GPL-3.0-only, see LICENSE.txt and NOTICE.txt
metadata:
  author: "@whysamik"
---

# Wild Sparks

Generates ideas for one of the user's projects that sit far from its current plan but stay tied to its real situation, then parks them in a tray for the user to judge. It builds a Zwicky morphological box (a table of a project's dimensions and the options for each), draws from it at random, twists each draw with a card, scores and groups the results, and stops. It never builds anything.

## Rules for the whole run

- Generate and park. Never write code, specs or project files during a run, and never promote an idea yourself.
- Randomness comes from a real random draw, never from your own choice. A model picking "random" options picks the comfortable ones.
- Show the box before drawing, and do not change it after.
- The user judges. You score, group, and argue against what they want to promote.
- Up to 20 entries per run is a ceiling, never a target. If fewer survive, park fewer. Padding brings back the obvious ideas this skill exists to avoid.
- Talk in plain words. Define any technical term on first use.

## The tray

The tray is one Markdown file, `wild-sparks.md`, that holds every idea nobody has judged yet. Find its place once, in this order:

1. **The user's own notes say where.** If they keep a notes folder, a vault or project instructions that name a place for ideas, use that place and follow its rules for writing. Those rules win over the format below.
2. **A project folder you can write to:** `wild-sparks.md` at its top.
3. **Neither:** give the tray to the user as a file at the end of the run, and say in one line that they should bring it to the next run, because it is what stops ideas from coming back.

A new tray starts as:

```markdown
# Wild Sparks

Ideas nobody has judged yet. None of them is a plan.

## Waiting

## Keepers

## Dismissed
```

## 0. Target

A project, or a problem the user names. If it is unclear which, ask once.

## 1. Read

Read silently what the target already has: its README, plan, notes, open tasks, and what the user has said in this chat. Two things come out of it.

- **The situation:** what it is, who it is for, its goal, its current plan and open work.
- **The exclusion list:** everything already planned, set aside, dismissed or waiting, the tray's three sections included. Compare by core (step 7), not by wording, and never generate these again.

If that does not give you the situation, ask for it in one message: what it is, who it is for, what it should achieve, what is already planned, and what has been rejected. Do not guess it. Ideas built on a guessed situation are the generic ones.

## 2. Build the box

Six dimensions:

- Three fixed: **Audience** (who it is for) · **Form** (the shape the user meets: app, paper, event, object, routine) · **Scale** (how many people, how long, how much).
- Three from the situation: the ones that most shape this project.

Five options per dimension, always in this order:

1. the current state (the anchor)
2. a real alternative
3. another real alternative
4. the direct opposite of option 1
5. wild: possible, but absurd-sounding

Show the box as a table. Then draw.

## 3. Draw

Run in any available shell (`python3` or `python`):

```
python3 -c "import random as r; c=r.sample(range(1,25),8); [print(*[r.randint(1,5) for _ in range(6)], '| card', c[i]) for i in range(8)]"
```

Each line is one configuration (one option per dimension, in box order) plus one card. The eight cards are all different.

- If 3 or more of a line's six picks are option 1, redraw that line's picks and keep its card: `python3 -c "import random as r; print(*[r.randint(1,5) for _ in range(6)])"`. An option 1 here and there is fine: it keeps the idea tied to reality.
- If a configuration contradicts itself, do not throw it out. Zwicky's question for impossible cells was "why not?" Ask it once; redraw only if nothing comes out.
- No shell available: ask the user for the numbers (dice, a phone's random generator). Never make them up.

## 4. Generate

Four ideas per configuration, 32 in all: three from the configuration alone, the fourth from the configuration twisted by its card.

- An idea is a name plus two sentences: what it is, and how it works for the person using it.
- It must be specific. A reader should be able to tell which project it is for without seeing the heading.
- Off limits unless a drawn option demands it: AI assistant or chatbot, points-and-badges gamification, social feed, plugin marketplace, real-time sync, "personalisation". Every model suggests these for every project.

## 5. Cross

One round only. Take the six strongest ideas from different configurations and make up to four hybrids, each joining two configurations. A hybrid whose core (step 7) matches either parent is not a hybrid: discard it.

## 6. Score

Score every idea 1 to 5 on:

- **Benefit**: how much it serves the target's stated goal.
- **Distance**: how far it sits from the current plan. 1 = the project's next obvious step, 5 = nobody on the project would have suggested it.
- **First step**: how small its first concrete step is. 5 = doable in a weekend.

Drop every idea with Distance 1. The total is the sum of the three.

## 7. Group

First write each idea's **core** as a phrase of five words or fewer: what changes for the person using it, the mechanism that makes it work. Its **route** is how it reaches them: audience, form, timing, place.

Then compare every pair:

- **Same core, same route: duplicate.** Keep the higher total. Fold the other's one best detail into it as a clause, or drop it.
- **Same core, different route: variant.** Group them. The highest total leads; the rest sit under it as variants.
- **Different core: distinct.**

Two cores match when their phrases could swap without changing either idea. A group counts as one entry. At most three variants per group; past that, keep the three highest totals.

No numeric similarity score: a number from a model is a guess dressed as a measurement. The core phrase is a test the user can check by reading it.

## 8. Select

Rank entries (groups and lone ideas) by the lead's total. Keep up to 19. Then add the **wildcard**: the highest-Distance entry not already kept, whatever its total. Twenty at most, fewer when fewer survive.

## 9. Park

Insert one block at the top of `## Waiting` in the tray:

```markdown
### YYYY-MM-DD — [Project]
- **[Idea name]** — [two sentences]
  Core: [five words or fewer] · From: [the drawn options other than 1, in words] · card [n] or no card · B/D/F [b]/[d]/[f]
  - ↳ **[Variant name]** — [one sentence: what differs from the lead] · From: [...] · card [n] or no card · B/D/F [b]/[d]/[f]
- **[Idea name]** *(wildcard)* — [two sentences]
  Core: ...
```

In chat, show a compact numbered list, not the full text: number, name, core, B/D/F, and how many variants. Then one line with how many ideas were dropped as Distance 1 and how many as duplicates, and where the tray is. Stop.

## 10. Judge

When the user asks to judge, in this session or a later one:

1. **Show** the waiting entries as a numbered list: name and core.
2. **Triage.** The user sorts them by number into promote, dismiss, and keep for later. Dismissals in triage need no argument.
3. **Argue.** For each promote candidate, give the strongest argument against it in one or two lines. Then the user decides: promote, dismiss or keep.
   - **Promote**: the idea goes where the project's plans live: its task list, roadmap or notes. An idea for a new project goes wherever the user keeps those. If there is no such place, ask. A group is judged with its lead; the user may promote a variant instead of the lead, or with it.
   - **Dismiss**: its core and the reason, if one was given, become one line under `## Dismissed`, so that it is not generated again.
   - **Keep**: stays waiting.
4. **Clear.** Delete judged entries, with their variants, from Waiting. For each promotion, append one line to `## Keepers`: date, idea, core, card number or no card, and which option types (2 to 5) in which dimensions produced it.

## The deck

Original cards in the spirit of Brian Eno and Peter Schmidt's Oblique Strategies, written for project work. Do not substitute the Oblique Strategies cards themselves: their wording is Eno and Schmidt's.

1. Build only the part a user would miss if it vanished tomorrow.
2. Make the slowest step the main attraction.
3. Hand the user the job you planned to automate.
4. Design it for the day it breaks.
5. Give away what you planned to sell. Sell what you planned to give away.
6. Make it work with no screen at all.
7. Make it run for a year with zero upkeep from its maker.
8. Make it need two people.
9. It failed a year from now. Find the reason and design against it.
10. Borrow the core loop of a game.
11. Make the hardest part optional.
12. The first minute is the whole product.
13. Find the step everyone skips and build around it.
14. Make it something you can hold.
15. It only exists for one week a year.
16. Shrink it tenfold. What got better?
17. Reward the user's mistakes.
18. Show the result to someone who is not the user.
19. Turn the waiting into the content.
20. Cross it with the maker's project least like it.
21. The user is the author now.
22. Remove every word.
23. Run it on paper for a week first.
24. Answer the question users ask just before they quit.

## Tuning

After a few judged runs, `## Keepers` shows which cards, which cores and which kinds of option produce ideas the user promotes. Swapping a card is their call, made by editing this skill.
