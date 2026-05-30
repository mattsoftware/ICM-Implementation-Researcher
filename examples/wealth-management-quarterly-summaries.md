# Example Session: Wealth Management Firm — Quarterly Client Review Summaries

**Context:** Boutique wealth management firm (~45 advisors, three offices). Client opens with a thesis about using ICM to standardize quarterly client review summary preparation. Session surfaces a three-way problem split (senior extraction bottleneck, junior synthesis gap, advisor retirement knowledge transfer), a disconnected two-stakeholder situation, and an encodability risk in the founding partner's framework. Ends with a full ICM Readiness Brief.

**Session length:** 6 exchanges

**Confidence level reached:** Medium

---

## Transcript

**Client:** We're a boutique wealth management firm — about 45 advisors across three offices. We spend a significant amount of time preparing investment research summaries before quarterly client review meetings. Every advisor pulls from the same market data and fund reports, but each writes their own version from scratch. There's no consistency, the quality varies wildly, and junior advisors especially struggle. I think ICM could give us a standardized research workflow and cut that prep time significantly.

---

**Agent:** Your thesis is plausible, but I want to pressure-test the framing before pointing anywhere. "No consistency" and "variable quality" are describing symptoms — I'm not sure yet whether they have the same root cause, and the answer changes the recommendation significantly.

A few questions, in priority order:

1. What does the actual workflow look like today, step by step?
Not the ideal version — what does a mid-level advisor actually do from the moment they sit down to prepare for a quarterly review to the moment they hand something to a client? Where does the time go?

2. How many of these does each advisor produce per quarter, and how long does each take?
"Significant time" tells me there's pain — it doesn't tell me whether ICM overhead is justified. I need a rough number: hours per summary, summaries per advisor per quarter.

3. When you say "variable quality" — is that variable format and structure, or variable analytical judgment?
This is the split I want to understand before recommending anything. Inconsistent formatting is a template problem. Inconsistent analysis is a knowledge and training problem. ICM can help with the first; it has a much harder time with the second.

4. Who reviews these summaries before a client sees them?
Is there a senior advisor sign-off? A compliance review? Or does each advisor's output go directly to their client book?

The junior advisor struggle you mentioned is worth flagging too — is that a data literacy problem, a writing problem, or a judgment problem? Because if it's judgment, standardizing the workflow won't fix it.

---

**Client:** Fair questions. Let me work through them.

Workflow today: An advisor gets a calendar reminder two weeks before a client's quarterly meeting. They open up our research platform (Morningstar), pull the client's current portfolio, download fund factsheets, then write a 2–4 page summary in Word. They're looking at performance vs. benchmark, any fund manager changes, and making a rough "continue / review / replace" call on each holding. The last step is emailing it to the client as a PDF attachment, usually the night before the meeting. There's no shared template — everyone's developed their own over years.

Volume and time: Most advisors handle 80–120 client relationships. Quarterly reviews are staggered so they don't all hit at once, but a busy advisor might do 10–15 of these in a week during peak period. Each one takes 45 minutes to 2 hours depending on portfolio complexity. So a busy advisor is spending roughly 10–20 hours on these per quarter.

Variable quality: Honestly, both. The format varies — some advisors use tables, some use prose, some just write a few paragraphs with no structure. But the analytical judgment also varies. Junior advisors especially tend to just restate what Morningstar says without drawing a conclusion. Senior advisors make a clear recommendation; juniors hedge everything.

Review layer: No formal sign-off. Compliance doesn't review these — they're categorized as "client communications" but they go out under each advisor's own book. A senior advisor might glance at a junior's work if they're mentoring them, but that's informal and inconsistent.

The junior struggle is mostly judgment, if I'm honest. They know how to pull the data. They just don't know what to say about it.

---

**Agent:** There are two separate problems in what you've described, and I want to name that clearly before going further — because they have different solutions and conflating them will lead to the wrong recommendation.

**Problem 1: Efficiency.** 45 advisors × 10–20 hours per quarter = somewhere between 450 and 900 hours of organizational time on these summaries every quarter. That's a real number and ICM can probably help with it.

**Problem 2: Judgment quality.** Junior advisors don't know what to say about the data. They restate Morningstar instead of drawing conclusions. That's not a workflow problem — it's a knowledge problem. Standardizing the format won't fix it. You'll get more consistent hedging, not better analysis.

