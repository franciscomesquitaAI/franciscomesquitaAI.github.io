# AI Fundamentals — Plan

A free-form, explorable map of AI fundamentals on this site. Not a linear book: every topic is a standalone note, written in any order, explained the way I understood it — through text, images, drawings, diagrams, demos, or whatever fits the idea best.

Notes are written in **Obsidian** and pushed to **GitHub**; the site pulls them in automatically.

## Why written-first (and not YouTube first)

- **The goal is to learn the fundamentals.** Explaining something in my own words is the Feynman technique in its purest form: gaps in understanding can't hide.
- **Video is expensive.** Scripting, recording, editing, and upload cadence take 5–10× longer than writing — time that goes to production, not learning.
- **Notes compound.** Any note can be revisited and improved once a later topic teaches something new; a published video is frozen.
- **It fits the site.** Learning Notes is already the most active section, and a map of fundamentals fills the portfolio gap by showing depth at a glance.
- **YouTube stays optional.** The best notes can later become videos — the explanation is already tested.

## Principles

1. **The map is the backbone, not a chapter order.** The mindmap shows the whole territory; I explore it in whatever order curiosity takes me.
2. **Every note stands on its own.** Prerequisites are links (`builds-on`), not a forced sequence.
3. **Explain it my way.** Each note uses whatever made the idea click: prose, math, hand drawings, diagrams, animations, interactive demos, code.
4. **Publish early, grow over time.** Notes carry a maturity status (🌱 seed → 🌿 growing → 🌳 solid). A rough note is better than an unpublished one. Each stage has a concrete bar (see *Note structure*).
5. **Open questions are public.** The template's *Open Questions* section stays in the published note — showing what I don't understand yet is part of the method.
6. **Build it to understand it.** Where it helps, implement from scratch (plain Python / NumPy before frameworks).

## Fundamentals vs. Learning Notes

| | Fundamentals | Learning Notes |
|---|---|---|
| Purpose | Fundamentals, explained my way | Reactions to papers and news |
| Organisation | Mindmap of topics, linked | Chronological |
| Editing | Grows and gets revised | Mostly written once |

Learning Notes link into the Fundamentals (e.g. "see *Attention*") — recent-paper commentary grounded in fundamentals I've worked through myself.

## Workflow: Obsidian → GitHub → site

```
Obsidian vault
└── Learn/AI-Fundamentals/            ← a git clone of github.com/franciscomesquitaAI/AI-Fundamentals-Study
    ├── Map.md                 ← the mindmap (the roadmap as a nested list)
    ├── DFS-BFS.md             ← one note per topic
    ├── A-Star.md
    ├── demos/                 ← interactive HTML/JS demos
    └── drawings/              ← Excalidraw sources (not published as pages)
          │
          │  git push   (terminal, or the Obsidian Git plugin)
          ▼
github.com/franciscomesquitaAI/AI-Fundamentals-Study
          │
          │  submodule — same as Learning_Notes (update_submodules.sh)
          ▼
franciscomesquitaAI.github.io/_fundamentals/   ← Jekyll collection, rendered at /fundamentals/<note>/
```

**Improvement over the Learning Notes setup:** no wrapper post per note. The submodule *is* the Jekyll collection, and each note's Obsidian properties *are* its Jekyll front matter. Writing a note = write in Obsidian, push, update submodule. Nothing to copy by hand.

Only the `AI-Fundamentals` folder is a repo (a clone of `AI-Fundamentals-Study`) — the rest of the vault (private notes, work notes) is never pushed.

### Publishing a note (day to day)

```
Write in Obsidian  →  git push (AI-Fundamentals-Study repo)  →  run update_submodules.sh  →  live on site
```

Same flow as Learning Notes, minus the wrapper post in `_posts/`. A pushed note appears automatically in the *All notes* list and at `/fundamentals/<note-name>/`.

**Watch out:** `update_submodules.sh` runs `git add .`, so it commits *everything* changed in the site repo, not just the submodules. Make sure there are no half-finished site edits when running it.

### One-time setup checklist

- [x] Create the `AI-Fundamentals-Study` repo on GitHub and clone it into the vault at `Learn/AI-Fundamentals/`
- [ ] Obsidian: *New link format* → **Relative path to file**; replace the old template with [`note-template.md`](note-template.md)
- [ ] Add the repo to the site as a submodule at `_fundamentals/`

### One-time Obsidian setup

