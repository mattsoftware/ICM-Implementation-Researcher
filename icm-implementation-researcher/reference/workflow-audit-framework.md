# Workflow Audit Framework

Use this framework to evaluate any workflow for ICM fit. Score each dimension, then use the total to guide the recommendation.

---

## Diagnostic Questions (Ask These First)

Before scoring, gather raw information:

1. Describe the workflow step-by-step as it actually happens today — not as it should happen.
2. How often does this workflow run? (Times per week/month)
3. Who does this work? One person, a team, rotates?
4. Is this process written down anywhere? Where?
5. What does a "good" output look like? Could you show me an example?
6. What does a "bad" output look like? What goes wrong?
7. Where does the most time go in this process?
8. Who reviews the output before it gets used? What does that review look like?
9. Is anyone already using AI for any part of this? How?
10. What would have to be true for this to be the wrong place to start?

---

## Scoring Rubric

Score each dimension 1–3. Total score out of 21 indicates ICM readiness.

### 1. Frequency
How often does this workflow run in practice (not in theory)?

| Score | Criteria |
|-------|---------|
| 3 | Multiple times per week |
| 2 | Weekly to a few times per month |
| 1 | Monthly or less |

### 2. Documentation
Is the process currently written down in a way the team uses?

| Score | Criteria |
|-------|---------|
| 3 | Explicit written process, actively maintained |
| 2 | Informal notes or tribal knowledge that could be written down |
| 1 | Entirely in people's heads, inconsistent across the team |

### 3. Sequential Structure
Does the workflow proceed through clear, discrete stages?

| Score | Criteria |
|-------|---------|
| 3 | Clear stages with defined handoffs between them |
| 2 | Roughly sequential but stages blur or overlap |
| 1 | Iterative, dynamic, or highly judgment-dependent throughout |

### 4. Review Culture
Is there a human review step before the output gets used?

| Score | Criteria |
|-------|---------|
| 3 | Formal review step exists; outputs are regularly revised |
| 2 | Informal review; someone usually looks at it |
| 1 | Output goes straight to use; no review norm |

### 5. Context Intensity
How much context does a person need to do this well?

| Score | Criteria |
|-------|---------|
| 3 | Requires gathering and synthesizing significant background before producing output |
| 2 | Some context required but mostly procedural |
| 1 | Minimal context; mostly mechanical execution |

### 6. Output Consistency
Does the same process reliably produce the same type of output?

| Score | Criteria |
|-------|---------|
| 3 | Output format and type are consistent run to run |
| 2 | Mostly consistent with some variation |
| 1 | Highly variable; output depends heavily on unpredictable inputs |

### 7. File Discipline
Does the team work with files and folders in a structured way?

| Score | Criteria |
|-------|---------|
| 3 | Version control, organized file structure, document culture |
| 2 | Some file organization; mixed habits |
| 1 | Primarily chat/email; documents are an afterthought |

---

## Interpreting the Score

| Total | Interpretation |
|-------|---------------|
| 18–21 | **Strong ICM candidate.** Proceed with workspace design. |
| 13–17 | **Conditional candidate.** Address the low-scoring dimensions before building. |
| 8–12 | **Weak candidate.** One or more fundamentals are missing. Fix upstream first. |
| 7 or below | **Not ICM-ready.** The problem is process definition, not AI tooling. |

---

## Quick-Veto Conditions

Any single one of these makes ICM the wrong tool regardless of total score:

- No one will review the output before it gets used
- The workflow runs fewer than 4 times per month
- The process is genuinely different every time it runs
- The team has no version control and no file organization habit
- Real-time information is required that can't be captured in a reference folder

---

## Readiness Gap Analysis

When a workflow scores 13–17, use this to identify what needs to change:

| Dimension scoring 1 | What's needed first |
|--------------------|-------------------|
| Documentation | Write the process before building the workspace |
| Review Culture | Design the review step explicitly; make it the default, not optional |
| File Discipline | Establish folder and naming conventions; run a pilot with a simpler workflow first |
| Frequency | Consider whether a lighter-weight approach makes more sense |
| Sequential Structure | Map the stages on paper first; confirm the boundaries are real |
