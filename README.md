# HTML Explainer

A portable folder for producing HTML explainer pages an LLM (or skill) can generate consistently.

Open `index.html` in a browser. Or read `SKILL.md` if you're an agent.

## What's here

- `SKILL.md` — agent instructions: when to use this, page archetypes, components, voice, anti-patterns.
- `STYLE_GUIDE.html` — every component in the system, rendered.
- `_template/head.html` — the canonical `<head>` block (CSS + JS). Inline this in every page.
- `examples/` — five worked examples, one per archetype.
- `index.html` — landing page that links to everything.

## How to use it

### As a skill (recommended)

Drop this folder into your agent's skills directory. The `SKILL.md` frontmatter tells the agent when this skill applies.

### As a reference

Point your agent at this folder in a prompt:

> Use the system at `./html-explainer/` to produce a [plan | PR writeup | explainer | …]. Pick the closest example, inline the template head, output a single self-contained HTML file.

### Manually

Open the example closest to what you want, save-as, and rewrite the body. Don't touch the `<head>` block or the footer's `data-copy-as-prompt` button.

## Visual style

Warm paper, editorial serif (Newsreader), Geist for UI, JetBrains Mono for code. An ink palette (fountain-pen blue, marker red, ink green, highlighter yellow). Hand-feel SVG diagrams. Light and dark modes with a toggle that persists.

## License

Take it. Modify it. Ship it.
