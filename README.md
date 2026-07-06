# README — Website Visual Design & UI/UX Setup Prompt

## What this is

`website-design-uiux-prompt-en.md` is a reusable prompt you paste into an AI
design/coding assistant (Claude Code, Cursor, v0, Claude Design, ChatGPT,
etc.) to build a website's **visual design and UI/UX system** interactively —
one design decision at a time, with your approval at every step. Unlike the
full foundation prompt, this version skips backend/SEO/technical items and
focuses purely on look, feel, and interaction.

## How it works

1. **You paste the whole prompt** into your AI tool as the first message in
   a new project/chat.
2. The AI reads the **Design & UI/UX Item List** (sections A–H, 26 items:
   design direction, color/typography, layout, navigation/interaction,
   content presentation, motion, signature element, accessibility/polish).
3. For **each item**, the AI will:
   - Explain what it is and what role it plays in the design (2-3 sentences)
   - Explain why it's typically included / what the design loses without it
   - Ask: *"Should we add this?"*
4. **You respond** with one of:
   - `yes` → the AI designs/implements it and gives a short summary before
     moving on
   - `no` / `skip` → the AI skips it and adds it to a "skipped" list for the
     final report
   - anything else (a change request) → the AI adapts that item to your
     direction, then continues
5. The AI **never batches multiple items together** — it waits for your
   answer before moving to the next one.
6. At the **end of the list**, the AI gives a summary table of added vs.
   skipped items, plus a recap of the final design system (palette, type,
   spacing, signature element).

## Why use this instead of "just design me a website"

- Forces a deliberate decision on every visual/UX piece instead of silently
  inheriting generic template defaults (cream background + serif + terracotta
  accent, etc.).
- Helps you understand *why* each design choice exists, even if you're not a
  designer.
- Produces a more intentional, distinctive result instead of "AI-generated
  template" look.
- Gives you a clear record of what design decisions were made and why —
  useful for briefing a designer/developer later or documenting a design
  system.

## How this differs from the foundation prompt

- `website-foundation-prompt-en.md` covers the **full site build**: planning,
  header/footer structure, content modules, technical setup (SEO,
  accessibility infra, forms, analytics), design system, and content
  standards.
- `website-design-uiux-prompt-en.md` (this one) covers **only the visual
  design and UI/UX layer**: mood, color, type, layout, navigation feel,
  micro-interactions, motion, and the signature visual element. No backend,
  no SEO, no analytics.
- Use the design prompt first if you want to nail the look and feel before
  worrying about technical build-out — or use it standalone if you only need
  a design direction/spec, not a working site.

## Tips for using it

- Answer honestly — you can ask the AI to explain more or show visual
  examples before deciding.
- Works best in tools that can actually render or generate visuals (Claude
  Design, Claude Code with an artifact/preview, v0, Cursor with a live
  preview). In a plain chat interface, it'll still walk you through the
  reasoning and give you a written design spec.
- You can reorder items or add project-specific ones (e.g. "product
  configurator visual style") before pasting the prompt.
- Pair with the foundation prompt: finish this one first to lock the design
  system, then run the foundation prompt to build the full site around it.

## Files in this set

- `website-foundation-prompt-en.md` — full site build prompt (structure +
  technical + design)
- `website-design-uiux-prompt-en.md` — visual design & UI/UX only prompt
- `README.md` — README for the foundation prompt
- `README-design-uiux.md` — this file, explains the design/UI-UX prompt
