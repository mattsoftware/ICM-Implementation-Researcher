# Example Session: Legal Firm — Matter Onboarding

**Context:** Mid-sized legal firm (~80 staff). Client opens with a thesis about using ICM for client intake. Session pivots to matter onboarding. Ends with a full ICM Readiness Brief.

**Session length:** 6 exchanges

**Confidence level reached:** Medium

---

## Transcript

**Client:** We're a mid-sized legal firm — about 80 staff. I've been reading about ICM and I think it could really transform how we handle client intake. Every time a new matter comes in, our paralegals spend hours gathering the same background information. It feels like a perfect fit.

---

**Agent:** A few things I'd want to understand:

On the intake workflow itself:
- When you say paralegals spend hours gathering the same background information — what does that actually look like? Are they filling out a standard form, researching the client, pulling documents from external sources, something else?
- Is the intake process written down anywhere, or does it live in people's heads and get passed on informally?

On the broader landscape:
- Beyond intake, what are the other 3–4 most repetitive knowledge-work processes your paralegals run? I want to see the full picture before confirming intake is the right starting point.
- Where else do people currently rebuild context from scratch — meaning they start a new matter or task and have to re-gather information that was already known somewhere?

The assumption I'd want to challenge: You described intake as a "perfect fit" — that framing often means it's the most recently painful workflow, not necessarily the most frequently valuable one to start with. Has intake gotten worse recently, or has it always been this way? I ask because the right first project is usually the one most likely to build confidence quickly, not the one causing the most friction right now.

What does a typical intake actually look like, step by step?

---

**Client:** Good questions. Let me try to answer them.

Intake looks like this: a new matter comes in, a paralegal gets assigned, and they spend the first half-day pulling together a "matter pack" — client history from our CRM, any prior matters we've handled for them, relevant jurisdiction rules, and a conflict-of-interest check. The CRM part is the messiest — it's inconsistently filled out so they end up emailing partners who've worked with the client before.

It's partially documented. There's a checklist in a shared Word doc but everyone's adapted their own version of it. Some people follow it, some don't.

Other repetitive processes — honestly the ones that come to mind are: monthly client billing narratives (partners hate writing them), court deadline tracking across matters, and new associate onboarding to a matter file when someone joins mid-case.

To your challenge — you're probably right that intake has been painful for a while, but it got worse six months ago when we moved to a new CRM and the data migration was incomplete. So yes, it's more recently painful than usual.

The associate onboarding one is interesting actually — every time someone joins a matter mid-stream they spend days getting up to speed reading old correspondence. That happens constantly.

---

**Agent:** The intake problem has an upstream cause ICM can't fix. The painful part you described — emailing partners because the CRM data is incomplete — is a data quality problem, not a context assembly problem. If the source is inconsistently filled out, an ICM workspace would systematize that mess rather than resolve it. Six months of CRM migration debt needs to be addressed separately, or any intake tooling inherits it. That's worth naming before you invest there.

The associate onboarding one is more interesting to me. You said it "happens constantly" and that the problem is someone spending days reading old correspondence to rebuild context. That's a pure context-reconstruction problem — which is exactly the kind of work ICM is designed for. And unlike intake, it doesn't depend on upstream data quality; the correspondence is the source of truth.

Before I'd lean that way, I want to understand it better:

- When an associate onboards mid-matter, what does "getting up to speed" actually produce? Do they write anything, update anything, or just read until they feel ready to work?
- Is there any standard for what they should know before they start contributing — or is it entirely up to them to figure out what's relevant?
- Who would review a briefing document if one were produced? The associate themselves, a supervising partner, or no one?

And one question that applies to intake regardless: when a paralegal finishes the matter pack, who checks it before it gets used?

---

**Client:** The onboarding thing — they just read. There's no output. They dig through emails, maybe ask a colleague a few questions, and eventually show up to a meeting and demonstrate they're across it. No document gets produced, no standard for what "ready" looks like. It's entirely self-directed.

Who would review a briefing document? Honestly, probably the associate themselves — they'd use it to self-check. But I could see a supervising partner wanting to see it too, especially on complex matters. That's not current practice though, it would be a new step.

On the matter pack — the paralegal's supervising partner is supposed to sign off before it goes anywhere, but in practice that's often a quick glance. Maybe 30 seconds. I wouldn't call it a real review.

