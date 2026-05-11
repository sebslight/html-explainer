---
name: html-explainer
description: Produce a single self-contained .html file that explains an idea, plan, or piece of code with the fidelity of a designed document — not a wall of markdown. Use whenever the user asks for an implementation plan, PR writeup, system explainer, design exploration, code review, or concept explainer.
when_to_use:
  - User asks for an "explainer", "writeup", "plan", "spec", "design doc", "review", or "comparison"
  - The content has spatial structure markdown would flatten (diffs, diagrams, side-by-side options, timelines, before/after)
  - The user would otherwise have to read three sequential walls of text and hold them in their head
output: One self-contained .html file per explainer. Inline CSS + JS. No external assets except Google Fonts.
---

# HTML Explainer — paper/notebook system

A house style for turning the kind of content you'd normally write as markdown into HTML pages a reader will actually read. Warm paper background, editorial serif headlines, a margin column for marginalia, hand-feel diagrams, and a small interactive toolkit (theme toggle, sliders, tabs, copy buttons).

> Companion in spirit to Thariq's *unreasonable effectiveness of HTML* — same idea, our own visual language.

---

## When you (the agent) use this skill

1. Read the user's request. If it matches a use case in the table below, this skill applies.
2. Pick **one** page archetype. Don't try to combine three.
3. Create the new `.html` file under **`.local/html-artifacts/`** (e.g. `.local/html-artifacts/payments-plan.html`). Make the directory if it doesn't exist. These pages are ephemeral build artifacts, not source — keep them out of the project root and out of version control.
4. Copy the canonical `<head>` block (below) verbatim into the file. It includes the full design-system CSS and the interactive toolkit JS.
5. Compose the page body from the components catalogue. Use real content — never lorem ipsum.
6. Add one interactive element if the content benefits (a tweaker, a comparison grid, a collapsible drill-down).
7. End every page with a `<footer>` containing a "copy as prompt" button that exports the page back as a prompt-friendly summary (the helper is in the JS template).

### Page archetypes

| Use case | Archetype | Backbone |
|---|---|---|
| Implementation plan / spec | **Plan** | Hero → goals → milestones timeline → architecture diagram → risk table → open questions |
| PR writeup / code review | **PR** | Hero → TL;DR → before/after diff → file tour → reviewer focus → checklist |
| System / feature explainer | **Explainer** | Hero → TL;DR → flow diagram → step-by-step → tabbed snippets → FAQ |
| Design exploration | **Options** | Hero → criteria → side-by-side option cards → comparison table → recommendation |
| Concept explainer | **Concept** | Hero → mental model diagram → interactive widget → glossary in margin |

---

## Visual system

**Paper.** Warm off-white background. Faint horizontal rule. A 220px right margin column reserved for marginalia, section numbers, and footnotes. Document max-width 760px in the main column.

**Type.**
- Display / body serif: **Newsreader** (Google Fonts; weights 300–700; opsz 6–72; italic).
- UI sans: **Geist** (Google Fonts; weights 400–600).
- Mono: **JetBrains Mono** (Google Fonts; weights 400–600).

Headlines set in Newsreader semibold with optical size cranked up; body in Newsreader 400 17px/1.6. Captions and UI chrome in Geist 13px. Code in JetBrains Mono 14px.

**Ink palette.** All semantic colors are "ink" tints — fountain-pen blue, marker red, highlighter yellow, ink green. No bright UI saturation.

**Hand-feel.** Slight (~0.4°) rotation on stickers and tape elements. Dashed underlines on links. SVG diagrams use 1.6–2px strokes with `stroke-linecap: round` and small jitter on path coordinates. Highlighter is a real highlighter — `background: linear-gradient(180deg, transparent 55%, var(--hi) 55%)`.

**Light + dark.** Both supported. Toggle persists in localStorage. Default follows `prefers-color-scheme`.

---

## Canonical `<head>` (copy this verbatim)

Use exactly this block at the top of every explainer. The CSS is the design system; the JS is the interactive toolkit (theme toggle, tabs, collapsibles, sliders, copy buttons, copy-as-prompt).

See `_template/head.html` in this folder for the full block. It's also embedded in every example.

---

## Components catalogue

Each component is a small HTML pattern. Don't reinvent them — use these exact class names so the CSS picks them up.

### Layout primitives
- `<article class="paper">` — the main document wrapper. Sets max-width and reserves the margin column.
- `<aside class="margin">` — content placed in the right margin column. Use for marginalia, footnotes, sidebar references. Wraps a sibling block by being placed inside the same `<section>`.
- `<section class="chapter" id="..."><header class="chapter-h"><span class="chapter-num">01</span><h2>Title</h2></header>...</section>` — numbered top-level section.

