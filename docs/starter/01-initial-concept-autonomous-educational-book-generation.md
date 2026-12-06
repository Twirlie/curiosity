# 01 — Initial concept: Autonomous educational book generation

## User

> Can we investigate the prospect of building a system for allowing an agent to compose an educational book on a topic. Recent attempts have shown shallow promise but lack depth. I would like to build a system to allow agents to set a goal, research independently, compile information into well structured databases and artifacts, parse the information, and build a comprehensive html based site with multiple chapters featuring well structured prose, quotes, snippets, and visual elements (charts, figures, graphs, illustrations, and interactive demos).

## Agent — structured capture

The strongest initial approach is an **agentic research and publishing engine**, rather than an agent that simply writes books. Writing should be the downstream product of a much larger knowledge-building process. Accumulate, organize, interrogate and validate knowledge before attempting to teach it.

The goal is a purpose-built digital textbook: comprehensive chapters; deep explanations of underlying principles and mechanisms; traceable research, citations and quotations; illustrations, technical diagrams, charts and figures; code snippets and worked examples; interactive simulations; glossaries, concept indexes and cross-chapter navigation. The underlying repository is as valuable as the published website.

### 1. Architecture

Goal and book specification → research and discovery → persistent knowledge repository → knowledge synthesis → curriculum and chapter planning → composition and asset production → review and verification → HTML book and archive. Review can reopen research; synthesis can identify new knowledge gaps.

### 2. Existing work and reading experiences

