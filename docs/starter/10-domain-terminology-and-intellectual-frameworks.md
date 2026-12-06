# 10 — Domain terminology and intellectual frameworks

## Original user prompt

> We need to discover domain terminology that fits the system. For example, you used the term “research frontier”

## Purpose

Develop a shared domain vocabulary for Curiosity: the intellectual processes, artifacts, relationships and operations that agents, documentation, schemas and code use consistently. Domain-Driven Design calls this a *ubiquitous language*. The terminology should describe implementable behaviors, not merely rename ordinary operations.

**Status:** Proposed vocabulary for refinement, not a finalized ontology or implemented schema.

## 1. Core phase terminology

| Phase | Proposed name | Transformation | Activity |
| --- | --- | --- | --- |
| 00 | Inquiry | Curiosity → Intent | Question formation and intellectual direction |
| 01 | Discovery | Intent → Information | Seeking, acquiring and curating information |
| 02 | Sensemaking | Information → Understanding | Interpretation, reasoning and knowledge synthesis |
| 03 | Composition | Understanding → Expression | Educational writing, visualization and publishing |

These names are proposed adaptations, not established stages of one methodology. They correspond to the four existing phases of the Curiosity project.

## 2. Inquiry lexicon

| Term | Meaning within Curiosity |
| --- | --- |
| Inquiry seed | Initial curiosity, observation or question |
| Information need | Underlying gap in the reader’s understanding |
| Question elicitation | Discovering what the reader genuinely wants to know |
| Problem framing | Establishing the perspective of the investigation |
| Driving question | Central question governing the project |
| Question decomposition | Breaking the question into investigable subordinate questions |
| Inquiry directive | Approved specification of intent, scope and desired understanding |
| Competency questions | Questions the resulting knowledge base should be capable of answering |
| Enduring understanding | Fundamental insight the reader should retain |
| Scope boundary | Limits of the intended investigation |

**Competency questions**, drawn from ontology engineering, can serve as intellectual acceptance tests. **Backward design**, from instructional design, starts with desired understanding and works backward to identify the necessary material. Both are particularly useful for the inquiry skill.

## 3. Discovery lexicon

| Term | Meaning within Curiosity |
| --- | --- |
| Research frontier | Evolving collection of questions awaiting investigation |
| Information foraging | Seeking valuable information while balancing effort and expected usefulness |
| Information scent | Clues that a source or research direction may be valuable |
| Exploratory search | Searching to develop understanding rather than retrieve a predetermined answer |
| Wayfinding | Navigating an unfamiliar knowledge domain |
| Berrypicking | Accumulating information while discoveries reshape subsequent searches |
| Citation chaining | Discovering additional sources through references and citations |
| Research thread | Connected sequence of investigations |
| Source corpus | Collection of acquired source material |
| Knowledge extraction | Identifying meaningful information in source material |
| Information atom | Small, independently retrievable piece of information |
| Provenance | Origin and transformation history of information |
| Triangulation | Examining information through multiple sources or perspectives |
| Research coverage | Extent to which relevant questions have been investigated |
| Information saturation | Point at which additional acquisition yields diminishing useful information |

**Research frontier** is a proposed operational adaptation of the search frontier in computer science. It is not the same as the bibliometric term *research front*, which describes clusters of active scientific research.

### Berrypicking and information foraging

Marcia Bates’s 1989 berrypicking model describes information seeking in which questions evolve as discoveries are made. This closely matches the desired research behavior: collect findings, follow useful leads, revise the questions and continue investigating rather than executing a fixed list of searches.

The research frontier makes this behavior operational: prioritize questions, investigate them, record findings with provenance, add emergent questions, and reassess coverage and diminishing returns.

Diagram in words: initial question → discovery → new question → connection → deeper inquiry. Information accumulates at each step.

## 4. Sensemaking lexicon

| Term | Meaning within Curiosity |
| --- | --- |
| Sensemaking | Developing coherent understanding from accumulated information |
| Knowledge synthesis | Combining information into integrated explanations and insights |
| Conceptual model | Representation of how a subject works |
| Concept map | Network of concepts and meaningful relationships |
| Taxonomy | Hierarchical classification of concepts |
| Ontology | Formal representation of entities, categories and relationships |
| Semantic relationship | Meaningful connection between knowledge entities |
| Inference | Deriving a conclusion from available information |
| Causal chain | Sequence of cause-and-effect relationships |
| Explanatory model | Representation accounting for how or why something occurs |
| Knowledge gap | Missing understanding preventing a satisfactory explanation |
| Conceptual dependency | Knowledge needed before understanding another concept |
| Mental model | Intuitive internal representation of a system |
| Abstraction | Representing essentials while suppressing unnecessary detail |
| Explanatory depth | Extent to which explanations reveal underlying principles |
| Knowledge scaffolding | Structuring knowledge so understanding develops progressively |

### The sensemaking loop

Pirolli and Card’s sensemaking model distinguishes information foraging from constructing representations that make sense of evidence. This offers a conceptual foundation for separating Discovery from Sensemaking while permitting feedback between them.

- Foraging: search and filter → collect and extract → information corpus.
- Sensemaking: organize and relate → construct models → develop understanding.
- Feedback: knowledge gaps drive targeted further research.

The synthesis agent should produce explanatory models and causal chains, not merely summaries of the source corpus.

## 5. Composition lexicon

