# 04 — Retaining academic depth within the three phases

## User

> Incorporate ideas from the earlier academic model to this 3-phase approach

## Agent — structured capture

Retain the intellectual machinery of the earlier academic model without adopting its organizational complexity. Consolidate thirteen roles into three independent sessions.

**Information → Understanding → Expression**

### Phase 1 — Research

The researcher acts as strategist, researcher and librarian. Maintain a dynamic research frontier: unanswered, partially answered and answered questions. Findings generate new questions. Investigate origins, foundations, mechanisms, applications, comparisons and limits.

Acquire more than snippets: articles, tutorials, manuals, papers, video transcripts, lectures, datasets, formulas, code, visual references and primary sources. Parse and preserve source locations.

Atomic information types: fact, concept, mechanism, quotation, example, dataset, event, relationship, question and visual reference.

```json
{
  "id": "finding_0142",
  "type": "mechanism",
  "topic": "Escapement",
  "content": "The escapement regulates the release of stored energy from the mainspring while periodically delivering energy to the oscillator.",
  "related_topics": ["mainspring", "balance wheel", "gear train"],
  "source_id": "source_028",
  "tags": ["mechanical principles", "energy transfer", "timekeeping"]
}
```

Coverage dimensions: definition, history, mechanisms, motivations, foundations, applications, alternatives, limitations and connections.

Deliverables: manifest.json, topic-map.json, research.db, research-frontier.json, sources/index.json, sources/documents and extracted, notes, datasets, quotations, visual-references, [handoff.md](http://handoff.md). Completion requires substantive coverage of major subtopics, source provenance and documented remaining gaps within budget.

### Phase 2 — Synthesis

Fresh context; access the repository but not previous conversational history. Combine analysis, curriculum design and education.

Build a lightweight concept graph: depends\_on, causes, enables, contrasts\_with, part\_of, precedes, illustrates. For mechanical watches, connect energy storage/mainspring, regulation/escapement/balance wheel and display/gear train. No dedicated graph database needed.

| Depth level | Example |
| --- | --- |
| Identification | What is an escapement? |
| Description | Which parts does it contain? |
| Mechanism | How do the parts interact? |
| Reasoning | Why does it work? |
| Consequence | What happens when a part changes? |
| Connection | How does it relate to the whole? |
| Intuition | How can a reader form a mental model? |

Challenge the explanation for missing intermediate steps, contradictions and prerequisites. Submit targeted requests when needed.

```json
{
  "request_id": "gap_012",
  "topic": "Balance wheel oscillation",
  "missing_information": "How changes in spring stiffness affect oscillation frequency.",
  "reason": "Required for explaining watch regulation.",
  "priority": "high",
  "requested_material": ["physical explanation", "relevant equations", "worked example"]
}
```

Educational architecture: sequence concepts naturally, develop narrative and prerequisites, connect chapters and identify effective visual moments. The outline emerges from synthesized knowledge, not from an immutable initial outline.

Example asset specification: escapement-demo, interactive simulation, showing how continuous rotational energy becomes controlled intermittent movement; escape wheel, pallet fork, balance wheel; playback speed, pause/resume, labels, step-through; chapter 4, How the escapement works. Synthesis specifies what to communicate, creation decides how.

Deliverables: manifest, concepts.json, relationships.json, knowledge.db, explanations, analogies, worked-examples, narratives, book-plan/[outline.md](http://outline.md), chapter/visual/interactive specifications, terminology.json, knowledge-gaps.json, [handoff.md](http://handoff.md). Completion: coherent explanations, connected major concepts, critical gaps resolved and substantive book blueprint.

### Phase 3 — Creation

Combine author, designer, developer, editor and publisher. Use MDX semantic components rather than arbitrary HTML. Example structure: The Heart of a Mechanical Watch → introductory prose → Figure watch-cutaway → Controlling the Release of Energy → Concept escapement → InteractiveDemo escapement-demo → WorkedExample gear-ratio → HistoricalNote lever-escapement → FurtherReading source\_028.

Reusable educational components: technical illustrations, charts, graphs, simulations, worked examples, historical images and quotations, executable code.

Interactive example from chat: ideal torsional oscillator with reference frequency 2.5 Hz. Frequency f = (1/2π)√(k/I). Sliders for relative spring stiffness and rotational inertia change the graph, frequency and period. Demonstrations should be integrated directly in the relevant prose.

Editorial passes: factual accuracy, explanatory depth, writing quality, visual communication, coherence and technical functionality. Deterministic checks for links, assets, citation references, compilation, code and interaction tests.

Deliverables: manifest, manuscript/chapter-01.mdx, illustrations/charts/diagrams/photos, components, simulations, styles, tests, reviews and dist/website.

### Shared infrastructure

One SQLite database plus filesystem. Tables: sources, findings, passages, questions, datasets (research); concepts, relationships, explanations, chapter\_plans, asset\_specs (synthesis); chapters and assets (creation); reviews/tasks (all); runs (controller). Large source documents, manuscripts and images remain files.

Research gets web search, document parsing and source archival; all phases get knowledge retrieval, semantic search and data analysis/code execution; synthesis maps relationships; synthesis/creation request targeted research; creation gets image/diagram tools, build and browser tests. Expose tools via CLI/MCP.

### Handoffs and quality

Every phase produces a manifest covering objectives, artifact inventory, coverage, unresolved issues, completion status and recommendations. The controller validates artifacts before transition. Illustrative dashboard counts in the discussion were fictional, not measured.

Configurable quality profile: research breadth, conceptual depth, source rigor, visual richness and interactivity (1–5). This permits a casual illustrated guide or more technical book without changing architecture.

### Retained ideas

Recursive frontier, atomic records, lightweight graph, provenance, editorial learning progression, gap requests, MDX components, static compiler, editorial and automated tests, bounded feedback and persistent storage.

### Proposed stack

Python, existing harnesses, per-phase model configuration, CLI/MCP, SQLite + FTS5, optional embeddings, Docling/Trafilatura, JSON/YAML/Markdown, Astro/Starlight, MDX, React, Vega-Lite/D3, SVG/Mermaid/Graphviz, KaTeX, Playwright, Git.

**Conclusion:** A three-stage knowledge compiler: the world into structured information; information into understanding; understanding into an experience. Next design tasks: artifact schemas, agent playbooks and handoff contracts. These are proposed, not tested.