- **Links:** set *Files & Links → New link format* to **Relative path to file** (currently *Absolute path in vault*, which would break on the site). Keep *Use [[Wikilinks]]* **off** (already off). Links then look like `[DFS, BFS](DFS-BFS.md)`, which work in Obsidian *and* on the site (GitHub Pages' `jekyll-relative-links` turns `.md` links into page URLs).
- **File names:** hyphenated, no spaces (`Attention-QKV.md`, not `Attention QKV.md`) — they become URLs.
- **Images:** stored in the notes repo at `images/` (not imgur: anonymous imgur uploads can't be managed and old ones have been purged). Linked as `images/x.png`; `note.html` rewrites that to `/fundamentals/images/x.png`. Pasted images get there via the **Attachment Management** plugin with a folder override for `Learn/AI-Fundamentals` only; its vault-wide settings mirror Obsidian's defaults so Learning Notes (vault `assets/` + Image Upload Toolkit → imgur) is unchanged. Never run its *Rearrange all linked attachments* command (it moves attachments vault-wide).
- **Excalidraw:** keep sources in `drawings/`; export PNG/SVG and embed the uploaded image in the note. Optionally enable the plugin's *Auto-export SVG*.
- **Template:** replace `Templates/Foundational knowledge template.md` with [`note-template.md`](note-template.md) (see *Note structure* below).

### Note properties (= Jekyll front matter)

```yaml
---
title: "DFS & BFS"
subtitle: "Two ways to get lost in a maze, systematically"
status: seed                 # seed | growing | solid
builds-on: [State-Representation]
related: [A-Star]
mathjax: false               # true if the note has math
mermaid: false               # true if the note has Mermaid diagrams
updated: 2026-10-03
---
```

## Note structure

**Fixed frame, free middle.** A few parts are required in every note, and everything between them is free. This replaces the old 8-section *Foundational knowledge* template (Definition / Overview → Key Concepts → How It Works → Example / Visualization → Applications → Notes / Insights → References → Open Questions), which forced filler sections and one way of explaining onto every topic.

Template: [`note-template.md`](note-template.md).

```markdown
**In one sentence:** <the idea, as if to a smart friend>

**Why it matters:** <what problem it solves, or what breaks without it>

---

<FREE ZONE: whatever made it click. Intuition, drawing, math,
code from scratch, a worked example, a demo. Any order, any headings.>

---

## Open questions
## References
```

- **Fixed parts** (properties, one sentence, why it matters, open questions, references) are what the site relies on and what make any note readable in 10 seconds.
- **Write the one sentence first.** If I can't write it, I'm not ready to write the note. This is the Feynman test, built into the template.

### Status criteria

- 🌱 **seed:** the one-sentence summary and rough notes exist
- 🌿 **growing:** explained in my own words, with at least one visual or piece of code
- 🌳 **solid:** built from scratch, I could teach it without notes, and I know where its limits are

### Writing process

1. **Blank page first.** Before reading anything, write what I already know. The gaps become the first open questions.
2. **Study.** Read and watch until those gaps close.
3. **Build it.** The smallest version that runs (e.g. DFS in 20 lines of Python).
4. **Explain it.** Fill the free zone with whatever made it click, often the bug I hit while building it.
5. **Publish as 🌱 or 🌿.** Don't wait for 🌳.

## How it looks on the site

- **Fundamentals page (navbar link)** — `Map.md` rendered as an **interactive mindmap** with [markmap](https://markmap.js.org/) (CDN): zoom, pan, collapsible branches, same look as the Obsidian mindmap. Topics with a published note are clickable and show their status emoji; topics without a note stay grey. The filling-in map *is* the progress indicator.
- **All notes list** — below the map on the same page, built automatically from the collection: most recently updated first, with status emoji, subtitle and date. Covers what the map can't: phones, scanning every note at once, search engines, and what's new for returning visitors.
- **Note page** — the note, plus: status badge, `builds-on` / `related` links, automatic backlinks ("referenced by…"), last updated.
- **Links from Learning Notes** — paper posts link into the relevant fundamentals note. Fundamentals notes are *not* listed in the chronological Learning Notes feed: they get revised, so dated posts would misrepresent them.
- **Paths (optional, later)** — curated routes through existing notes, e.g. *From neuron to GPT*.

### `Map.md`

The roadmap as a nested Markdown list (the format markmap reads). Linking a topic is just adding a link when its note exists:

```markdown
# AI Learning Mindmap
## Classical AI Algorithms
### Search & Planning
- [DFS, BFS](DFS-BFS.md)
- A*, heuristic evaluation
- State representation & transition functions
...
```

Topics that appear in several areas (attention in Deep Learning *and* LLM Internals; data pipelines in ML Core *and* AI Systems) link to the **same note** — one explanation, reachable from several branches.

### Site-side changes

```
franciscomesquitaAI.github.io/
├── _config.yml               ← collection, defaults, relative_links for collections
├── _fundamentals/                   ← submodule → AI-Fundamentals-Study
├── _layouts/note.html        ← status, builds-on, related, backlinks
├── _includes/
│   ├── mathjax.html          ← math (site currently has none)
│   ├── mermaid.html          ← Mermaid diagrams (Obsidian renders them natively)
│   └── demo.html             ← iframe embed for demos/*.html
└── Fundamentals.html         ← explanation + markmap mindmap (live; reads the map from _fundamentals/Map.md)
```

```yaml
navbar-links:
  Fundamentals: "Fundamentals"
  Learning Notes: "LearningNotes"
  Projects: "Projects"
  Publications: "Publications"

collections:
  fundamentals:
    output: true
    permalink: /fundamentals/:name/

relative_links:
  collections: true            # make [x](Note.md) links work inside the collection

defaults:
  - scope: { path: "", type: "fundamentals" }
    values:
      layout: "note"
      comments: true
```

`_fundamentals/drawings/` and `_fundamentals/README.md` are excluded from the build.

## Media toolbox

| Medium | In Obsidian | On the site |
|---|---|---|
| Text + math | `$$...$$` | MathJax |
| Hand drawings | Excalidraw → copy as PNG → paste (lands in `images/`) | Image |
| Diagrams | ```` ```mermaid ```` blocks | Mermaid include |
| Animations | GIF / MP4 upload | Image / video |
| Interactive demos | `demos/<name>.html` (self-contained HTML/JS) | Embedded via `demo.html` |
| Heavier demos | Link to Colab / Hugging Face Space | Link or embed |
| Code | Fenced code blocks | Syntax-highlighted |

**Gotchas to verify during setup:**
- Math: kramdown can mangle `_` and `*` inside single-`$` inline math. Prefer `$$...$$` (kramdown treats inline `$$` as inline math), or test what MathJax config handles both.
- Obsidian-only syntax doesn't render on the site: `[[wikilinks]]`, `![[embeds]]`, callouts (`> [!note]`), `%%comments%%`. Callouts and comments could get a small styling/strip step later if needed.

## Existing material to migrate

Already in the vault (`Learn/Notes/`):
- `Fundamental Learning - AI Mindmap.md` → became `Map.md` (with the site's newer map content)
- `DFS-BFS.md` → template only, not written yet — natural first note
- `Classical AI Algorithms.md` → hub note with a `[[DFS-BFS]]` wikilink; superseded by the map (the area branch replaces hub notes)

## Status

- ✅ **Fundamentals tab live** (`Fundamentals.html`): explanation + interactive markmap mindmap. Subtitle: *"What I cannot create, I do not understand."* (Feynman).
- ✅ **All notes list** below the map, and the `fundamentals` collection registered in `_config.yml` (permalink `/fundamentals/:name/`). Shows a placeholder until notes exist.
- ✅ **Note structure** defined: [`note-template.md`](note-template.md), status criteria, writing process.
- ✅ **Map moved** to `Map.md` in the notes repo; `Fundamentals.html` reads it from the submodule and turns `[Topic](Note.md)` links into note URLs with the status emoji. `_includes/fundamentals-map.md` removed.
- ✅ **Site side built and verified locally** (Docker, `github-pages` gem, `--safe`): submodule `_fundamentals/`, `note.html` layout (status badge, updated date, builds-on / related, backlinks), MathJax / Mermaid / demo includes, `relative_links` for the collection, `README.md` / `Map.md` / `drawings/` excluded from the build.

## Next steps

1. ~~**Create the GitHub repo**~~ ✅ [`AI-Fundamentals-Study`](https://github.com/franciscomesquitaAI/AI-Fundamentals-Study) created and cloned into the vault at `Learn/AI-Fundamentals/`; `DFS-BFS.md` and the mindmap moved in. Renamed to `Map.md`, link format set to relative, first push done.
2. ~~**Build the site side**~~ ✅ Built and verified locally. **Go live only once DFS-BFS reaches 🌱 seed:** every note in the repo with front matter is published (add `published: false` to a note's properties to hold it back).
3. **Write DFS-BFS as the first note** — with at least one non-text medium (a drawing of the traversal order, or a small step-through demo) — and use it to test the note structure before writing the rest.
