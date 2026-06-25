# Artisan Bread Expert — AI Skill

An AI skill that acts as a precision artisan bread advisor. Looks up recipes, recommends fermentation plans, explains techniques, and troubleshoots problems — backed by a personal baking knowledge base.

## What it does

- **Recipe lookup** — exact ingredients in grams + baker's %, full timeline, temperatures
- **Recommend** — given time, skill level, and flour type → suggests the best matching recipe
- **Troubleshoot** — given a problem (dense crumb, no oven spring, over-proofed) → diagnoses and fixes
- **Explain technique** — autolyse, bulk fermentation, levain feeding, shaping
- **Scale / adapt** — change hydration, flour blend, or schedule using baker's % math

Covers 18 bread recipes across 4 categories: straight doughs, pre-ferment doughs (poolish/biga), hybrid levain, and pure levain. Also includes pizza and focaccia.

Knowledge base: Ken Forkish — *Flour Water Salt Yeast* (2012).

---

## Does this work in ChatGPT, Gemini, or other AI tools?

**Yes — but not as a one-click install.**

There is no universal standard for AI skills across tools. The `/bread` slash command works only in Claude Code. However, the knowledge and instructions inside `SKILL.md` are plain text — they work in any AI tool if you paste them manually.

**How to use this in ChatGPT, Gemini, or any other AI:**

1. Open `SKILL.md` in a text editor.
2. Copy everything **below** the first `---` block at the top (that block is Claude Code metadata — skip it).
3. Paste it as the system prompt or custom instruction in your AI tool of choice:
   - **ChatGPT:** Settings → Personalization → Custom Instructions → paste into "How would you like ChatGPT to respond?"
   - **Gemini:** Start a new conversation → click "System instructions" → paste
   - **Any other tool:** Look for "System prompt", "Custom instructions", or "Context" — paste there
4. Start your conversation. The AI will behave as an artisan bread expert.

The difference from Claude Code: you won't have a `/bread` shortcut — you just start talking to the AI directly.

---

## Installation — Claude Code

1. Create the skills directory:
   ```bash
   mkdir -p ~/.claude/skills/bread
   ```

2. Copy `SKILL.md`:
   ```bash
   cp SKILL.md ~/.claude/skills/bread/SKILL.md
   ```

3. Start a new Claude Code session — the skill is available as `/bread`.

## Usage — Claude Code

```
/bread I want to bake tomorrow morning, I have sourdough starter
/bread give me the Saturday White Bread recipe
/bread my loaf came out dense with no oven spring
/bread explain autolyse
```

## Adding more books

The knowledge base lives directly in `SKILL.md`. To add a new book:

1. Distill the book into a structured markdown section (principles, techniques, recipes with grams + baker's %).
2. Append the section to `SKILL.md` under a new `## Book Title — Knowledge Base` heading.
3. Update the `description:` line near the top of `SKILL.md` to mention the new source.

## File structure

```
~/.claude/skills/bread/
└── SKILL.md    # skill definition + embedded knowledge base
```
