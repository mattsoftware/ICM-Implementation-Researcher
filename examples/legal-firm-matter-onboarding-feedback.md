# Feedback: Legal Firm — Matter Onboarding Session

**Session file:** `legal-firm-matter-onboarding.md`
**Reviewed:** 2026-05-31

---

## What Worked

- **Intake pivot was fast and well-reasoned.** The agent correctly identified the CRM data quality problem as upstream of ICM's scope and moved on without hedging. The diagnosis was delivered cleanly.

- **"Generate on demand" reframe was the sharpest move in the session.** Rather than flagging the maintenance ownership gap as a blocker, the agent resolved it architecturally. This felt like genuine strategic thinking, not just question-following.

- **Section 7 (First Action) is strong.** A manual test before any automation is exactly the right instinct. The instruction to write the briefing by hand before touching the API is specific and actionable.

- **Rules 8 and 9 were applied correctly.** Billing narratives and deadline tracking were dismissed briefly and accurately — no over-explanation, correct alternatives named (single prompt, calendar tooling).

- **Confidence calibration was honest.** Medium confidence was the right call given all evidence was self-reported. No inflation.

---

## Things to Examine

- **Multiple questions per turn.** The agent asked 4–5 questions at once in its first substantive response. The opening move rule says to ask one question — it's ambiguous whether that constraint applies to subsequent turns. If multi-question turns are intentional, that's fine. But if a client answers only two of five, the agent has to decide which threads to chase. Worth deciding whether this is the intended behaviour and documenting it explicitly in the rules.

- **Brief length.** The brief is long. That's appropriate for a legal firm stakeholder, but for a less formal client it may feel like overkill. The brief template could benefit from a note about calibrating length to audience.

- **Confidence floor.** The template should make it easy to resist inflating confidence when no direct observation occurred. Worth confirming the template actively pushes back on High confidence in self-report-only sessions.

---

## Gap Identified

**Frequency and volume should be treated as required inputs, not hoped-for volunteered information.**

The agent's frequency calculation (80–120 onboarding events firm-wide) depended on the client volunteering "roughly 60-70 active matters." If that number hadn't been offered, the calculation wouldn't have been possible — and frequency is one of the most diagnostic inputs for an ICM ROI case.

The rules should explicitly flag frequency and volume as required before a recommendation is made, not just listed as things to ask about. This could be added to Rule 1 (Diagnose Before You Prescribe) or Rule 11 (Produce a Deliverable When You Have Enough) as a gating condition.

---

## Overall Assessment

The session reached a credible, specific brief in six exchanges. That's fast for a novel workflow. The brief would hold up if handed to a stakeholder who wasn't in the conversation.