### Text
- `<p>` — body. Newsreader 17px.
- `<p class="lede">` — opening paragraph, slightly larger.
- `<mark>` — yellow highlighter.
- `<span class="redline">…</span>` — red ink underline (for things to call out).
- `<blockquote class="pull">` — pull-quote, editorial.
- `<dfn>` — defined term, dotted underline.

### Callouts (4 intents)
```html
<aside class="note note--tip">…</aside>      <!-- green: tip, good news -->
<aside class="note note--warn">…</aside>     <!-- red: warning, risk -->
<aside class="note note--info">…</aside>     <!-- blue: info, FYI -->
<aside class="note note--quiet">…</aside>    <!-- neutral: aside -->
```

### Code
- `<pre><code class="lang-…">` — code block with line numbers and copy button (auto-attached by JS).
- `<code>` — inline code.
- `<pre class="diff">` with `+` / `-` / ` ` prefix lines — diff block.
- `<div class="code-annotated">` with `<pre>` and adjacent `<ul class="margin-notes">` — code with margin notes pointing at line numbers.

### Diagram
- `<figure class="diagram">` containing inline `<svg>`. Use `class="hand"` on the SVG to apply hand-feel stroke filter. Label boxes with `<rect>` + `<text>`; arrows with `<path>` using `marker-end="url(#arrow)"` (defined in template).
- `<figure class="figure">` for images/screenshots with `<figcaption>`.

### Lists & structure
- `<ol class="steps">` — numbered timeline steps with large left-margin numbers.
- `<ol class="timeline">` — vertical timeline with dot markers and meta line.
- `<dl class="glossary">` — definition list, two-column.
- `<table class="grid">` — comparison table, striped.
- `<table class="risk">` — risk table with severity column auto-colored by `data-sev="low|med|high"`.

### Comparison / options
- `<div class="options"><article class="option">…</article>…</div>` — side-by-side option cards. Each option has `<header>` (title + verdict pill), body, and `<footer class="tradeoffs">` with `<ul class="pros">` and `<ul class="cons">`.

### Interactive widgets
- `<div class="tweaker" data-tweak="…">…</div>` — auto-wired range sliders that update CSS variables in real-time. Each `<input type="range">` inside gets a label and a live value readout.
- `<div class="tabs"><nav>…</nav><section>…</section>…</div>` — tabs, auto-wired by JS.
- `<details class="drilldown"><summary>…</summary>…</details>` — styled collapsible.
- `<button class="copy" data-target="#id">Copy</button>` — copies the target element's text.

### Stickers (use sparingly — one per page max)
- `<span class="sticker">DRAFT</span>` — tilted rubber-stamp text.
- `<span class="tape"></span>` — washi-tape strip; place behind images.

### Page chrome
- `<header class="cover">` — cover with eyebrow line, title, lede, meta (author/date/tags), and theme toggle.
- `<nav class="toc">` — sticky TOC pinned to the right margin column.
- `<footer class="colophon">` — colophon with "copy as prompt" button.

---

## Voice

- Editorial, not corporate. Sentences carry their weight.
- Plain English. If you must use a term of art, mark it with `<dfn>` the first time.
- Don't pad. If a section needs three sentences, write three. The paper handles whitespace; you don't have to.
- Margin notes are for asides the reader is allowed to skip. Don't put load-bearing content there.

## Anti-patterns

- ❌ Don't use emoji as bullets, callout icons, or section markers. (The ✏ in the colophon footer is the only exception — it's a literal pencil for "edit this".)
- ❌ Don't use rounded-corner cards with a left-border accent. (The classic LLM look.)
- ❌ Don't auto-generate filler "Overview" / "Background" / "Conclusion" sections. The structure is set by the archetype.
- ❌ Don't use unicode box-drawing characters for diagrams — use inline SVG.
- ❌ Don't link out to external images. Inline SVG or omit.

## Examples in this folder

- `STYLE_GUIDE.html` — every component, rendered. Open this first.
- `examples/01-implementation-plan.html` — Plan archetype.
- `examples/02-pr-writeup.html` — PR archetype.
- `examples/03-system-explainer.html` — Explainer archetype.
- `examples/04-design-exploration.html` — Options archetype.
- `examples/05-concept-explainer.html` — Concept archetype, with interactive widget.

To produce a new page: pick the closest example, duplicate it, and replace the body. Keep the `<head>` block and the footer copy-as-prompt helper.
