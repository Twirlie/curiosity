# 07 — Lean MVP: Four sessions and a shared workspace

## User

> This is massive. What would a reduced, more efficient version look like?

## Agent — structured capture

Reduce the project to **four agent sessions, a shared directory, a handful of tools and a small Python script.** Do not build an agent platform. Build a workflow existing agents can execute reliably.

### 1. Minimal architecture

| Session | Task | Artifact |
| --- | --- | --- |
| 00 — Inquiry | Collaboratively formulate the question | [directive.md](http://directive.md) |
| 01 — Research | Investigate, collect and categorize | research/ |
| 02 — Synthesis | Develop explanations, connections and narrative | knowledge/ |
| 03 — Creation | Compose and build educational website | website/ |

Each session uses an independently selected model, its own instructions and the same project directory. No conversational history needs to pass between agents. Just artifacts.

### 2. Reduced stack

| Technology | Purpose |
| --- | --- |
| Python | Launch and coordinate sessions |
| Codex / Claude Code | Existing agent harnesses |
| Exa | Research and retrieval |
| SQLite | Categorized information |
| Markdown + JSON | Knowledge and instructions |
| Astro + MDX | Website generation |
| JavaScript + SVG | Interactive and visual elements |

### 3. Project structure

```txt
curiosity/
├── run.py
├── config.yaml
├── prompts/
│   ├── inquiry.md
│   ├── research.md
│   ├── synthesis.md
│   └── creation.md
├── tools/
├── template/
└── projects/
    └── my-book/
        ├── directive.md
        ├── research/
        ├── knowledge/
        └── website/
```

The four instruction files are effectively the intellectual operating system.

### 4. What to actually build

- Four agent playbooks: inquiry formation, recursive research, synthesis and educational composition.
- Lightweight runner: launch sessions, select models, supply instructions, check deliverables.
- Simple SQLite knowledge store: sources, findings, concepts, relationships and unanswered questions.
- Reusable website template: typography, navigation, figures, charts, quotations, snippets and interactive demos.

### 5. What to remove

| Remove | Replace with |
| --- | --- |
| Custom agent framework | Existing coding agents |
| Complex orchestration | Sequential Python script |
| Graph database | SQLite relationships |
| Vector database | Full-text search |
| Custom frontend | Terminal |
| Backend API | Direct file access |
| Complex tool server | Simple Python utilities |
| Distributed infrastructure | Local execution |
| Elaborate evaluation framework | Editorial review instructions |

### 6. Preserve the intellectual mechanisms

Inquiry formation, recursive research, structured source-linked information, true synthesis rather than summary, independent sessions with different models, educational craftsmanship and iterative refinement.

These distinguish the system from simply asking an LLM to write a book.

### 7. First prototype

Reduce further: no Python runner, custom database tools or app interface. Start with four carefully engineered prompts, a shared project directory, a website template and manually launched existing agents.

Illustrative development priorities: playbooks and methodology 45%; publishing template 30%; knowledge storage conventions 15%; orchestration 10%. These were proposed allocations, not measured effort.

**Main assumption to test:** existing harnesses can sustain sufficiently deep investigations given good instructions and persistent artifacts.

**Design philosophy: Minimize software complexity, not intellectual complexity.**
