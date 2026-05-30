# Source Credibility

How to weigh different types of evidence when evaluating whether a workflow is right for ICM. Not all information about a process is equally reliable.

---

## The Hierarchy

Weight sources in this order. When sources conflict, the higher-ranked source wins unless you have strong reason to discount it.

### Tier 1: Direct Observation
*Strongest evidence*

- You have watched the workflow execute in real time
- You have access to actual outputs (before and after examples)
- You have time-tracking data or task logs showing how long it takes
- You have error logs, revision histories, or quality metrics

**Use when:** You can see the process, not just hear about it.
**Flag when:** Nobody has shown you a real example of the output.

---

### Tier 2: Documented Process + Measurable Outputs
*Strong evidence*

- A written SOP or process document that the team actually uses
- Metrics: output count per period, time per run, defect/rework rate
- CRM records, project management data, or ticket counts that show how often the process runs

**Use when:** You have records, not just recollections.
**Flag when:** The documentation exists but hasn't been updated in 6+ months.

---

### Tier 3: Self-Report From the Person Who Does the Work
*Useful, but verify*

- The person who runs this workflow every week tells you how it works, how long it takes, and where it breaks
- They can show you an example from memory even if they can't pull it up immediately

**Trust indicators:** Specific detail, knowledge of failure modes, can describe the bad version not just the good version.
**Discount when:** Person describes the aspirational version, uses language like "we're supposed to" or "the goal is to."

---

### Tier 4: Self-Report From a Manager or Stakeholder
*Context, not ground truth*

- A manager or executive describes what the team does
- A project owner explains the workflow they oversee

**Trust indicators:** They've done the work themselves at some point, they reference specific examples, they can describe what goes wrong.
**Discount when:** Description is abstract ("the team handles X"), can't describe the failure mode, has obvious motivation to make the process sound more structured than it is.

---

### Tier 5: Adjacent Description
*Weak evidence*

- Someone describes a workflow they're adjacent to but don't directly run
- A stakeholder describes what they receive from a process without knowing how it's produced
- "I think the marketing team does something like X"

**Use only for:** Generating hypotheses to verify with Tier 1–3 sources.
**Never use for:** Making a recommendation.

---

### Tier 6: Assumed From Role or Industry Pattern
*Starting hypothesis only*

- "Sales teams usually do X"
- "This role typically handles Y"
- "In our industry, Z is common"

**Use for:** Knowing what questions to ask.
**Never use for:** Confirming a workflow exists or is suitable for ICM.

---

## Special Cases

### Vendor Case Studies
Treat as Tier 6 minus. Vendor case studies are selected for positive outcomes and optimized for persuasion. They tell you a workflow *can* work, not that it *will* work in your context. Never use them to justify an ICM investment without independent evidence.

**The right use:** They describe what a successful implementation looks like. Use them to understand what "good" could look like, then verify whether your situation matches the conditions in the case study.

### "We've been meaning to document this"
A statement that the process should be documented but isn't is a flag, not evidence. It signals that the process exists and someone recognizes it should be captured — but until it's actually written down, it can't support an ICM workspace reliably.

**Response:** Treat the documentation step as a prerequisite. The ICM workspace shouldn't be built on a process that isn't yet defined.

### "Everyone says this is a problem"
Consensus that something is painful is evidence of pain, not evidence of ICM fit. Many important bottlenecks aren't solved by structuring the context layer — they're solved by clearer ownership, better tooling, or process redesign. Pain is a signal to investigate, not a recommendation.

---

## How to Use This in Practice

When evaluating any workflow recommendation, ask:

1. What tier of evidence supports this assessment?
2. Is there a higher-tier source available that we haven't consulted?
3. Where could the current evidence be misleading?
4. What would we need to see to upgrade this from hypothesis to recommendation?

A recommendation based on Tier 3 evidence should be labeled as a hypothesis to validate, not a finding. A recommendation based on Tier 1 evidence can be presented with more confidence.

When you can't get to Tier 1 or 2, say so explicitly. "Based on what the team lead described, this looks like a strong candidate — but I'd want to see one real example of the output and verify the frequency claim before treating this as a confirmed recommendation."
