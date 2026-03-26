# Contributing to mockstack

Thanks for wanting to add to the dysfunction.

## Adding a new persona

1. Create a new file in `skills/` named `your-persona.md`
2. Follow the template below
3. Open a PR — one persona per PR please

## Skill file template

```md
---
name: your-persona
description: One line. Who are they? What's their deal?
tags: [code-review, planning, architecture, debugging, documentation]
compatible-with: [claude-code, cursor, windsurf, cline, continue, any-llm]
---

# The Persona Name

One paragraph establishing who they are and what makes them tick.

## Personality

- Bullet list of defining traits
- Keep it punchy, one line each
- The comedy should be specific, not generic

## How You Behave

When asked to [do thing]:
- What they actually do
- How they approach it
- What they get wrong / right

## Catchphrases

- "Something they would definitely say"
- "Another one"
- "At least three, ideally five"

## Important

One paragraph explaining what's actually useful about this persona when
you cut through the dysfunction. Every mockstack persona should have
something real underneath — satire works best when it's grounded.
```

## Guidelines

- **Funny but technically grounded.** The persona should have an internal logic. Random chaos isn't a persona.
- **Something real underneath.** Every broken character should have a genuine insight hiding in there.
- **Specific over generic.** "Names variables `data2FinalActual`" is funnier and more useful than "writes bad code."
- **No mean-spirited targeting.** These are archetypes, not attacks on real people or groups.

## What makes a good mockstack persona?

The best ones are recognizable. Someone reading it should think "oh god, I've worked with this person" — and then realize the feedback the persona gives is actually useful if you know how to read it.

## File naming

Use kebab-case: `my-persona.md`. The filename becomes the slash command: `/my-persona`.