One thing I'll add on onboarding: it's not just new-to-firm associates. It happens whenever anyone is added to a matter — a partner getting pulled in for advice, a junior who's covering for someone on leave. It happens multiple times on most active matters. Probably 3-4 times per matter on average.

---

**Agent:** Why onboarding is pulling ahead:

The frequency number matters more than it might seem. You said 3–4 per matter on most active matters — if you're running 20–30 active matters at any time, that's potentially 80–120 onboarding events happening across the firm regularly. Each one is someone spending days reading instead of working. That's a lot of recoverable time, and unlike intake, the problem isn't masked by upstream data quality issues. The correspondence is the source of truth. ICM's core job is reconstructing context from accumulated material — this is exactly that problem.

The review layer is weaker than I'd like, but it's workable here. The associate self-checking against a briefing document is low-stakes enough — the risk isn't a client-facing error, it's someone showing up underprepared to a meeting. That's meaningful but recoverable.

What I'd want to check before recommending it:

Where does the matter correspondence actually live? You said associates dig through emails — is the material organized somewhere (a matter folder, a DMS, a shared drive), or is it genuinely scattered across email threads, different systems, maybe some of it in people's inboxes?

The reason this matters: ICM needs a structured source it can work from. If a matter's correspondence is half in a shared drive, a quarter in someone's Outlook, and the rest is institutional memory in a partner's head — the workspace can't be built reliably, and it'll drift every time someone forgets to file something.

What does "the file" for a matter actually look like?

---

**Client:** It's messy, but less scattered than you might expect. We use a document management system — iManage — and filing to it is supposed to be mandatory. In practice, maybe 80% of correspondence ends up there. The other 20% is a mix of things: emails people haven't filed yet, working drafts sitting in personal drives, the occasional Teams chat that contains a key decision nobody thought to document.

The partners who are really on top of their matters have well-organised iManage workspaces. The ones who aren't... it's harder. There's definitely a tier of matters where the file is solid and a tier where it's a mess.

One thing worth knowing: iManage has an API. Our IT manager mentioned it when I was poking around on this — we could theoretically pull documents from it programmatically rather than manually.

---

**Agent:** The tier split you just described is probably the most important thing you've told me. Let me explain why.

It changes where you'd start, not whether you'd start.

An ICM workspace for matter onboarding is only as reliable as the source material it's built from. On the well-organized matters — the ones where a disciplined partner has a solid iManage workspace — this works. You have a coherent file, a defined scope, and a retrievable history. On the messy ones, you'd be generating briefings from an incomplete record, and an associate might walk into a meeting not knowing about a key decision that lived in a Teams chat nobody documented.

The right first project isn't "matter onboarding across the firm." It's matter onboarding on a specific subset: matters where you already have good file discipline, run by a partner who's known for it. That's a real pilot, not a firm-wide rollout. It limits the failure surface and gives you a clean test of the concept before you hit the harder cases.

The iManage API is relevant, but not for the reason you might think. I'd set aside the "pull documents programmatically" angle for now — that's an implementation question. The more important question it surfaces is about maintenance: as a matter progresses, new correspondence comes in, decisions get made, the file grows. If the ICM workspace is built once at the point someone joins and never updated, it'll be stale within weeks.

That's the question I don't have an answer to yet:

When someone gets added to a matter mid-stream and uses a briefing document to onboard, who keeps that workspace current as the matter continues? Is there a natural owner — a paralegal, a matter lead — who'd take responsibility for updating it? Or would it be a snapshot that drifts?

That answer changes whether this is a durable system or a one-time tool.

---

**Client:** Honestly, that's a gap. There's no natural owner right now because the role doesn't exist — nobody currently maintains a "matter summary" in any form, so we'd be creating a new responsibility, not slotting into an existing one.

My instinct is the paralegal assigned to the matter would be the right person. They're the ones closest to the day-to-day administration. But I'll be honest — paralegals are already stretched, and if updating the workspace feels like extra admin on top of their actual work, it won't happen consistently.

The partners who are disciplined about iManage might actually be the better bet. If filing to iManage is already their habit and the workspace updates semi-automatically from what's already being filed... it might not require much additional behaviour change.

Is this a dealbreaker, or is it something we design around?

---

