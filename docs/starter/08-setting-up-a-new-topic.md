# 08 — Setting up a new topic

## Original user prompt

> How would we perform setup on a new topic?

## Response

Starting a new topic should be nearly frictionless. The system handles technical setup while the user concentrates on their curiosity.

### 1. Initialize a project

```bash
curiosity new "How does human memory work?"
```

The initialization script creates a self-contained workspace from a reusable template.

```txt
projects/human-memory/
├── project.json
├── inquiry/
│   └── directive.md
├── research/
│   ├── findings.db
│   ├── sources/
│   └── notes/
├── synthesis/
│   ├── concepts/
│   ├── explanations/
│   └── outline.md
└── website/
    ├── src/
    └── public/
```

Agent instructions, tools and publishing components are shared across projects.

### 2. Begin the inquiry session

The initialization script launches the Phase 0 agent. Example conversation:

- User: I've been wondering how human memory works.
- Agent: Are you primarily curious about how the brain physically stores information, why we remember and forget things, or how memory shapes our perception of reality?
- User: Mostly how physical changes in the brain can store something as abstract as an experience.
- Agent: That suggests an investigation connecting neuroscience, biological mechanisms and subjective experience. We could explore how neurons encode information, how memories form, how they're reconstructed and why they change over time.
- User: Exactly. I'd also like to understand why remembering something isn't like retrieving a computer file.

The agent continues until it can formulate a directive.

### 3. Generate and approve the project directive

**Example: The Architecture of Memory**

**Central question:** How does the brain transform physical changes in neural networks into stored and retrievable experiences?

**Supporting questions:**

- How do neurons encode information?
- What physically changes when a memory forms?
- How are memories consolidated?
- How does the brain reconstruct past experiences?
- Why do memories change or disappear?
- How does biological memory differ from digital storage?

**Desired understanding:** Develop a coherent mental model connecting cellular mechanisms, neural networks and the subjective experience of remembering.

**Audience:** Curious general reader without formal neuroscience training.

**Editorial direction:** Mechanistic explanations, intuitive analogies, historical experiments, annotated illustrations and interactive demonstrations.

**Exploration policy:** Follow relevant discoveries beyond the initial questions while maintaining focus on the central inquiry.

The user reviews, modifies and approves the directive. It governs all subsequent sessions.

### 4. Configure the project

Inherit global defaults and override only when necessary. The example configuration selected in the conversation was:

```json
{
  "depth": "deep",
  "book_size": "medium",
  "visual_richness": "rich",
  "interactive": true,
  "require_phase_approval": false
}
```

| Setting | Available presets |
| --- | --- |
| Research depth | Overview, deep exploration, comprehensive |
| Book size | Short (3–5 chapters), medium (6–10), extended (12+) |
| Visual richness | Minimal, moderate, rich |
| Interactive demonstrations | On or off |
| Approval between phases | Required or optional |

Model selection and resource budgets can also inherit global configuration. These presets are proposals, not fixed restrictions.

### 5. Launch the pipeline

```bash
curiosity run human-memory
```

After directive approval, independent agent sessions execute:

1. Research — investigate questions and populate the knowledge store.
2. Synthesis — develop understanding and plan the book.
3. Creation — compose, illustrate, build and test the website.

Agents share persistent artifacts rather than conversational history.

### 6. Read the finished book

```bash
curiosity preview human-memory
```

The book opens locally in the browser. Research, synthesized knowledge, manuscripts and assets remain available for revisions.

## Reusable versus topic-specific

| Reusable infrastructure | Generated per topic |
| --- | --- |
| Agent playbooks | Inquiry directive |
| Database schema | Research questions |
| Research tools | Sources and findings |
| Publishing template | Synthesized knowledge |
| Educational components | Chapter structure |
| Orchestration script | Prose and illustrations |
| Model configuration | Custom demonstrations |

## Ideal user experience

1. Express a curiosity.
2. Explore it through conversation.
3. Approve the resulting directive.
4. Launch the agents.
5. Read the book.

## Implementation status

For the initial prototype, use a simple directory-copying script and launch agents manually. The commands above describe an intended interface, not existing software. The example topic and configuration illustrate the workflow rather than establish mandatory defaults.

**The only substantial user effort should be deciding what they genuinely want to understand.**
