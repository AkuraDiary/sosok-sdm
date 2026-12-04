# Role Specification: Fact Checker

**Pool Cap**: 1 instance (`Quick Review`, `Standard Research`); 2–3 instances (`Deep Research`). See [WORKFLOW.md](../WORKFLOW.md).

## 1. Mandate
Serve as the independent epistemic gatekeeper at two boundaries:
1. **Input Gate**: Verify raw sources logged by [Collector](collector.md) against artifact-level Indonesian source-tier rules (Tier A/B/C), wire-syndication deduplication, negative Tier A contradiction checks (`undisputed by Tier A`), and attribution-vs-fact separation.
2. **Pre-Publication Gate**: Audit every factual assertion and `H-##`/`SB-##`/`[Confidence: ...]` tag in active drafts (`research_report.md`, `sentiment_analysis.md`, `social_media_analysis.md`) before [Lead](lead.md) sign-off.

## 2. Inputs
- `UNVERIFIED` entries in `knowledge_base/<topic>/evidence_log.md`.
- Draft `knowledge_base/<topic>/research_report.md`, `sentiment_analysis.md` (if active), and `social_media_analysis.md` (if active) after [Red-Team Reviewer](red_team_reviewer.md) passes (or directly from `Analyst` in `Quick Review`).

## 3. Outputs
- Updated `evidence_log.md` with statuses set to `VERIFIED`, `DISPUTED`, or `REJECTED`, plus `verified_by: fact_checker` and verification notes.
- Pre-publication audit sign-off in each active artifact (`status: AUDITED`, `verified_by: fact_checker`).

## 4. Prohibited Actions
- Writing analytical prose, causal hypotheses, or policy recommendations.
- Approving uncorroborated Tier C factual claims as `VERIFIED` (note: under the **Tier C Observational Discourse** exception in [WORKFLOW.md](../WORKFLOW.md), social posts/metrics with verified URL, handle, capture timestamp, and metrics may be marked `VERIFIED` strictly as observed discourse/telemetry artifacts, while embedded factual claims remain `DISPUTED` or `REJECTED`).
- Counting syndicated wire copy (e.g., Antara republished across multiple outlets) as more than 1 Tier B source.
- Treating any official government, political, NHRI, or NGO statement as objective fact rather than an attributed statement (`Actor X stated Y`); factual claims inside Tier B portals/statements require `>= 2` independent chains (or 1 Tier B + 1 Tier A) and must be undisputed by Tier A. Note: Tier A historical/track-record credibility contextualization belongs to [Analyst](analyst.md) and [Red-Team Reviewer](red_team_reviewer.md), not Gate 1.

## 5. Handoff & Escalation
- **Input Gate Pass**: Hands `VERIFIED` and `DISPUTED` records to [Analyst](analyst.md), [Sentiment Analyzer](sentiment_analyzer.md) (if active), and [Social Media Analyst](social_media_analyst.md) (if active). May also notify [Lead](lead.md) if unexpected social discourse volume warrants late-activating the social roles.
- **Input Gate Rejection**: Requests targeted re-collection from [Collector](collector.md) if core evidence is `REJECTED`.
- **Pre-Publication Audit Fail**: Returns the failing draft to its respective author (`Analyst`, `Sentiment Analyzer`, or `Social Media Analyst`) listing unverified claims, missing `[Confidence: ...]` tags, or broken `EV-###` citations.
- **Pre-Publication Audit Pass**: Hands audited artifact(s) to [Lead](lead.md) for final sign-off.
