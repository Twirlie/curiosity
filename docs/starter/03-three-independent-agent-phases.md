# 03 — Three independent agent phases

## User

> I would like it to have 3 broad phases. Initial data gathering and categorization, knowledge synthesis, end product creation. These phases would be carried out by different agent sessions using different models.

## Agent — structured capture

Three distinct phases, each with its own objective, operating instructions, model selection and deliverables. **Each phase produces persistent artifacts that serve as inputs for the next phase, rather than relying on conversational context.**

| Phase | Role | Transformation | Output |
| --- | --- | --- | --- |
| 1 | Researcher | Discover, explore, collect, extract, categorize | Structured research repository |
| 2 | Thinker | Analyze, connect, reason, explain, structure | Synthesized knowledge and book blueprint |
| 3 | Creator | Write, illustrate, develop, assemble, refine | Interactive HTML book |

### Phase 1 — Data gathering and categorization

Explore the subject broadly, follow interesting leads, discover subtopics, collect and parse sources, extract facts/explanations/quotes/examples, gather datasets/formulas/reference imagery, categorize findings and identify unresolved questions. Preserve useful details before deciding their final place in the book.

```txt
01-research/
├── topic-map.json
├── sources.json
├── findings.db
├── research-notes/
├── quotations/
├── datasets/
├── reference-images/
├── source-documents/
└── research-summary.md
```

Ideal model: economical, fast, strong tools, large context and reliable structured extraction.

### Phase 2 — Knowledge synthesis

Not a summary. Interpret collected material, identify relationships, establish what matters, build explanations and discover what deserves further attention. Produce conceptual explanations, analogies, historical narratives, examples, connections, chapter sequence and visual/interactive specifications.

```txt
02-synthesis/
├── knowledge-base/
├── concept-relationships.json
├── explanations/
├── narratives/
├── examples/
├── book-outline.md
├── chapter-specifications/
├── visual-specifications/
├── interactive-specifications/
└── editorial-direction.md
```

Ideal model: strong reasoning, conceptual understanding, creativity, long context and educational intuition. Allocate the most capable reasoning model here.

### Phase 3 — End product creation

The author/designer/developer receives synthesis and original research. Write and refine prose, generate assets, implement interactive components, build navigation and test the reading experience.

```txt
03-production/
├── chapters/
├── illustrations/
├── charts/
├── diagrams/
├── components/
├── simulations/
├── styles/
├── reviews/
└── website/
    ├── index.html
    ├── chapters/
    └── assets/
```

Ideal model: prose, coding, visual design and instruction following.

### Model specialization

| Capability | Research | Synthesis | Creation |
| --- | --- | --- | --- |
| Tool use | Critical | Moderate | High |
| Reasoning | Moderate | Critical | High |
| Context | High | Critical | High |
| Writing | Moderate | High | Critical |
| Coding | Low | Moderate | Critical |
| Creativity | Moderate | High | Critical |
| Cost efficiency | Critical | Secondary | High |

Keep model selection configurable. A lightweight deterministic controller launches sessions, validates artifacts, handles transitions and preserves checkpoints.

```yaml
project:
  topic: "How modern computer processors work"
  audience: "Curious technical reader"
  depth: comprehensive
phases:
  research:
    model: research-model
    instructions: prompts/research.md
    output: 01-research/
  synthesis:
    model: reasoning-model
    instructions: prompts/synthesis.md
    input: 01-research/
    output: 02-synthesis/
  production:
    model: creative-coding-model
    instructions: prompts/production.md
    input:
      - 01-research/
      - 02-synthesis/
    output: 03-production/
```

### Controlled feedback

Synthesis can request targeted supplementary research; creation can request missing explanations. Reopen earlier phases with bounded budgets and explicit requests.

### Design next

Project specification, agent playbooks, artifact schemas, handoff contracts and completion criteria. Starting assumption: local filesystem, existing harnesses and a small orchestration script. No custom frontend until validated.

**Key principle:** information, understanding and expression are distinct intellectual tasks.