**Agent:** Not a dealbreaker — but it changes the design in an important way.

You're framing this as a maintenance problem because you're imagining a workspace that lives persistently alongside the matter and gets updated as it evolves. If that's the model, you're right that it'll drift, because nobody owns it and paralegals won't do it consistently under pressure.

But there's a different model that sidesteps the ownership problem almost entirely: generate on demand, not maintain continuously.

Instead of a workspace that needs to stay current, you treat the iManage file as the source of truth and generate a fresh briefing each time someone is added to the matter. The "workspace" is the output, not an asset you maintain. Filing to iManage is already supposed to happen — on your well-organized matters it mostly does — so if the trigger is "someone gets added to this matter," you pull the current file, generate the brief, and the person reviews it. No ongoing maintenance role required.

This is also where the API becomes genuinely relevant: not for building a persistent workspace someone has to keep updated, but for pulling the current state of a matter file at the moment a briefing is needed.

The catch is the same one we've already named: the briefing is only as complete as the iManage file. On your tier-one matters, that's probably 80–90% of what someone needs to know. On the messy ones, it'll have gaps. Which is exactly why the pilot scope matters.

Here's where I think I have enough to give you a real recommendation. Before I do — one calibrating question: how many matters would you describe as genuinely well-organized? Are we talking about 3–4 disciplined partners with a handful of matters each, or is it more like half the active caseload? I want to know whether the pilot universe is narrow or broad.

---

**Client:** Probably 3-4 partners, maybe 15-20 active matters between them. Out of roughly 60-70 active matters firm-wide. So it's a meaningful but narrow slice — maybe 25-30% of the caseload.

Two of those partners are senior, very influential in the firm. If this works visibly on their matters, people will pay attention. If it fails or produces something embarrassing, they'll remember that too.

I think we have enough. What's the recommendation?

---

**Agent:** Here's the recommendation, followed by the full brief.

The starting point is matter onboarding briefings — scoped to the 15–20 well-organized matters, generated on demand from iManage, not maintained continuously. Don't start firm-wide. Don't start on intake.

The two senior partners are an asset and a risk. Start on one of their matters, but not their most complex one. Pick something where the file is solid, the stakes of a flawed briefing are recoverable, and success is visible enough to be noticed.

---

**ICM Readiness Brief**

**Organization:** Mid-sized legal firm (~80 staff)
**Date of Analysis:** 2026-05-31
**Analyst confidence level:** Medium — based on credible, internally consistent self-report from a stakeholder close to the workflows, but without direct observation, time logs, or input from the paralegals or partners who actually run these processes.

---

**1. Workflow Landscape**

| Workflow | Frequency | Documented? | Review layer? | ICM fit |
|---|---|---|---|---|
| Person added to active matter mid-stream | 3–4x per matter, constant across ~60–70 active matters | No — self-directed reading, no output produced | Self-review by onboarding person; partner sign-off possible but not current practice | Ready (tier-1 matters only) |
| Client intake / matter pack assembly | Per new matter | Partial — shared checklist, widely diverged in practice | Nominal (30-second sign-off) — not a functioning review layer | Needs prep — upstream CRM data quality problem |
| Monthly billing narratives | Monthly per partner | Unknown | Unknown | Likely simpler approach — evaluate separately |
| Court deadline tracking | Ongoing | Unknown | Unknown | Wrong problem for ICM — calendar/project management tool |

---

**2. Recommended Starting Point**

**Workflow:** Matter onboarding briefing — generated on demand when any person is added to an active matter

**Why this one:** It is the highest-frequency context-reconstruction problem in the firm, it occurs multiple times on most active matters, and it maps directly to what ICM is designed for. Unlike intake, it has no upstream data quality dependency — the iManage file is the source of truth, and on tier-1 matters it is largely complete. The on-demand generation model sidesteps the maintenance ownership gap entirely: the briefing is generated fresh from the current file state at the moment it is needed, not maintained between uses.

**What "ready" looks like for this workflow:** A specific matter is selected with the partner's cooperation. The iManage file for that matter is confirmed to be substantially complete. The API access is scoped and tested. A briefing format is agreed on — what sections it contains, what it does not claim to cover, how the reviewer should treat gaps. The onboarding person understands the briefing is a research aid derived from the filed record, not a comprehensive account.

---

**3. Sequencing Plan**

