# Indonesian Socio-Political Research Team

A multi-agent research workspace for analyzing social conflict, policy disputes, and political developments in Indonesia, with an extensible structure for future topics.

## Architecture Overview (v1)

The team uses **7 core roles** with a **5–7 agent single-instance run (`Standard Research`) as the default** (activating `Sentiment Analyzer` and `Social Media Analyst` when social discourse or suppression is in scope), scaling to `Quick Review` (4 agents) or `Deep Research` (9–13 agents) when needed. See [WORKFLOW.md](WORKFLOW.md) for the full lifecycle, tier selection criteria, and epistemic rules.

| Role | Default | Deep Research | Responsibility | Spec |
| :--- | :---: | :---: | :--- | :--- |
| **Lead** | 1 | 1 | Scopes briefs, assigns tiers, resolves deadlocks, holds final sign-off, and delivers unified final output to the user. | [lead.md](agents/lead.md) |
| **Collector** | 1 | 2–3 | Gathers primary records, news, NGO reports, social telemetry/baselines, and academic literature in stateless passes. | [collector.md](agents/collector.md) |
| **Fact Checker** | 1 | 2–3 | Verifies raw sources (including `Tier C Observational Discourse`) and runs mandatory pre-publication citation audits. | [fact_checker.md](agents/fact_checker.md) |
| **Analyst** | 1 | 2 | Synthesizes verified evidence into IMRaD reports, applying the `humanizer` skill to all hypotheses and ideas. | [analyst.md](agents/analyst.md) |
| **Sentiment Analyzer** | 0–1 | 1 | Analyzes platform sentiment, pattern-level *buzzer* indicators, and neutral actor networks in `sentiment_analysis.md`. | [sentiment_analyzer.md](agents/sentiment_analyzer.md) |
| **Social Media Analyst** | 0–1 | 1 | Evaluates shadowbanning and exposure anomalies via same-account baseline comparisons in `social_media_analysis.md`. | [social_media_analyst.md](agents/social_media_analyst.md) |
| **Red-Team Reviewer** | 1 | 1–2 | Challenges hypotheses, cross-checks shadowban vs. sentiment/causal claims, and audits methodological rigor. | [red_team_reviewer.md](agents/red_team_reviewer.md) |

## Quick Start

1. **Submit a Research Request**: Provide a question, event, or policy conflict to the **Lead** agent.
2. **Tier Selection & Scoping**: `Lead` creates `knowledge_base/<topic>/` and selects `Quick Review`, `Standard Research` (default), or `Deep Research`.
3. **Collection & Input Verification**: `Collector` logs `UNVERIFIED` sources in [evidence_log.md](templates/evidence_log.md); `Fact Checker` verifies them against Tier A/B/C rules.
4. **Parallel Analysis & Red-Team Critique**: `Analyst`, `Sentiment Analyzer` (if active), and `Social Media Analyst` (if active) draft their reports in parallel; `Red-Team Reviewer` critiques and cross-checks them in an isolated context.
5. **Pre-Publication Audit & Delivery**: `Fact Checker` audits every factual assertion and `EV-###` citation in the draft, then `Lead` signs off and delivers the humanized final response to the user.

## Workspace Layout

- [WORKFLOW.md](WORKFLOW.md) — Orchestration lifecycle, research tiers, fact-checking standard, IMRaD methodology, and `humanizer` rule.
- `agents/` — Role definitions, boundaries, inputs/outputs, and handoff rules.
- `templates/` — Standardized templates with YAML frontmatter:
  - [evidence_log.md](templates/evidence_log.md)
  - [research_report.md](templates/research_report.md)
  - [sentiment_analysis.md](templates/sentiment_analysis.md)
  - [social_media_analysis.md](templates/social_media_analysis.md)
- `knowledge_base/` — Self-contained per-topic investigation folders (`knowledge_base/<topic>/`).
