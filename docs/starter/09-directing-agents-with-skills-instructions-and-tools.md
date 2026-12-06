# 09 — Directing agents with skills, instructions and tools

## Original user prompt

> How do we direct the agents? Included skills?

## Core proposal

Use agent skills to package the methodology, instructions, reference material and utility scripts into reusable capabilities that existing agents can load.

| Mechanism | Purpose |
| --- | --- |
| Agent instructions | Establish role, objectives and boundaries. |
| Skills | Teach specialized intellectual and technical methodologies. |
| Project directive | Define what must be accomplished for this particular topic. |
| Tools | Provide executable capabilities such as search, storage and website building. |

Instructions define responsibilities. Skills define methodology. The directive defines the goal.

## 1. Four primary skills

The open [Agent Skills specification](https://agentskills.io/) provides a portable format for instructions, references, scripts and assets. Codex and Claude Code are candidate harnesses; installation and invocation differ and must be tested.

| Phase | Primary skill | Purpose |
| --- | --- | --- |
| 0 | inquiry-formation | Turn curiosity into a defined intellectual pursuit through question formulation, exploratory dialogue, scope definition and directive generation. |
| 1 | deep-research | Independently investigate and organize information through recursive exploration, source discovery, extraction and categorization. |
| 2 | knowledge-synthesis | Transform information into understanding through concept mapping, mechanistic reasoning, gap identification and narrative construction. |
| 3 | book-production | Transform understanding into a polished educational website through writing, visual communication, interactive development and editorial refinement. |

## 2. Supporting skills

| Skill | Inquiry | Research | Synthesis | Creation |
| --- | --- | --- | --- | --- |
| Web research | Yes | Yes |  |  |
| Document extraction |  | Yes |  |  |
| Knowledge database |  | Yes | Yes | Yes |
| Source verification |  | Yes | Yes | Yes |
| Concept mapping |  |  | Yes |  |
| Educational writing |  |  | Yes | Yes |
| Data visualization |  |  | Yes | Yes |
| Technical illustration |  |  |  | Yes |
| Interactive demos |  |  |  | Yes |
| Website publishing |  |  |  | Yes |
| Quality review |  | Yes | Yes | Yes |

Existing skills can supply some of these capabilities. Build custom supporting skills only where necessary.

## 3. Skill structure

```txt
curiosity/
├── AGENTS.md
├── config.yaml
├── skills/
│   ├── inquiry-formation/
│   │   └── SKILL.md
│   ├── deep-research/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   └── scripts/
│   ├── knowledge-synthesis/
│   │   ├── SKILL.md
│   │   └── references/
│   ├── book-production/
│   │   ├── SKILL.md
│   │   ├── references/
│   │   ├── scripts/
│   │   └── assets/
│   └── supporting-skills/
├── template/
└── projects/
```

Each skill is a self-contained instructional package. Supplementary material is loaded as needed rather than consuming context unnecessarily.

## 4. Example research skill

Abbreviated deep-research/[SKILL.md](http://SKILL.md):

```markdown
---
name: deep-research
description: Independently investigate a subject, recursively explore questions, and populate a structured research repository.
---

# Objective
Acquire the information necessary to answer the approved inquiry directive. Prioritize understanding over information volume.

# Methodology
1. Read the inquiry directive.
2. Generate an initial research frontier.
3. Discover and examine relevant sources.
4. Extract and categorize substantive findings.
5. Identify new questions arising from discoveries.
6. Investigate unresolved questions recursively.
7. Evaluate coverage and repeat where necessary.

# Operating principles
- Investigate mechanisms, not merely definitions.
- Prefer original sources over derivative summaries.
- Preserve interesting details and concrete examples.
- Record contradictions and uncertainties.
- Avoid redundant research.
- Do not prematurely compose the book.

# Required outputs
- Categorized findings database
- Source registry
- Research notes
- Supporting artifacts
- Unresolved questions
- Handoff summary

# Completion criteria
The accumulated material should enable the synthesis agent to construct meaningful explanations of the central inquiry and its supporting questions.
```

The full skill would reference additional documents and scripts instead of putting everything into one enormous prompt.

## 5. Instruction hierarchy

- [AGENTS.md](http://AGENTS.md): universal project rules and operating conventions.
- Directive: what this project seeks to understand.
- Primary phase skill: how to conduct the current phase.
- Supporting skills: specialized methodologies.
- Tools: executable capabilities.

For example, the research skill teaches the agent how to investigate effectively; a search tool retrieves information; a database utility stores discoveries reliably.

## 6. Launching a session

Each independent model session can receive a simple initial prompt:

```txt
Execute the deep-research skill.

Project: projects/mechanical-watches/

Read the approved inquiry directive.
Follow the skill methodology.
Use the available supporting skills.
Persist all findings to the project workspace.
Complete the required deliverables before exiting.
```

Proposed configuration:

```yaml
phases:
  inquiry:
    model: model-a
    skill: inquiry-formation

  research:
    model: model-b
    skill: deep-research
    supporting:
      - web-research
      - document-extraction
      - knowledge-database

  synthesis:
    model: model-c
    skill: knowledge-synthesis
    supporting:
      - concept-mapping
      - knowledge-database
      - source-verification

  creation:
    model: model-d
    skill: book-production
    supporting:
      - educational-writing
      - data-visualization
      - technical-illustration
      - interactive-demos
      - website-publishing
```

This is a proposed Curiosity configuration format, not native Codex or Claude Code configuration. The runner would translate it into the harness's instructions and skill locations. Explicitly invoke required skills rather than relying entirely on automatic discovery.

## 7. Improving the system over time

| Observed problem | Skill to improve |
| --- | --- |
| Research is shallow | Deep research |
| Important questions are overlooked | Inquiry formation |
| Chapters merely summarize information | Knowledge synthesis |
| Prose feels generic | Educational writing |
| Illustrations are decorative | Visual communication |
| Demonstrations are simplistic | Interactive development |
| Books feel disjointed | Narrative construction |

Version skills in Git and compare the same inquiry across different models and skill versions. Improvements to methodology should not require rebuilding the orchestration software.

## 8. Initial implementation scope

- Four primary skills.
- One shared knowledge-storage utility.
- One reusable HTML publishing template.
- One project initialization and session-launching script.

Add supporting skills as weaknesses emerge. The skill format is portable, but tool permissions, installation paths and invocation mechanisms still require integration testing. The system is a proposal, not an implemented or benchmarked workflow.

**The skill library, rather than the orchestration software, becomes the core intellectual property of the system.** It encodes how to pursue curiosity, acquire knowledge, develop understanding and communicate it effectively.

## Related library entries

- [05 — Phase 0: Inquiry formation and the directive](05-phase-0-inquiry-formation-and-the-directive.md)
- [07 — Lean MVP: Four sessions and a shared workspace](07-lean-mvp-four-sessions-and-a-shared-workspace.md)
- [08 — Setting up a new topic](08-setting-up-a-new-topic.md)

This entry preserves the original prompt and a structured capture of the response; chat-only diagrams are represented in text and tables.
