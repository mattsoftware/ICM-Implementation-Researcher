# ICM Overview

## What It Is

Interpreted Context Methodology (ICM) is a folder-based approach to AI workflow orchestration. Rather than using multi-agent frameworks, it uses filesystem structure — numbered folders, layered markdown files, and stage contracts — to guide a single agent through sequential work.

Created by Jake Van Clief. Repository: https://github.com/RinDig/Interpreted-Context-Methdology

Research paper (interpretable context methodology): https://arxiv.org/abs/2603.16021 — consult if deeper theoretical grounding is needed.

Core idea: "Folder structure as agent architecture."

---

## The Five Principles

1. **Single responsibility** — Each stage handles one discrete task
2. **Text-based communication** — Stages exchange information via markdown files; everything is human-readable
3. **Layered context loading** — The agent accesses only what's necessary at each step (typically 2,000–8,000 tokens vs. 30,000–50,000 in monolithic approaches)
4. **Editable outputs** — Every stage produces files a human can review and modify before the next stage runs
5. **Factory configuration** — System preferences set once; each run uses the same setup

---

## Context Layer Model

| Layer | File | Purpose | Size |
|-------|------|---------|------|
| 0 | CLAUDE.md | System orientation | ~800 tokens |
| 1 | CONTEXT.md | Task routing | ~300 tokens |
| 2 | Stage CONTEXT.md | Stage instructions | 200–500 tokens |
| 3 | Reference material | Domain knowledge, conventions | Variable |
| 4 | Working artifacts | Previous outputs, current run data | Variable |

---

## Workspace Structure

```
workspace/
  CONTEXT.md
  stages/
    01-research/
      CONTEXT.md
    02-draft/
      CONTEXT.md
    03-review/
      CONTEXT.md
  _config/
    voice.md
    criteria.md
  shared/
  skills/
```

Numbered folders encode execution sequence. Output from stage N feeds into stage N+1.

---

## ICM-Ready Workflow Characteristics

A workflow is a good ICM candidate when it has ALL of the following:

- **Sequential stages** — Work proceeds in discrete steps, not in parallel or iteratively
- **Repeatable structure** — The same types of inputs produce the same types of outputs, reliably
- **Human review checkpoints** — A person reads and approves output before it advances
- **Sufficient frequency** — Runs often enough to justify maintaining the workspace (rough threshold: 10+ times per month)
- **Documentable process** — The steps can be written down; knowledge isn't purely tacit

---

## ICM is Unsuitable When

- **Real-time information required** — The workflow needs live data that can't live in a folder
- **Dynamic branching** — The path changes unpredictably mid-workflow based on outputs
- **High concurrency** — Multiple agents need to work in parallel with fast message-passing
- **Low frequency** — Runs rarely enough that the workspace maintenance cost exceeds the time savings
- **No review culture** — Outputs go directly to use without human check

---

## Known High-Value ICM Applications

- Content production pipelines (blog, newsletter, reports)
- Research and analysis workflows
- Proposal and document drafting
- Training and onboarding material development
- Competitive intelligence synthesis
- Recurring reporting (weekly/monthly structured outputs)

---

## Key Advantage Over Alternatives

| Approach | Best For | Limitation |
|----------|---------|------------|
| Single prompt | One-off tasks, low complexity | No stage structure, no human checkpoints |
| ICM | Sequential, repeatable, reviewable workflows | Doesn't handle real-time or dynamic branching |
| Multi-agent framework | Parallel agents, dynamic routing, concurrency | Complex to build and debug; overkill for most workflows |

ICM sits in the middle: more structured than a single prompt, less complex than a real multi-agent system. That middle ground is where most organizational knowledge work actually lives.