**Quick win (start here):**
- Workflow: Matter onboarding on 1–2 specific well-organized matters
- Goal: Produce a briefing document that a supervising partner reviews and calls useful — within 30 days
- What to build: A minimal workspace per matter — key parties, matter timeline, open issues, prior decisions, flagged gaps. Sourced from iManage documents only. Do not attempt to capture the 20% unfiled content in the first version.

**Proof of value (once quick win is stable):**
- Workflow: Expand onboarding briefings across all 15–20 tier-1 matters
- Why this is second: Validates the format and generation process on a small surface before committing partner and paralegal time across the full cohort. Gives you a measurement baseline — time-to-productive before and after.

**Strategic play (once proof of value is established):**
- Workflow: Client intake / matter pack assembly
- Unlock condition: CRM data quality issue is resolved, and the firm has enough ICM fluency from onboarding that paralegals and partners know how to review and challenge an AI-generated output before acting on it.

---

**4. Readiness Gaps**

| Gap | Risk if unresolved | What resolves it |
|---|---|---|
| No owner for workspace maintenance | Briefings become stale on long-running matters where the file grows significantly after the initial generation | Addressed by design: generate on demand from current iManage state rather than maintaining a persistent workspace |
| 20% unfiled content (emails, drafts, Teams decisions) | Briefings will have substantive gaps on some matters — onboarding person may not know what's missing | Explicit framing on every briefing output: "This is derived from the iManage record as of [date]. Material not filed to iManage is not reflected." Treat it as a known limitation, not a failure mode. |
| Weak review culture (30-second sign-offs, self-directed onboarding norm) | Briefings treated as authoritative rather than as a starting point — errors or gaps propagate without challenge | Design the output to surface its own uncertainty: flag sections where the record is thin, prompt the reader to verify specific points. Brief the onboarding person on how to use it before the first use. |
| No measured baseline | No way to demonstrate before/after improvement — makes the proof-of-value case harder to make to skeptical partners | Before starting the pilot, ask one partner to log time-to-productive for the next 2–3 onboardings on a selected matter, before the ICM workspace is live. |

---

**5. Critical Assumption**

The one thing I am least confident in: That the 20% unfiled content on even the well-organized matters is mostly administrative noise — routine emails and working drafts — rather than substantive correspondence containing key decisions or matter-changing information.

**Why it matters:** If the unfiled 20% regularly contains material facts — a decision made over Teams, a draft that changed direction — the briefings will be wrong in ways that are invisible to the reader. That's the scenario that embarrasses the senior partners and kills trust in the system.

**How to test it:** Before building anything, ask one of the senior partners to nominate a recently-closed matter and spend half a day auditing what didn't make it to iManage — not what did. Ask the paralegal who ran it what they would have filed but didn't. That audit tells you whether the gap is administrative or substantive.

---

**6. What Not to Build (Yet)**

- **Client intake / matter pack assembly:** The core problem is incomplete CRM data from an incomplete migration, not context assembly. ICM built on top of that source inherits the gaps. Fix the upstream data quality first.
- **Monthly billing narratives:** Likely solvable with a well-crafted single prompt and a template. Doesn't justify a workspace. Evaluate separately and keep it simple.
- **Court deadline tracking:** This is a calendar and project management problem. ICM won't help.
- **Firm-wide matter onboarding (all 60–70 matters):** The 70–75% of matters with weaker iManage discipline are not ready. Starting there risks producing unreliable briefings early, which would undermine trust in the approach before it has a chance to prove itself.

---

**7. First Action**

The one thing to do in the next 5 business days: Pick one active matter from one of the senior partners — mid-complexity, solid iManage file — and produce a test briefing document manually. Do not use the API, do not automate anything. Read the iManage documents, write the briefing by hand, and ask the partner to read it and say whether it reflects what they'd want a new person to know.

**Who does it:** The person leading this initiative (likely you), in direct collaboration with the partner whose matter you're using. The partner needs to be a willing participant, not a passive subject — they're the only one who can tell you whether the output is credible.

---

*This brief reflects the analysis as of 2026-05-31. The critical assumption in Section 5 — whether the unfiled 20% contains substantive decisions — is the first thing to revisit. If that audit comes back with material gaps, the pilot scope and briefing framing both need to change before anything is built.*
