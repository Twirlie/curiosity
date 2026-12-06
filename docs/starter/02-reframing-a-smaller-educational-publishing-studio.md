# 02 — Reframing: A smaller educational publishing studio

## User

> This is very fascinating.  My intention is less academic. Something like this but less ambitious.

## Agent — structured capture

Scale down from an autonomous academic research institution to an **agent-powered educational publishing studio**.

A typical request might be: “Create an illustrated book that teaches me how computer operating systems work, from the fundamentals through practical implementation.” The result should be an enjoyable, comprehensive website worth spending several evenings exploring.

### Simpler workflow

| Step | Purpose |
| --- | --- |
| Plan | Establish scope and a provisional outline |
| Explore | Follow leads and collect useful material |
| Organize | Structure notes, concepts, sources and examples |
| Compose | Engaging chapters, illustrations and interaction |
| Review | Identify shallow explanations and gaps |
| Publish | Polished navigable HTML |

A single capable agent in a persistent workspace could perform these steps initially; a complex multi-agent framework is unnecessary.

### Desired reading experience

- [Bartosz Ciechanowski](https://ciechanow.ski/): visual explanations of intricate mechanisms.
- [The Pudding](https://pudding.cool/): data-driven storytelling and visual exploration.
- [Red Blob Games](https://www.redblobgames.com/): technical concepts taught through experimentation.
- [Explorable Explanations](https://explorabl.es/): learning through curiosity and interaction.

Somewhere between a nonfiction book, illustrated encyclopedia and interactive long-form essay. Not necessarily academic rigor, but intellectual substance.

### What to build

Agent harness, research toolkit, persistent workspace, task manager, publishing framework, asset toolkit and review mechanism. Avoid dedicated databases, graphs and complex orchestration initially; Markdown, JSON, SQLite and an orderly filesystem may suffice.

```txt
book/
├── goal.md
├── outline.md
├── progress.json
├── research/
│   ├── notes/
│   ├── sources.json
│   └── questions.md
├── chapters/
├── assets/
├── interactive/
├── reviews/
└── website/
```

### Depth without academic overhead

Explain mechanisms rather than merely defining terms. Follow enriching tangents, use examples and analogies, explain historical motivations, connect chapters, visualize difficult material and revisit superficial passages. Avoid generic summaries, repetition and filler.

### First experiment

A reusable Book Agent would consist of four elements:

- Instructions: detailed editorial and operational playbook.
- Tools: research, file manipulation, coding and asset generation.
- Workspace: persistent state surviving context resets.
- Website template: consistent, polished reusable components.

Prototype using an existing coding agent before building a custom application. The unresolved question is whether a playbook, persistent workspace and editorial process are sufficient to overcome shallowness.

**Recommendation:** Start with the workflow, not the infrastructure. Produce one exceptional educational book, then automate and generalize what works.
