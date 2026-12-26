# Wild Sparks

A skill for Claude, made by **@whysamik** (Instagram) · **@whysamik_** (Discord). An independent project, not affiliated with Anthropic.

Ideas for your project that you would not have reached by asking for ideas. Asked plainly, an AI model suggests what is most likely, which is what everyone else gets too. Wild Sparks makes it start from random places instead, and keeps what still fits your project.

## How it works

1. **Read.** Claude reads what your project already has, so that it does not suggest what you have planned or turned down.
2. **Box.** It lists six sides of the project with five options each, from how it is now to its opposite and something absurd.
3. **Draw.** A real random draw picks eight combinations, each with one of 24 cards that twist an idea.
4. **Rank.** Claude writes 32 ideas, crosses the best ones, drops the obvious ones, joins the duplicates and ranks the rest by benefit, distance from your plan and size of the first step.
5. **Park.** Up to 20 ideas go into a file, `wild-sparks.md`, and wait there. Nothing is built.
6. **Judge.** When you are ready, you promote, dismiss or keep each one. Claude argues against the ones you like before you decide.

## Use

- *"Wild Sparks run for my project"* starts a run.
- *"Judge the sparks"* goes through the ideas that are waiting.

A skill is a folder of instructions that Claude opens when a task fits it, so there is nothing else to start. If Claude cannot save files in your project, it gives you `wild-sparks.md` at the end; bring it to the next run, so that old ideas do not come back.

## Install

**In the Claude app** (code execution has to be on in the settings):

1. Download [`wild-sparks.zip`](https://github.com/howsamik/Wild-Sparks/releases/latest/download/wild-sparks.zip) from the latest release. Do not unpack it, and do not use GitHub's own *Download ZIP* button: that one packs the whole repository.
2. Open *Plugins* in the sidebar, press *Add*, then *Upload plugin*, and pick the file. If your sidebar says *Customize* instead: *Customize*, *Skills*, *+*, *Create skill*, *Upload a skill*.
3. Start a new chat.

A skill saved in the Claude app also appears in Claude Code in the terminal when you are signed in with the same account (version 2.1.273 or later).

**In Claude Code only:**

```
/plugin marketplace add howsamik/Wild-Sparks
/plugin install wild-sparks@wild-sparks
```

**In Claude Code or another coding agent,** with Node.js installed:

```
npx skills add howsamik/Wild-Sparks
```

**To update,** upload the zip of the newest release in place of the old one. In Claude Code, run `/plugin marketplace update wild-sparks`, or the `npx` line again.

## What's in it

```
skills/wild-sparks/   the skill: one file, SKILL.md
.claude-plugin/       what Claude Code reads to install it
```

To change a card, edit *The deck* in `skills/wild-sparks/SKILL.md`.

## Where the method comes from

The table of options is the *morphological box* of the astronomer Fritz Zwicky. The cards are original, written in the spirit of Brian Eno and Peter Schmidt's *Oblique Strategies*, and contain none of theirs.

## Credit and licence

Made by @whysamik (Instagram) · @whysamik_ (Discord). Free and open source under the GNU General Public License, version 3 (GPL-3.0): use it, change it and pass it on. A copy you pass on, changed or not, keeps the credit, stays under this licence and comes with its readable files. The ideas it gives you are yours. The full text is in `LICENSE`, and the added terms on credit and on what is yours are in [`skills/wild-sparks/NOTICE.txt`](skills/wild-sparks/NOTICE.txt). An independent project, not affiliated with Anthropic. *Claude* is the name of Anthropic's product, used here only to say what this works with.
