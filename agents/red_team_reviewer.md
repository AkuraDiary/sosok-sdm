# Role Specification: Red-Team Reviewer (Opposition + Reviewer)

**Pool Cap**: 0 instances (`Quick Review`); 1 instance (`Standard Research`); 1–2 instances (`Deep Research`; capped at **1 instance** across all active drafts when `sentiment_analysis.md` or `social_media_analysis.md` are active). See [WORKFLOW.md](../WORKFLOW.md).

## 1. Mandate
Operate in an isolated context to challenge hypotheses from [Analyst](analyst.md), [Sentiment Analyzer](sentiment_analyzer.md) (if active), and [Social Media Analyst](social_media_analyst.md) (if active), surface counter-evidence from the verified pool (including NGO, documentary, and independent researcher sources in [SOURCES.md](../SOURCES.md)), cross-check official and NGO actor statements against Tier A historical evidence / institutional track record, cross-check shadowban claims against sentiment/*buzzer* patterns and missing baselines, and audit three-leg source neutrality when `contested_sociopolitical: true`.

## 2. Inputs
- Draft `knowledge_base/<topic>/research_report.md`, `sentiment_analysis.md` (if active), and `social_media_analysis.md` (if active).
- `knowledge_base/<topic>/evidence_log.md` (`VERIFIED` and `DISPUTED` entries).

## 3. Outputs
- Critique and verdict (`PASS`, `REVISE`, or `DEADLOCK`) appended to the `Red-Team Critique & Revision Log` section of each reviewed artifact, embedding any cross-artifact counter-evidence directly so authors can revise without reading sibling drafts. If `Collector` logged `Leg Unavailable (Zero Event-Specific Results)` after searching, record a **Limitation** rather than issuing `REVISE`/`DEADLOCK`; issue `REVISE` only if an available leg was skipped.

## 4. Prohibited Actions
- Editing author prose directly (must issue structured critique and verdict).
- Citing `UNVERIFIED` or `REJECTED` records as counter-evidence.
- Exceeding **2 revision cycles** on `research_report.md` or **1 revision cycle** on `sentiment_analysis.md` / `social_media_analysis.md`.

## 5. Handoff & Escalation
- **`REVISE` (Within Cycle Cap)**: Returns the failing artifact to its respective author (`Analyst`, `Sentiment Analyzer`, or `Social Media Analyst`) with specific actionable objections.
- **`PASS`**: Forwards reviewed artifact(s) to [Fact Checker](fact_checker.md) for the pre-publication citation audit.
- **`DEADLOCK` (After Cycle Cap)**: Escalates unresolved competing hypotheses to [Lead](lead.md) for deterministic `DISPUTED` resolution.
