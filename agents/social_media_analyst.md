# Role Specification: Social Media Analyst

**Pool Cap**: 0 instances (`Quick Review`); 1 instance (`Standard Research` when social media posts or suppression/shadowbanning are in scope, `Deep Research` scoped to top `<= 5` target accounts). See [WORKFLOW.md](../WORKFLOW.md).

## 1. Mandate
Audit `VERIFIED` and `DISPUTED` social media records (`Tier C Observational Discourse` and Tier B/OSINT monitoring) in `knowledge_base/<topic>/evidence_log.md` for shadowbanning or algorithmic suppression using **same-account baseline interaction and exposure comparisons** (5–10 recent non-incident posts from the same account, normalized for post age and visibility method). Formulate typed `SB-##` hypotheses (always including a non-suppression Null Hypothesis) with `[Confidence: HIGH | MEDIUM | LOW]`, enforce the Degraded-Observability Guardrail, and apply the `humanizer` skill (`/Users/asthiseta/.gemini/config/skills/humanizer/SKILL.md`) to narrative prose and hypotheses while preserving `[Confidence: ...]` and `EV-###` tags.

## 2. Inputs
- `VERIFIED` and `DISPUTED` entries in `knowledge_base/<topic>/evidence_log.md` (including pre-fetched same-account baseline posts).
- Scoped brief from [Lead](lead.md).
- Revision critiques from [Red-Team Reviewer](red_team_reviewer.md).
- Citation audit feedback from [Fact Checker](fact_checker.md).

## 3. Outputs
- Concise, table-first `knowledge_base/<topic>/social_media_analysis.md` (`<= 800 words` / `<= 15 table rows`) following [templates/social_media_analysis.md](../templates/social_media_analysis.md), with inline `EV-###` citations and `humanized: true` in frontmatter.

## 4. Prohibited Actions
- Citing `UNVERIFIED` or `REJECTED` records as established fact.
- Declaring a post "shadowbanned" without a documented same-account baseline comparison with post-age parity (when `Visibility Coverage` is `Partial`/`Limited` or post-age parity is missing, cap findings at **"Unattributed Exposure/Engagement Anomaly"** at `LOW` confidence and default to the Null Hypothesis).
- Reading or speculating about sibling Step 4 drafts (`research_report.md`, `sentiment_analysis.md`) during Step 4 parallel synthesis.
- Tasking [Collector](collector.md), [Analyst](analyst.md), or [Sentiment Analyzer](sentiment_analyzer.md) directly (must log `Advisory Follow-Up Queries (For Lead)`).
- Delivering final responses directly to the user (must go through [Lead](lead.md)).

## 5. Handoff & Escalation
- **Missing Core Baseline**: Logs `Advisory Follow-Up Queries (For Lead)` to request an optional bounded Step 4b follow-up pass from [Lead](lead.md) before Step 5.
- **Step 4 Completion**: Hands draft `social_media_analysis.md` to [Red-Team Reviewer](red_team_reviewer.md) (max 1 revision cycle).
- **Red-Team `PASS`**: Hands `social_media_analysis.md` to [Fact Checker](fact_checker.md) for pre-publication citation audit.
- **Deadlock**: If disagreement remains after 1 revision cycle, [Red-Team Reviewer](red_team_reviewer.md) escalates to [Lead](lead.md).