The issue is that your thesis assumes both problems have the same solution. I'm not sure they do.

---

The bigger structural concern is the review layer. ICM's central advantage is producing human-reviewable outputs at each stage — which only matters if someone reviews them. Right now, a junior advisor's summary goes directly to a client under that advisor's name with no formal check. That means any ICM-assisted output has the same gap: if the context workspace produces a weak "continue/review/replace" call, or the advisor just accepts what the system scaffolded without engaging with it, the client still gets a low-quality document.

Before recommending anything, I'd want to understand three things:

1. Is there any documented version of "what good looks like"?
Does anyone have a model summary — even one senior advisor's template they'd be willing to share? An investment policy statement with explicit criteria for when a holding gets flagged? If there's nothing written down anywhere, you need to build that before you can build ICM. The methodology has to exist before it can be encoded.

2. If you built a review layer, who would own it?
Could you realistically require senior advisor sign-off on junior outputs before they go to clients? Even asynchronously? If yes, that changes what ICM can do substantially — you now have a reviewable pipeline. If no (too slow, no capacity, advisors won't accept it), that constraint shapes everything.

3. What format does the Morningstar data actually come out in?
Are advisors downloading structured exports they paste into Word, or are they working from PDF factsheets they read and manually summarize? The answer changes how feasible it is to feed that data into an ICM context workspace.

The efficiency problem is solvable. The judgment problem is harder, and I'd want to know whether you're trying to solve both — or whether cutting time is the primary goal and quality improvement is a secondary hope.

---

**Client:** You've named something we've been dancing around internally. Let me answer your three questions.

Model of "what good looks like": Yes, actually. Our founding partner, David, has been doing these for 22 years and his summaries are what everyone informally tries to match. He uses a consistent structure — portfolio snapshot, performance context, holding-by-holding commentary with an explicit flag (green/amber/red), and a one-paragraph "what I'm watching" forward note. Several advisors have asked him for copies and adapted them. It's not formally documented anywhere, but it exists and it's respected.

Review layer feasibility: Complicated. David reviews informally for two advisors he mentors directly. But a formal sign-off requirement for all junior advisors would be a significant culture change — advisors here run their books independently and there'd be real resistance to mandatory review. That said, our compliance team has been pushing for more oversight of client communications for about a year and hasn't gotten traction. If we could position a review layer as a compliance requirement rather than a quality gate, there might be a path.

Morningstar format: Mixed. The portfolio performance data comes out as a structured export that advisors paste or retype into Word — it's messy but it's structured. The fund factsheets are PDFs. Advisors read them and manually pull numbers. The factsheets are the slow part.

And to your closing question: if I'm honest, cutting time is the primary goal. Quality improvement is real, but the partners who approved this conversation care about the hours. If I come back and say "this will improve junior advisor judgment," they'll shrug. If I say "this cuts quarterly prep by 40%," they'll fund it.

---

**Agent:** Good. That changes the picture substantially — in one direction and one direction that should give you pause.

The ICM case just got significantly stronger. David's framework isn't missing — it exists, it's respected, and people are already trying to copy it. That's the hardest part of building an ICM context workspace, and you already have it. You don't need to invent the methodology; you need to formalize it. Green/amber/red criteria, what goes in each section, what "what I'm watching" should address. Once that's written down, it becomes the context. The compliance angle for a review layer is real — I'd pursue that framing seriously.

But I want to challenge the 40% number before you take it to partners. You don't have it yet — it's an aspiration. And whether it's achievable depends on something you haven't told me: where does the time actually go inside those 45 minutes to 2 hours?

You said the factsheets are the slow part — advisors read PDFs and manually pull numbers. That's a data extraction problem. ICM is a synthesis and structuring tool. If most of those 2 hours on a complex portfolio is reading factsheets and finding numbers, ICM addresses the writing layer but leaves the bottleneck untouched. The efficiency case lands differently depending on that split.

So: roughly what fraction of prep time is data extraction (reading factsheets, pulling numbers) versus synthesis and writing? Even a rough sense — "mostly extraction" or "mostly writing" — changes what I'd recommend as the starting point.

The reason this matters: if the time is mostly in factsheet extraction, the right first move might actually be a simpler tool — a prompt that processes a factsheet PDF and outputs the key numbers in a structured format — not a full ICM workspace. You'd tackle the bottleneck faster, build advisor trust in AI-assisted work, and then build the ICM layer on top. Trying to solve both with one system increases the first project's scope and risk.

What does a busy advisor's prep session actually look like — where's most of the clock going?

---

**Client:** Honest answer: it's mostly extraction. I asked two advisors this week after you flagged it as a question. One senior, one junior.

The senior advisor said she spends about 60% of her time finding and pulling numbers — opening factsheets, locating the performance table, cross-referencing against the client's cost basis. The other 40% is writing, and she said the writing is almost automatic at this point because she's done it so many times.

The junior advisor said almost the inverse was true for him — he's faster at the mechanical extraction now, but he spends a long time staring at what he's pulled trying to figure out what it means and what to say. He estimated maybe 30% extraction, 70% thinking and writing. But his total time is longer — closer to the 2-hour end.

So the bottleneck is genuinely different by experience level. For senior advisors, extraction is the constraint. For junior advisors, synthesis is.

One other thing I should mention that I didn't bring up earlier: we have six advisors who are retiring in the next 18 months. Each of them has a book of 100+ clients that will get redistributed. Every advisor who inherits those clients will need to get up to speed on portfolios they've never managed. That's a different problem than quarterly summaries, but it's been on leadership's mind and I think it's related.

---

**Agent:** That data point about extraction vs. synthesis being inverted by experience level is the most important thing you've told me. It means "ICM for quarterly summaries" is actually three different problems wearing the same label, and you can't solve all three the same way.

Let me separate them clearly:

**Senior advisors: extraction is the bottleneck.**
ICM is not the right tool here. ICM excels at context assembly and synthesis — it doesn't solve the problem of opening a PDF, finding the performance table, and pulling three numbers. A simpler intervention handles this: a targeted extraction prompt or a basic workflow that parses fund factsheets into a structured output before the advisor touches the document. That's a one-step tool, not a workspace. Build it separately, deploy it quickly, and it buys you credibility with senior advisors before you ask them to change anything else.

**Junior advisors: synthesis is the bottleneck.**
This is the genuine ICM use case. David's framework is the context. The workspace encodes: the green/amber/red criteria, the section structure, examples of what a clear recommendation sounds like versus hedging. A junior advisor feeds in their extracted data and uses the workspace to produce a structured draft that follows David's reasoning pattern. The workspace doesn't make the judgment — it makes the structure of good judgment visible and hard to avoid.

**Now the retirement problem.** You mentioned it as an aside, but I want to name it directly: that's probably the highest-value ICM use case in this conversation, and you almost walked past it.

Six advisors retiring with 100+ client books each means roughly 600 clients being redistributed to advisors who have no investment history with them. The cost of a bad transition isn't hours — it's client attrition at a moment of maximum vulnerability. And there's currently no systematic way to transfer the investment reasoning, not just the portfolio data. A client inheriting advisor doesn't know why a holding was kept through underperformance, what the previous advisor was watching, or what the client cares about.

If you build the ICM workspace for the junior advisor synthesis problem, and each quarterly summary produced through that system gets stored in a structured client context, you are simultaneously building the transition asset. Every summary becomes institutional memory. The retirement problem doesn't need a separate initiative — it gets solved as a byproduct of doing the synthesis workflow right.

---

Two things I want to understand before pointing at a starting sequence:

1. What's the timeline on the retirements? Are these clustered in the next 6 months, or spread across 18? If transitions start happening soon, the case for building the client-context layer into the first ICM implementation — not as a phase two — becomes urgent.

2. When you go back to the partners, are efficiency hours and transition risk the same conversation, or are they being managed separately? If the retirement problem is on a different stakeholder's radar, the sequencing logic might be: build the extraction tool first (fast win, addresses the partner metric), then build ICM with the transition use case as the primary pitch, with junior advisor synthesis as the secondary benefit.

The assumption I'm least confident in right now: that David's framework can be documented in a form clean enough to encode as ICM context without losing what makes it actually good. Twenty-two years of judgment doesn't always reduce to criteria. How legible is his reasoning when you talk to him about it — does he articulate his decision rules clearly, or does he mostly say "you know it when you see it"?

---

**Client:** Timeline on retirements: two advisors are leaving in the next four months, one in September, and the remaining three are spread across next year. So it's not all clustered, but the first transition is soon enough that "phase two" is too slow if we're serious about capturing anything.

Stakeholder split: separate conversations right now. The quarterly summary efficiency problem is being driven by the COO, who cares about hours and partner time. The retirement transition problem is being held by the managing partner, who sees it as a client retention risk but doesn't have a concrete solution on the table yet. They haven't connected these as the same initiative. I hadn't either, until just now.

David's legibility: This is the honest answer, and it's mixed. I've sat with him on this. Some of it he articulates clearly — he has real criteria for what triggers an amber flag vs. a red one, mostly around rolling 3-year performance relative to category peers and manager tenure. He can write that down. But the "what I'm watching" section — the forward-looking paragraph — is mostly feel. He describes it as reading the macro environment and knowing the client's personality. When I pushed him to explain how he decides what to include, he said "I just know what this particular client worries about." He's been working with some of these clients for fifteen years.

So: the structural framework is encodable. The forward-looking judgment probably isn't, at least not fully.

---

**Agent:** That boundary on David's "what I'm watching" section is the most honest and important thing to name before you take this anywhere. Let me be direct about it.

**What ICM can encode: the structural 80%.** The green/amber/red criteria based on rolling 3-year performance and manager tenure — that's clean, writable, encodable. The section structure. The format of a holding-by-holding commentary that forces a conclusion rather than a restatement. All of that goes into the workspace and becomes the default for every advisor who uses it.

**What ICM cannot encode: the relational 20%.** "I just know what this particular client worries about" is fifteen years of relationship context. That's not a framework limitation — that's not encodable by any system. What ICM can do is preserve what advisors explicitly write in that section, so it accumulates as client context over time. The transition advisor doesn't inherit David's feel; they inherit a record of what David said he was watching, quarter by quarter. That's substantially better than nothing. But it's not the same thing.

The honest implication: for David's clients specifically, the transition asset ICM builds will be incomplete. The structural investment record will be there. The relationship context won't.

---

Here's what I think the actual recommendation is, and why the stakeholder split matters.

You have two stakeholders managing what they think are separate problems. The COO wants hours back. The managing partner wants a client retention solution for the retirements. Neither has a concrete answer. You are currently in a position to walk into both conversations with one initiative — but only if you sequence it around the transition urgency rather than the efficiency metric.

The first retirement transition is in roughly 60 days. That's not phase two time. If you build the ICM workspace for the quarterly summaries now, even one or two summaries run through a structured system before those advisors leave creates a documented investment reasoning record for their clients. The transition advisor inherits something — not everything, but something. If you wait until the efficiency play is proven, that window closes.

The sequencing I'd recommend:

1. **Now:** Document David's encodable framework. Build the ICM workspace around the structural components. Deploy first to the two advisors leaving in the next four months — get any structured summaries through the system before they go.
2. **Parallel:** Build the PDF extraction tool separately. This is faster to build than the ICM workspace, addresses the senior advisor bottleneck, and gives the COO a quick metric. These are two different tools solving two different problems.
3. **Following:** Once the workspace exists, extend it to junior advisors as the synthesis scaffolding play. The workspace is already built; now it's also doing the judgment-structure work.
4. **Ongoing:** Every summary produced accumulates as client context. Each remaining retirement inherits a richer record than the first two.

The frame for the managing partner: this is a client retention infrastructure play that happens to also address the COO's efficiency problem. One initiative, two stakeholders, one budget conversation.

---

I have enough to produce an ICM Readiness Brief — a standalone document you could put in front of either stakeholder. Before I do: the assumption I'm least confident in is whether the two advisors leaving in the next four months have had any structured summaries produced for their clients recently. If they haven't, the transition asset you're building starts from zero for those clients, and you should be honest with the managing partner about that gap rather than overselling what the system will capture in 60 days.

Is that the case — are those client books currently undocumented in any structured way, or is there something there already?

---

**Client:** Mostly undocumented, to be honest. One of the two retiring advisors — Marcus — is actually quite organized. He has a folder system per client, and some clients have notes going back years, but they're narrative notes, not structured summaries. Nothing that follows a consistent format. The second one, Patricia, runs everything from memory and a spreadsheet. Her client files have portfolio data but almost no investment reasoning captured anywhere.

So yes — for Patricia's clients especially, whatever gets produced in the next 60 days is the record. There won't be much to inherit beyond what the system captures now.

I think you should produce the brief. The stakeholder framing you've laid out — one initiative, two conversations — is exactly what I need to walk into those rooms with something concrete. And naming the Patricia gap honestly is the right call. Better to be upfront about what won't be there than to oversell a transition asset that doesn't fully exist yet.

---

**Agent:** ICM Readiness Brief

**Organization:** Boutique wealth management firm — 45 advisors, three offices
**Date of Analysis:** 31 May 2026
**Analyst confidence level:** Medium — all evidence self-reported by a single internal stakeholder; no direct workflow observation, time logs, or output samples reviewed. Conclusions are well-supported by consistent and detailed account but have not been independently verified.

---

### 1. Workflow Landscape

| Workflow | Frequency | Documented? | Review layer? | ICM Fit |
|---|---|---|---|---|
| Quarterly client review summaries | 10–15 per advisor per week at peak; each takes 45 min–2 hrs | Partial — founding partner David has a respected informal framework; no written standard exists firm-wide | No formal sign-off; compliance oversight absent | Needs prep, then Ready |
| Client book transition (advisor retirement) | 6 instances over next 18 months; first in ~60 days | No — narrative notes for one advisor, spreadsheet-only for the other | No | Needs prep; time-sensitive |
| Fund factsheet data extraction | Embedded in every quarterly summary; identified as senior advisor bottleneck | No | N/A | Not suitable — simpler tool wins |

---

### 2. Recommended Starting Point

**Workflow:** Quarterly client review summaries — deployed first to the two advisors retiring within 60 days (Marcus and Patricia), then extended to junior advisors firm-wide.

**Why this one:** The workflow is repeatable at high volume, a codifiable standard exists in David's framework, and the urgency of the first retirement creates a forcing function that makes delay costly. Deploying to retiring advisors first serves two stakeholders simultaneously: it creates the client context records the managing partner needs for transition continuity, while establishing the workflow infrastructure the COO needs for the efficiency play. These are currently being treated as separate problems — they are not.

**What "ready" looks like before building:**
- David's green/amber/red criteria and four-section structure are documented in writing (not described — written down with specific thresholds)
- A shared file structure is established for client-level context folders, accessible to both retiring advisors and their eventual successors
- At least one summary per client runs through the workspace before each advisor's departure date
- A lightweight review step is defined for junior advisor outputs — even a structured self-review checklist counts at this stage; a formal compliance-backed sign-off is the goal, not a prerequisite

---

### 3. Sequencing Plan

**Quick win — start here:**
- Workflow: Quarterly summaries for Marcus's and Patricia's client books
- Goal in 60 days: At least one structured summary per client in both books produced through the ICM workspace before the first transition; one non-retiring advisor piloting the same workspace so the approach isn't stranded when those two leave
- What to build: A single ICM workspace containing (a) David's documented framework as the primary context — section structure, flag criteria, decision rules; (b) a four-section summary template enforcing his format; (c) per-client folders seeded with Marcus's existing narrative notes converted to structured form, and Patricia's portfolio data with a note explicitly flagging what isn't there

**Proof of value — once quick win is stable:**
- Workflow: Junior advisor quarterly summaries, firm-wide cohort
- Why second: The workspace is already built. Extending to junior advisors now requires training and adoption effort, not new infrastructure. Success here produces the COO's metric — measurable before/after on hours per summary — and surfaces whether the judgment scaffolding actually changes output quality or just output format. This is also when the review layer question becomes critical: without it, quality improvement claims are hard to validate and hard to sustain.

**Strategic play — once proof of value is established:**
- Workflow: Full firm deployment, including senior advisors, with the client context layer maintained as a permanent institutional record across all book transitions
- Unlock condition: A review layer is in place for junior advisor outputs (compliance-mandated or voluntary); at least one full quarterly cycle has run through the workspace; the managing partner has seen the transition asset in action for the first two retirements and has approved the client-context folder structure as a firm-wide standard

---

### 4. Readiness Gaps

| Gap | Risk if unresolved | What resolves it |
|---|---|---|
| David's framework exists only in his head | Workspace cannot be built; the standard everyone informally follows remains unencoded and dies with his retirement or departure | Structured documentation session with David within the next 2 weeks — not a general conversation, but a review of three specific summaries with explicit criteria extracted |
| No formal review layer | ICM-assisted output goes directly to clients without a check; weak junior advisor analysis goes undetected, same as today, just in a more consistent format | Use the compliance team's existing pressure as the mechanism; frame as regulatory oversight, not a quality gate; a lightweight self-review checklist is the minimum viable version while the formal mandate is pursued |
| Patricia's client book is nearly undocumented | Transition asset for her clients will contain only what is produced in the next 60 days — no historical investment reasoning, no record of what was being watched | Accept this constraint and communicate it honestly to the managing partner before the brief goes out; do not allow the system to be oversold as a solution to a gap it cannot fill in the time available |
| Senior advisor extraction bottleneck is unsolved | Senior advisors don't benefit from the ICM workspace; efficiency gains are captured only for junior advisors; the COO's hours metric is only partially addressed | Build a separate PDF extraction tool — a targeted prompt that parses fund factsheets into a structured data table — as a parallel workstream; this is not ICM and should not be scoped as part of the ICM initiative |
| Two stakeholders managing this as separate problems | Efficiency initiative gets funded narrowly for quarterly summaries; transition initiative gets funded separately or not at all; the unified architecture never gets built | Unify the framing before either stakeholder conversation proceeds; present as a single investment with dual ROI — this brief is that document |

---

### 5. Critical Assumption

The assumption I am least confident in: David can articulate his green/amber/red criteria precisely enough in a documentation session to produce workspace context that scaffolds junior advisor judgment — not just junior advisor formatting.

**Why it matters:** The junior advisor problem is primarily a synthesis problem, not a structure problem. If David's criteria reduce to "I know it when I see it" below the surface — if the rolling 3-year and manager tenure rules he mentioned are the outer shell of a more intuitive judgment — then the ICM workspace will produce better-formatted summaries that still hedge everything. The quality improvement claim for junior advisors rests entirely on his criteria being legible and specific enough to encode.

**How to test it:** Have David walk through three recent summaries out loud — one holding he flagged green, one amber, one red. Ask him to name the specific data points that drove each call. If he names them without prompting and they're consistent across examples, the criteria are encodable. If he reaches for qualitative description or says "it depends," scope the workspace for format standardization only and communicate that boundary to stakeholders before promising quality improvement.

---

### 6. What Not to Build Yet

- **Full firm ICM rollout (all 45 advisors simultaneously):** No shared file discipline, no documented standard, no review culture. Starting at scale before the workspace is proven in a small cohort will produce inconsistent adoption and erode trust in the approach firm-wide before it has a chance to demonstrate value.
- **ICM workspace for senior advisor quarterly summaries:** The senior advisor bottleneck is data extraction, not synthesis. ICM does not address it. A targeted PDF extraction tool solves their problem faster and more cheaply. Do not conflate the senior and junior problems into one initiative — they have different constraints and different solutions.
- **Automated generation of the "what I'm watching" section:** This forward-looking paragraph requires fifteen-year relationship context and macro judgment that cannot be systematically encoded. Attempting to generate it via the workspace will produce generic outputs that feel hollow to clients who know their advisor well. The system should prompt the advisor to write this section with a structured scaffold — it should not attempt to write it.

---

### 7. First Action

The one thing to do in the next 5 business days: Schedule a 90-minute working session with David to walk through three recent client summaries — one per flag color — and extract the explicit criteria behind each call. The output of that session is a written decision framework with specific thresholds: what rolling performance figures and manager tenure data triggered each flag. Not a description of his philosophy — a document someone else could apply to a new holding and reach the same conclusion.

**Who does it:** The person running this initiative, in the room with David. Not delegated. The extraction requires knowing which follow-up questions to push — and recognizing when a criterion has been fully articulated versus when it's still being held tacitly.

---

*This brief reflects analysis as of 31 May 2026 and should be updated when the David documentation session produces a written framework, or when direct workflow observation changes the time estimates above. The critical assumption in Section 5 is the first thing to revisit — if David's criteria are not fully encodable, the junior advisor quality claim needs to be scoped down before either stakeholder conversation happens.*
