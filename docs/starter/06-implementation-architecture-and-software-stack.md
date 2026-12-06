# 06 — Implementation architecture and software stack

## User

> From this point how would we build this system? What kind of software stack to use?

## Agent — structured capture

Build a local-first, model-agnostic agentic publishing application. Coordinate existing agents, provide tools, persist knowledge and produce self-contained educational sites. Avoid training models, custom agent harnesses and distributed infrastructure initially.

### 1. Architecture

Application interface (inquiry, project management, progress, preview) → deterministic Python orchestration → four independent agent sessions → SQLite, filesystem and CLI/MCP tools → Astro publishing engine → educational website.

### 2. Proposed stack

| Layer | Technology |
| --- | --- |
| Backend | Python / FastAPI |
| App frontend | React + TypeScript + Vite |
| Orchestration | Python state machine, optional LangGraph |
| Execution | Existing SDKs and CLI harnesses |
| Models | LiteLLM or provider adapters |
| Tools | MCP + CLI |
| Data | SQLite + FTS5 |
| Optional semantic search | LanceDB |
| Validation | Pydantic |
| Parsing | Docling + Trafilatura |
| Research | Exa / web / browser |
| Browser automation | Playwright |
| Publishing | Astro + Starlight |
| Manuscripts | MDX |
| Interactive components | React |
| Charts | Vega-Lite, Plotly, D3 |
| Diagrams | Mermaid, Graphviz, SVG |
| Math | KaTeX |
| Environments | uv / pnpm |
| Versioning | Git |
| Deployment | Local, Docker later |

Not all dependencies are required initially.

### 3. Agent execution

| Approach | Benefit | Drawback |
| --- | --- | --- |
| Existing CLI agents | Fast prototype, powerful tools | Less control |
| Agent SDKs | Programmable, extensible, observable | More engineering |
| Custom loop | Complete control | Reinvents functionality |

Start with CLI harnesses. Candidates: [Codex](https://github.com/openai/codex), [Claude Code](https://github.com/anthropics/claude-code), [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/), [LangGraph](https://github.com/langchain-ai/langgraph).

Common adapter interface:

```py
class AgentAdapter:
    async def run(
        self, model, instructions, workspace, tools, budget
    ) -> AgentResult:
        ...
```

Adapters: [codex.py](http://codex.py), claude\_[code.py](http://code.py), openai\_[agents.py](http://agents.py), custom\_[agent.py](http://agent.py). Controller launches, observes, limits and retrieves results without depending on internal implementation.

### 4. Orchestration

Deterministic sequence: inquiry → approval → research → validation → synthesis → validation → creation → build and test. Revise if validation fails. Handle lifecycle, tool permissions, retries, checkpoints, research requests and resource limits. Python state machine + SQLite is enough initially.

### 5. Workspace

```txt
curiosity/
├── engine/
│   ├── orchestrator.py
│   ├── adapters/
│   ├── schemas/
│   ├── tools/
│   └── validators/
├── playbooks/
│   ├── inquiry.md
│   ├── research.md
│   ├── synthesis.md
│   └── creation.md
├── publisher/
│   ├── templates/
│   ├── components/
│   └── styles/
└── projects/
    └── mechanical-watches/
        ├── project.yaml
        ├── workspace.db
        ├── 00-inquiry/
        ├── 01-research/
        ├── 02-synthesis/
        ├── 03-production/
        ├── logs/
        └── dist/
```

SQLite for knowledge/tasks/metadata; Markdown for notes/explanations/instructions; JSON for specs/manifests; MDX for manuscripts; filesystem for sources/assets/code; Git for revisions. Avoid a vector database until full-text search proves inadequate.

### 6. Standard tools

- Research: search\_web, fetch\_document, parse\_document, register\_source, store\_finding, add\_research\_question.
- Knowledge: search\_findings, retrieve\_source, create\_concept, link\_concepts, store\_explanation, request\_research.
- Production: create\_chapter, generate\_image, render\_chart, render\_diagram, create\_interactive, build\_website, test\_website.
- Project: read\_directive, list\_artifacts, update\_progress, create\_checkpoint, complete\_phase.

Python functions exposed through CLI, MCP or SDK. Illustrative commands:

```bash
curiosity search "mechanical escapement history"
curiosity source add ./documents/watchmaking.pdf
curiosity findings query --topic escapement
curiosity concept link mainspring gear-train
curiosity research request ./gap.json
curiosity build
```

### 7. Playbooks

First-class software components containing purpose, methodology, tools, storage conventions, required artifacts, editorial principles and completion criteria. Separate question-formation and directive schema, research investigation/extraction, synthesis depth/chapter plan, creation writing/visual/component guidance. Quality will depend heavily on experimentation with these.

### 8. Publishing

[Astro](https://astro.build/) + [Starlight](https://starlight.astro.build/), customized to feel like a book rather than documentation. Mostly static HTML with JS for interactive islands.

Components: Figure, Diagram, Quote, Chart, Aside, Timeline, Comparison, Equation, WorkedExample, InteractiveDemo, CodeExample, GlossaryTerm, SourceRef, ChapterSummary.

Chat example: gear-ratio interactive with 12-tooth input gear at 60 RPM and adjustable ratio 1–2.5. Output speed = 60/ratio RPM; ideal torque multiplier = ratio. Diagram was schematic, not an engineering-accurate tooth profile.

### 9. Future interface

A local dashboard with library, inquiry, research, synthesis, production and activity; inspect sources, status, model selection, revision requests and preview. Chat mockup had illustrative progress and counts. Do not build it first.

### 10. Development sequence

1. Manual prototype: workspace, four playbooks, schemas; four manually launched sessions.
2. CLI application: initialization, adapters, transitions, checkpoints and validation.
3. Research/knowledge tools: SQLite, ingestion, search and relationships.
4. Publishing: Astro, components, asset tools and tests.
5. Autonomous refinement: requests, quality checks and bounded retries.
6. UI: FastAPI + React when the workflow is reliable.

### 11. Illustrative CLI and configuration

```bash
curiosity new "How do mechanical watches work?"
curiosity inquiry
curiosity run
curiosity inspect
curiosity resume
curiosity preview
```

```yaml
models:
  inquiry:
    adapter: openai_agents
    model: conversational-model
  research:
    adapter: codex
    model: research-model
  synthesis:
    adapter: claude_code
    model: reasoning-model
  creation:
    adapter: codex
    model: coding-model
execution:
  require_directive_approval: true
  checkpointing: true
  max_research_revisions: 3
  sandbox_execution: true
```

Model names are placeholders; compare actual performance.

### 12. Resource management and safety

Track tokens, calls, research requests, generated assets, execution time and actual expenses when exposed. Illustrative budget split: inquiry 5%, research 30%, synthesis 30%, creation 35% (not an actual cost estimate). Isolate generated code, restrict filesystem/network, enforce timeouts and keep credentials outside sandboxes.

### 13. Minimum viable stack

Python + uv; existing CLI agents; SQLite; Markdown + JSON; Exa and extraction; Astro + MDX + React; Git. No custom frontend, cloud infrastructure, vector database or complicated orchestration initially.

**Unresolved:** Best harness/model combinations, autonomy limits, evaluation of explanatory depth. Local execution/cloud APIs assumed, not benchmarked. Start by building the reusable workspace, four playbooks, schemas and publishing template and manually validate one book.
