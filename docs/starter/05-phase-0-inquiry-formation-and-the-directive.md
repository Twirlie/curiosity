# 05 — Phase 0: Inquiry formation and the directive

## User

> I realize through all this there is a critical phase 0: form the question. It’s important to know full what you want to know. We need a step to turn a momentary curiosity into a full directive with a stated question to answer.

## Agent — structured capture

Phase 0 might be the most consequential phase. A poorly formulated question can produce a technically excellent book that misses the reader's intention. Call it **Inquiry Formation**: transform instinctive curiosity into deliberate intellectual pursuit.

| Phase | Governing question | Output |
| --- | --- | --- |
| 0 — Inquiry | What do I actually want to understand? | Research and publishing directive |
| 1 — Research | What information exists? | Structured research repository |
| 2 — Synthesis | What does this information mean? | Coherent understanding |
| 3 — Creation | How can understanding be communicated? | Interactive educational book |

### 0.1 Capture the initial curiosity

A passing observation, a mechanism, historical event, unfamiliar technology, philosophical idea, practical skill or connection between subjects can be the starting point. The user need not arrive with a good prompt: formulating it is part of the system.

### 0.2 Expand the curiosity

Initially collaborative, conversational rather than a rigid questionnaire. Surface possible dimensions before narrowing scope. Mechanical watches, for example, can lead to history, physics, engineering, craftsmanship, design and culture. Discover what genuinely interests the reader.

### 0.3 Formulate a driving question

A central question, rather than merely a topic, gives the project an intellectual center of gravity.

| Topic | Driving question |
| --- | --- |
| Mechanical watches | How can a purely mechanical system measure time with remarkable precision? |
| Operating systems | How does a collection of electronic components become a programmable computing environment? |
| Ancient Rome | How did a small settlement become an empire capable of governing millions of people? |
| AI | How can mathematical operations on numbers produce apparently intelligent behavior? |
| Electricity | How do movements and interactions of electric charges enable modern civilization? |
| Music theory | Why do certain combinations of sound produce harmony, tension and emotional responses? |

Research accumulates knowledge necessary to answer something meaningful.

### 0.4 Decompose the question

For mechanical timekeeping:

- Foundational: What does it mean to measure time? What physical processes exhibit periodic behavior?
- Mechanistic: How is energy stored and transferred? How is motion regulated? How does oscillation become a display?
- Historical: How did mechanical timekeeping originate? Which innovations improved accuracy?
- Exploratory: What limits precision? Why do watches remain desirable? How do alternatives compare?

These are the initial research frontier, not a final outline.

### 0.5 Define desired understanding

Not merely “learn about mechanical watches.” The reader should develop intuitive knowledge of the physics and engineering, mentally trace energy through the movement, understand each major component's purpose, and appreciate historical innovations. This gives the project a meaningful completion criterion.

### 0.6 Define boundaries

Specify central question, motivation, prior knowledge, desired understanding, scope, depth, exclusions, freedom to explore, presentation and resource limits.

## Example inquiry directive — The Mechanics of Time

**Original curiosity:** How do mechanical watches work?

**Central question:** How can a purely mechanical system measure time with remarkable precision?

**Motivation:** Understand the ingenuity behind mechanical timekeeping and how simple principles combine to produce complex, precise behavior.

**Desired understanding:** Develop a mental model of an entire watch movement, from energy storage through regulation and display.

**Investigation areas:** Mechanical energy, oscillation, gear trains, escapements, history, manufacturing precision and sources of error.

**Audience:** Curious adult with general technical literacy but no specialized horological knowledge.

**Editorial direction:** Mechanism-driven, visually rich, intellectually engaging and accessible without sacrificing technical depth.

**Preferred elements:** Annotated illustrations, animated mechanisms, interactive simulations, historical anecdotes and worked examples.

**Exploration policy:** Encourage relevant discoveries beyond the initial question hierarchy. Avoid tangents that do not contribute to desired understanding.

**Completion criterion:** Reader can explain the watch as an integrated system, why its components are necessary and what determines accuracy.

Store the directive as human-readable Markdown and machine-readable JSON/YAML.

### Directive as governing artifact

Keep it available throughout all phases: research checks relevance, synthesis checks understanding, creation checks communication. Final evaluation asks whether the original question has been answered.

### Question evolution

Research may reveal a better question. Distinguish original curiosity, approved directive, emergent questions and proposed scope changes. Agents may expand subordinate questions; significant central-question changes require approval. Phase 0 conversational and user-directed by default, optional autonomous mode for simple inquiries.

```txt
book-project/
├── 00-inquiry/
│   ├── original-curiosity.md
│   ├── exploration.md
│   ├── directive.md
│   ├── directive.json
│   ├── question-tree.json
│   └── revision-history.json
├── 01-research/
├── 02-synthesis/
├── 03-production/
├── workspace.db
└── project.yaml
```

**Underlying philosophy:** Curiosity into intention; intention into information; information into understanding; understanding into experience.

It is a system for pursuing curiosity to its intellectual conclusion, with an educational book as the tangible result.
