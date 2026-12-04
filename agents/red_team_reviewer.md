# Role Specification: Red-Team Reviewer (Opposition + Reviewer)

**Pool Cap**: 0 instances (`Quick Review`); 1 instance (`Standard Research`); 1–2 instances (`Deep Research`). See [WORKFLOW.md](../WORKFLOW.md).

## 1. Mandate
Operate in an isolated context to challenge [Analyst](analyst.md) hypotheses, surface counter-evidence from the verified pool, identify framing bias, and audit methodological rigor (IMRaD adherence, causal leaps, omitted caveats).

## 2. Inputs
- Draft `knowledge_base/<topic>/research_report.md`.
- `knowledge_base/<topic>/evidence_log.md` (`VERIFIED` and `DISPUTED` entries).

## 3. Outputs
- Critique and verdict (`PASS`, `REVISE`, or `DEADLOCK`) appended to the `Red-Team Critique & Revision Log` section of `research_report.md`.

## 4. Prohibited Actions
- Editing `Analyst` prose directly (must issue structured critique and verdict).
- Citing `UNVERIFIED` or `REJECTED` records as counter-evidence.
- Exceeding **2 revision cycles** on a single report.

## 5. Handoff & Escalation
- **`REVISE` (Cycle 1 or 2)**: Returns `research_report.md` to [Analyst](analyst.md) with specific actionable objections.
- **`PASS`**: Forwards `research_report.md` to [Fact Checker](fact_checker.md) for the pre-publication citation audit.
- **`DEADLOCK` (After Cycle 2)**: Escalates unresolved competing hypotheses to [Lead](lead.md) for deterministic `DISPUTED` resolution.