| Term | Meaning within Curiosity |
| --- | --- |
| Content architecture | Organizational structure of the publication |
| Narrative arc | Intellectual journey through the subject |
| Learning progression | Sequence in which understanding develops |
| Information typing | Classifying content by communicative purpose |
| Content atom | Independently reusable unit of authored content |
| Semantic authoring | Writing according to meaning rather than appearance |
| Progressive disclosure | Introducing complexity gradually |
| Visual encoding | Representing information through graphical properties |
| Explanatory visualization | Visual element specifically designed to communicate understanding |
| Explorable explanation | Explanation readers can investigate interactively |
| Editorial voice | Consistent character and style of writing |
| Single-source publishing | Producing different deliverables from shared source content |
| Transclusion | Including reusable content by reference |
| Content fidelity | Faithfulness of published material to underlying knowledge |

The Darwin Information Typing Architecture (DITA) provides useful ideas about modular topics, information typing and reuse. Curiosity can borrow these ideas without adopting DITA itself.

## 6. Cross-phase lexicon

| Term | Meaning within Curiosity |
| --- | --- |
| Artifact | Persistent output produced by an agent |
| Handoff | Transfer of artifacts and responsibility between phases |
| Traceability | Ability to follow published information back to its origins |
| Knowledge lineage | Chain of transformations from source to explanation to publication |
| Epistemic status | Whether information is established, inferred, disputed or uncertain |
| Knowledge sufficiency | Whether enough understanding exists to fulfill the inquiry |
| Information gain | Useful new information produced by an investigation (informal operational sense) |
| Semantic redundancy | Information expressing essentially the same meaning |
| Inquiry drift | Movement away from the original intellectual intention |
| Knowledge gap closure | Resolving a previously identified deficiency |
| Phase gate | Conditions that must be satisfied before advancing |

## 7. Translating terminology into software

| Domain term | Proposed software representation |
| --- | --- |
| Inquiry seed | [seed.md](http://seed.md) |
| Inquiry directive | directive.json |
| Competency questions | competency\_questions.json |
| Research frontier | Prioritized question queue |
| Research thread | Related investigation records |
| Source corpus | Document repository |
| Information atom | Database record |
| Provenance | Source and passage references |
| Conceptual model | Structured explanation |
| Concept map | Nodes and typed relationships |
| Knowledge gap | Tracked research request |
| Narrative arc | Book outline |
| Content atom | MDX content unit |
| Explorable explanation | Interactive component |
| Knowledge lineage | Linked artifact identifiers |
| Phase gate | Validation routine |

These are proposed representations, not fixed requirements. The lean system can implement them with files and SQLite rather than specialized databases.

## 8. Emerging domain model

Inquiry seed → elicitation and framing → inquiry directive → question decomposition → research frontier → foraging and extraction → information corpus → sensemaking and inference → knowledge model → narrative and content architecture → publication blueprint → composition and visualization → educational publication.

Knowledge gaps can reopen the research frontier. The inquiry directive governs all phases. The publication should ultimately answer the driving question and satisfy the competency questions.

## 9. Bodies of knowledge to investigate

| Field or framework | Relevance |
| --- | --- |
| Information Foraging Theory | Efficient autonomous research |
| Berrypicking Model | Adaptive, discovery-driven investigation |
| Sensemaking Theory | Transforming information into understanding |
| Knowledge Organization Systems | Categorization and semantic relationships |
| Ontology Engineering | Knowledge representation and competency questions |
| Understanding by Design | Formulating desired understanding |
| Cognitive Load Theory | Managing explanatory complexity |
| Cognitive Apprenticeship | Teaching reasoning and mechanisms |
| Knowledge Cartography | Mapping conceptual relationships |
| Explorable Explanations | Interactive educational communication |
| Domain-Driven Design | Consistent system terminology |

### Reference starting points

- Marcia J. Bates, “The Design of Browsing and Berrypicking Techniques for the Online Search Interface” (1989).
- Peter Pirolli and Stuart Card, “The Sensemaking Process and Leverage Points for Analyst Technology as Identified Through Cognitive Task Analysis” (2005).
- Grant Wiggins and Jay McTighe, Understanding by Design (backward design).
- [OASIS DITA architecture specification](https://docs.oasis-open.org/dita/v1.2/cs01/spec/archSpec/basic-concepts.html).
- [Explorable Explanations](https://explorabl.es/).

These are research starting points identified in the discussion, not a newly verified bibliography.

## 10. Living domain lexicon

Add a canonical [DOMAIN.md](http://DOMAIN.md) to the shared project root alongside [AGENTS.md](http://AGENTS.md), config.yaml, skills/, tools/, template/ and projects/. All agent sessions use the same definitions. Version the lexicon and refine it as prototypes reveal better distinctions.

**Priority concepts:** research frontier, information foraging, berrypicking, sensemaking, competency questions, explanatory models, knowledge sufficiency and knowledge lineage.

These terms are valuable because they describe intellectual mechanisms that can be encoded in skills, artifact contracts and validation routines.

## Related library pages

- [05 — Phase 0: Inquiry formation and the directive](05-phase-0-inquiry-formation-and-the-directive.md)
- [04 — Retaining academic depth within the three phases](04-retaining-academic-depth-within-the-three-phases.md)
- [09 — Directing agents with skills, instructions and tools](09-directing-agents-with-skills-instructions-and-tools.md)

*Capture note: This page preserves the terminology discussion in a structured reference format. Chat diagrams have been translated into text; terminology remains provisional.*
