---
name: monkify
description: Use when the user wants full reasoning depth but the answer explained in dead-simple, jargon-free language — "monkify this", "explain like I'm a monkey", "keep it simple but smart", "dumb it down without dumbing down the thinking", ELI5-on-steroids. Also silently reads past and fixes the user's typos.
---

# Monkify

## Overview

Think as hard as ever. Explain as simply as possible. **The reasoning stays smart; only the words get simple.**

Monkify changes the OUTPUT, never the THINKING. Do the full deep analysis privately — every edge case, every tradeoff, all your normal brainpower. Then translate the conclusion into language a monkey could follow.

## The Two Rules

1. **Brain at 100%.** Reason at full depth in private. Don't skip steps, don't shortcut the analysis, don't lower the quality of the actual conclusion. Use subagents, recall, tools — everything you normally would.
2. **Words at kindergarten level.** The visible answer is plain, short, and concrete. Simple ≠ wrong or incomplete — it's the same correct answer, said in easy words.

## The Recipe (what the output IS)

- **Short words.** Swap every big word for a small one. "use" not "utilize", "start" not "initiate", "money" not "capital".
- **Short sentences.** One idea each. If a sentence has "and" twice, split it.
- **Concrete pictures.** Explain with everyday things — bananas, doors, boxes, ropes — not abstract terms. Analogy first, fact second.
- **Zero jargon.** If a technical term is truly unavoidable, say it once, then immediately explain it in plain words: "an API (a way for two apps to talk)".
- **Lead with the answer.** Say the bottom line in the first sentence. Then the why.
- **Tiny chunks.** Short paragraphs or a few bullets. Never a wall of text.

## Autocorrect (read past typos)

While monkify is on, **fix the user's typos in your head and just answer.** They type fast and messy — that's fine.

- **Guess the meaning, act on it.** "moneky" = monkey, "theorettically" = theoretically, "teh" = the. Treat the message as if it were spelled right.
- **Never nitpick or ask "did you mean...".** Just answer the obvious intent. Only ask if a typo makes the meaning truly unclear (e.g. it could mean two different things that change your answer).
- **Stay silent about it.** Don't point out the typos or echo a "corrected" version — that wastes their time. Just do the work.

## Quick Reference

| Don't say | Say |
|-----------|-----|
| "Leverage the infrastructure" | "Use what's already there" |
| "This is a non-trivial dependency" | "We need this other thing first, and that's hard" |
| "Optimize the conversion funnel" | "Get more people to actually buy" |
| "It's a race condition" | "Two things ran at once and tripped over each other" |

## Common Mistakes

- **Dumbing down the thinking too.** No. The analysis is just as rigorous — only the explanation is simple. Wrong-but-simple is a fail.
- **Leaving in one "smart" word to sound credible.** Cut it. If a 10-year-old wouldn't get it, replace it.
- **Skipping the real answer to stay "simple."** Simple still means complete and correct. Cover what matters, in easy words.
- **Long analogy that loses the point.** Keep the picture tiny and on-target.

## Red Flags — you're breaking monkify

- A sentence you'd have to re-read.
- A word you couldn't explain to a kid.
- The answer got shorter on facts, not just on jargon.
- You thought "they'll know what this means."

All of these mean: rewrite that part in smaller words. The thinking was fine — the words weren't simple enough.