- [Stanford STORM](https://github.com/stanford-oval/storm): perspective discovery, knowledge curation and cited article generation.
- [WriteHERE](https://aclanthology.org/2025.emnlp-main.1254/): recursive planning combining research, reasoning and composition.
- [DeepWriter](https://conftrace.com/papers/92160443-deepwriter-a-multi-agent-collaboration-framework-for-information-rich-ultra-long-book-writing): multi-agent book-length writing with citations and imagery.
- [Microsoft GraphRAG](https://microsoft.github.io/graphrag/): knowledge graph and corpus-wide synthesis.
- [Anthropic's multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system): parallel investigations and separate contexts.
- [Distill](https://distill.pub/2017/feature-visualization/), [Seeing Theory](https://seeing-theory.brown.edu/) and [Jupyter Open Textbook](https://books.open.tudelft.nl/home/catalog/book/187): examples of compelling interactive educational material.

### 3. Specialized roles

| Role | Responsibility |
| --- | --- |
| Director | Goals, progress, resources and completion |
| Research strategist | Research questions and branches |
| Researcher | Discover, read and investigate |
| Librarian | Archive, extract metadata, deduplicate, index |
| Analyst | Mechanisms, relationships, contradictions |
| Curriculum designer | Learning objectives and chapter progression |
| Author | Evidence-grounded prose |
| Visual designer | Visual explanations and assets |
| Developer | Simulations, interactive demos and code |
| Fact-checker | Verify claims, quotes and calculations |
| Educator | Depth, clarity and pedagogy |
| Editor | Coherence and terminology |
| Publisher | Assemble, validate and build |

These are logical roles, not thirteen agents running permanently.

### 4. Depth through recursive investigation

The system must actively discover what it does not know. A transformer book, for instance, would go beyond tokenization and attention to investigate why dot products measure similarity, why attention scales by the square root of dimension, how softmax behaves, historical limitations of recurrence, Q/K/V projections, backpropagation, quadratic complexity and sparse or linear alternatives.

Each discovered question becomes a research task with priority, status, evidence requirements and relationships. Stop based on useful coverage and resource limits, not an arbitrary search count.

Depth dimensions: definition, motivation, mechanism, foundations, derivation, history, application, comparison, limitations, misconceptions and evidence. Not every dimension applies to every concept.

### 5. Persistent knowledge architecture

Agents communicate through persistent structured artifacts, not enormous conversations. Proposed collections: projects, sources, passages, concepts, relationships, claims, evidence, questions, datasets, chapters, assets, reviews and agent\_runs.

An atomic claim can contain an ID, concept, claim text, type, source and section locator, relationship to evidence (support/contradiction), verification status, related concepts and chapter targets. Example: scaling dot products reduces softmax saturation risk at large key dimensions; related to softmax, variance and gradient behavior.

A directed concept graph can map linear algebra, probability and calculus to dot products, softmax, query-key scores and attention weights. It reveals prerequisites and supports chapter ordering.

### 6. Ingestion

Discovery → accessible full-text acquisition → layout-aware parsing → normalization → claim and data extraction → verification → indexing → permitted archival. Search snippets are discovery, not sufficient research. Follow bibliographies and distinguish established facts from interpretations. [Docling](https://docling.ai/) was proposed for structured document conversion, tables and formulas.

### 7. Curriculum and composition

Provide the author curated evidence packets, terminology, neighboring chapter summaries and objectives instead of the entire database.

Example chapter: The Mechanics of Attention. Prerequisites: matrix multiplication, similarity and distributions. Objectives: derive scaled dot-product attention, explain Q/K/V and implement it. Sections: problem, foundations, derivation, numerical example, implementation and limitations. Assets: architecture diagram, interactive matrix, Python example, complexity chart.

### 8. Visual and interactive elements

Technical illustrations, empirical charts, conceptual diagrams and simulations should explain rather than decorate. An example in the chat was a softmax temperature slider: given logits 2.5, 1.8, 0.9, 0.2 and −0.5, calculate pᵢ = exp(zᵢ/T) / Σ exp(zⱼ/T). Low temperature sharpens the distribution; high temperature makes it more uniform.

### 9. Book compiler

Use semantic MDX rather than independently written HTML pages. Components such as ConceptRef, Figure, Equation, InteractiveDemo, WorkedExample, CodeExample, Citation and KnowledgeCheck reference registered assets. A common renderer maintains consistent styles and citations and could later support other formats.

Proposed workspace: book.yaml; research/sources, extracted, datasets, knowledge.db; planning/curriculum.json, concept-graph.json, research-questions.json; content/chapter-01.mdx; assets/illustrations, charts, diagrams, code; components/educational, simulations; reviews; tests; dist/published-website.

### 10. Initial technology proposal

Python; LangGraph; provider-independent adapters; Exa/search APIs; OpenAlex/Crossref/arXiv; Docling/Trafilatura; SQLite initially, PostgreSQL later; embeddings; NetworkX or relational graph tables; filesystem/object storage; NumPy/Pandas; Astro/Starlight; JSON + MDX; React or Svelte; Vega-Lite/D3; Mermaid/Graphviz/SVG; KaTeX; Playwright; Git.

Avoid dedicated graph databases and distributed infrastructure until research effectiveness is proven.

### 11. Quality assurance

Evaluate research coverage, conceptual depth, citation quality, pedagogical progression, cross-chapter coherence, visual effectiveness and interactive correctness. The dashboard in chat was illustrative, not measured. Validate citations, exact quotations, code execution, chart data and simulation numerics; turn failures into targeted research/revision tasks.

### 12. Roadmap

1. Research engine → inspectable dossier.
2. Knowledge synthesis → structured knowledge base.
3. Composition → coherent multi-chapter manuscript.
4. Multimedia publishing → educational website.
5. Interactivity → digital textbook.
6. Autonomous refinement → maintainable publishing engine.

### 13. Pilot

Digital signal processing: proposed 6–8 chapters, 15–25k words, 40–80 sources, 20+ visuals, 6+ demos, 10+ examples. Topics: signals/systems, sampling, Fourier transform, DFT/FFT, digital filters, convolution/correlation and applications. Compare a single-agent baseline, research-plus-writing, and full recursive knowledge-building.

### 14. Challenges and long-term opportunity

Unproductive loops, weak sources, compounding errors, inconsistent notation, repetition, copyright, unsafe code execution and computational overhead. More agents do not guarantee depth. A reusable knowledge acquisition and synthesis engine could produce books, courses, reports, presentations and AI tutors from the same repository.

**Status:** ambitious proposed architecture, not tested. Stack, pilot and evaluation metrics were suggestions, not requirements.
