# Multi-Agent Research Workflow & Standards (v1)

This document defines the orchestration protocol, research tiers, fact-checking standards, IMRaD analytical methodology, and output rules for the workspace.

**Execution Runtime (v1)**: Markdown guidelines and role prompts executed via Antigravity subagents (isolated agent sessions spawned per role).

---

## 1. Research Tiers & Resource Scaling

A **5–7 agent single-instance run (`Standard Research`) is the default**. `Lead` selects the tier and activates optional social roles at intake using the criteria below:

| Tier | Active Agents | Role Breakdown | Selection Criteria | `review_tier` Tag |
| :--- | :---: | :--- | :--- | :--- |
| **Quick Review** | 4 | 1 Lead, 1 Collector, 1 Fact Checker, 1 Analyst (no Red-Team Reviewer, Sentiment Analyzer, or Social Media Analyst) | Single-event fact check, breaking-news verification, or narrow factual lookup requiring fast turnaround. | `quick_review` |
| **Standard Research (Default)** | 5–7 | 1 Lead, 1 Collector, 1 Fact Checker, 1 Analyst, 1 Red-Team Reviewer, + optional 1 Sentiment Analyzer & 1 Social Media Analyst | Default for socio-political analysis, hypothesis synthesis, and contested events. Activate `Sentiment Analyzer` when social/public sentiment or actor perception is in scope; activate `Social Media Analyst` when shadowbanning/exposure suppression is in scope. | `standard_research` |
| **Deep Research** | 9–13 | 1 Lead, 2–3 Collectors, 2–3 Fact Checkers, 2 Analysts, 1–2 Red-Team Reviewers, 1 Sentiment Analyzer, 1 Social Media Analyst | Multi-actor conflicts, longitudinal studies, or high-dispute topics with large primary, social, and academic corpora. | `deep_research` |

### Deep Research Partitioning & Single-Writer Rules
- **Lead remains capped at 1** across all tiers to prevent split-brain tasking.
- **Collectors** are partitioned by source domain (e.g., Collector 1: Indonesian news & official records; Collector 2: NGO/think-tank/social telemetry; Collector 3: academic literature).
- **Analysts** are partitioned by report section (e.g., Methods/Results vs. Discussion), with **Lead** performing the single-writer merge into `research_report.md`.
- **Sentiment Analyzer & Social Media Analyst remain capped at 1** in both `Standard Research` and `Deep Research` so actor networks and same-account baselines are never fragmented (`Social Media Analyst` is scoped to the top `<= 5` highest-impact target accounts in `Deep Research`).
- **Red-Team Reviewer**: When `sentiment_analysis.md` or `social_media_analysis.md` are active in `Deep Research`, **1 Red-Team Reviewer** reviews all active drafts together to enforce cross-artifact consistency.
- **Stateless Collection**: `Collector` instances are invoked statelessly per request so hypotheses from `Analyst`, `Sentiment Analyzer`, `Social Media Analyst`, or `Red-Team Reviewer` do not leak across contexts.

---

## 2. End-to-End Execution Lifecycle

1. **Intake & Scoping (`Lead`)**:
   - Translates user intent into a scoped research brief, selects the research tier (and activates `Sentiment Analyzer` / `Social Media Analyst` when in scope), and initializes `knowledge_base/<topic>/evidence_log.md` and `knowledge_base/<topic>/research_report.md` (plus `sentiment_analysis.md` and `social_media_analysis.md` when active) from `templates/`.
   - When `Social Media Analyst` is active, instructs `Collector` to pre-fetch 5–10 recent non-incident baseline posts per target account.
2. **Collection (`Collector`)**:
   - Gathers primary records, news, NGO reports, social media posts/baselines, and academic papers; logs every item with status `UNVERIFIED` and assigned `EV-###` IDs.
3. **Input Fact-Checking Gate (`Fact Checker`)**:
   - Evaluates each `UNVERIFIED` entry using the source-tier rules in Section 3 (including `Tier C Observational Discourse` for social posts/metrics) and updates status to `VERIFIED`, `DISPUTED`, or `REJECTED`.
   - If core evidence is `REJECTED`, `Fact Checker` triggers targeted re-collection by `Collector`. If unexpected social discourse volume surfaces on an omitted topic, `Fact Checker` may notify `Lead` to late-activate `Sentiment Analyzer` / `Social Media Analyst`.
4. **Parallel Synthesis (`Analyst`, `Sentiment Analyzer`, `Social Media Analyst`)**:
   - All active synthesis roles run **strictly in parallel** on `evidence_log.md` with **zero mutual read dependency** (never reading sibling Step 4 drafts):
     - `Analyst` drafts `research_report.md` (IMRaD, Section 4).
     - `Sentiment Analyzer` drafts `sentiment_analysis.md` (concise brief `<= 800 words` / `<= 15 table rows`: platform sentiment, pattern-level *buzzer* assessment, neutral character network, `H-##` hypotheses).
     - `Social Media Analyst` drafts `social_media_analysis.md` (concise brief `<= 800 words` / `<= 15 table rows`: same-account baseline vs. target comparison, `SB-##` + Null Hypothesis).
4b. **Optional Bounded Follow-Up Collection (`Lead` -> `Collector` -> `Fact Checker`)**:
   - If `Social Media Analyst` or `Sentiment Analyzer` hits `Baseline Unavailable` on a core claim, `Lead` may dispatch **at most 1 bounded follow-up collection pass** (re-verified at Gate 1) before Step 5.
5. **Adversarial & Method Critique (`Red-Team Reviewer`)** *(skipped in `Quick Review`)*:
   - Reads active draft(s) and `evidence_log.md` in an isolated context, cross-checking shadowban claims against sentiment/*buzzer* patterns and causal timelines.
   - Issues `PASS`, `REVISE` (capped at **2 revision cycles** for `research_report.md`; **1 revision cycle** for `sentiment_analysis.md` and `social_media_analysis.md`), or `DEADLOCK` (escalated to `Lead`). Embeds any cross-artifact counter-evidence directly in the target artifact's `Red-Team Critique & Revision Log`.
6. **Pre-Publication Citation Audit (`Fact Checker`)**:
   - Audits every factual assertion in all active drafts to verify valid `EV-###` IDs, accurate attribution, and `[Confidence: HIGH | MEDIUM | LOW]` tags on `H-##`/`SB-##` hypotheses.
   - Any unverified claim or misattribution bounces back to its respective author before sign-off.
7. **Final Sign-Off & Delivery (`Lead`)**:
   - Resolves any `DEADLOCK` deterministically as `DISPUTED` with supporting `EV-###` IDs.
   - Performs constructive cross-role synthesis across all audited artifacts, marks them `PUBLISHED` (`approved_by: lead`), delivers the unified humanized response to the user, and records any remaining `Advisory Follow-Up Queries` as future-run recommendations.

### Follow-Up / Incremental Addition Mode (Second-Turn Research)
When adding a new analytical angle (e.g., activating `Sentiment Analyzer` / `Social Media Analyst`) or investigating follow-up leads on an **already-published** `knowledge_base/<topic>/`, `Lead` runs an incremental delta cycle instead of a full greenfield run:
- **Reuse & Append**: Keep existing `evidence_log.md` (`EV-001`..`EV-N`) and `research_report.md` intact; append newly collected items starting at `EV-(N+1)` and generate/update only the newly activated briefs (`sentiment_analysis.md`, `social_media_analysis.md`) plus targeted delta additions to `research_report.md` when warranted.
- **Mandatory Fact-Check Gate on Rediscoveries**: If follow-up collection uncovers **any new factual claim, source, or event**, it **must** be logged as `UNVERIFIED` by `Collector` and pass Gate 1 (`Fact Checker`) before it can be cited in `sentiment_analysis.md`, `social_media_analysis.md`, or merged into `research_report.md`.
- **Lean Delta Execution**: Run `Collector` (delta + baselines) -> `Fact Checker` (Gate 1 on new `EV-###` only) -> `Sentiment Analyzer` & `Social Media Analyst` (parallel Step 4; skip re-running `Analyst` unless new verified findings materially alter IMRaD conclusions) -> `Red-Team Reviewer` (max 1 cycle across new/updated artifacts) -> `Fact Checker` (Gate 2 audit on new/updated artifacts) -> `Lead` (merge & deliver).

### Login-Wall Fallback Protocol (Social Media Access)
When `Collector` (or Step 4b follow-up) hits a **platform login wall** (e.g., Instagram Reels/metrics, X thread replies/likes) that blocks required posts, metrics, or same-account baselines:
1. **Escalate to `Lead` & Ask User First**: `Collector` escalates the block to `Lead`. `Lead` **must ask the user first**:
   - Whether the user **has an account** on that specific social media platform, and
   - Whether the user **explicitly allows that account to be used** for the research session (via a visible `/browser` login flow—never ask for raw passwords in chat).
2. **If Approved**: Once the user confirms permission and signs in via the browser pane, `Collector` (using the `browser` subagent) captures the previously gated posts, raw metrics, and baselines, logging them as `UNVERIFIED` with `Visibility Check Method: Authenticated Browser Session (user-authorized)` before passing Gate 1 (`Fact Checker`).
3. **If Unavailable or Declined**: Do **not** attempt to bypass or circumvent the login wall. Stop authenticated collection for that platform, mark missing baselines `Baseline Unavailable`, and enforce the `LOW`-confidence / `Unattributed Exposure/Engagement Anomaly` cap in `social_media_analysis.md`.

---

## 3. Fact-Checking Standard & Epistemic Rules

### Verification States
- `UNVERIFIED`: Newly collected raw material; cannot be cited as fact.
- `VERIFIED`: Confirmed per the source-tier rules below.
- `DISPUTED`: Credible sources conflict; both sides and their provenance must be recorded.
- `REJECTED`: Fabricated, misattributed, or contradicted by primary evidence; excluded from factual claims.

### Indonesian Source Tiers & State-Transition Rules
- **Tier A (Primary Statutory, Judicial, Statistical & Peer-Reviewed)**: Indonesian laws/regulations (`JDIH`), Badan Pusat Statistik (`BPS`), Komisi Pemilihan Umum (`KPU`), Mahkamah Konstitusi (`MK`) / court rulings, formal quasi-judicial dossiers (`Komnas HAM Pro Justitia`, `Ombudsman RI LAHP`), independent forensic/autopsy records, and peer-reviewed academic journals (including peer-reviewed `BRIN` and university publications).
  - *Rule*: 1 Tier A source suffices for `VERIFIED` on objective records/data.
- **Tier B (Official Government Portals/Statements, Established Journalism & Recognized NGOs/Think Tanks)**: Official government/police/military portals, ministerial press releases, diplomatic alerts, and NHRI press statements (`Tribratanews Polri`, `Komnas HAM` / `Ombudsman RI` press releases, `U.S. Embassy`), credible national/regional/international journalism (`Tempo`, `Kompas`, `BBC`, `Suara Papua`), independent investigative/documentary outlets (`Watchdoc`, `Project Multatuli`), and recognized NGOs/think tanks (`KontraS`, `ELSAM`, `YLBHI`, `WALHI`, `ICW`, `AMAN`, `HRW`, `Amnesty`, `IPAC`, `CSIS`).
  - *Factual Claim Rule*: Requires **at least 2 independent Tier B reporting chains** (republished wire copy such as Antara/Reuters/AP counts as **1** chain; two outlets quoting the same single press release count as **1** chain) OR 1 Tier B + 1 corroborating Tier A record, **AND must be undisputed by Tier A** (negative check: no directly applicable Tier A primary record contradicts it; if contradicted by Tier A, transition to `REJECTED` or `DISPUTED`).
  - *Attributed Statement Rule*: **1** official government or NGO primary portal suffices to mark an attributed quote `VERIFIED` **strictly as an attributed statement** (`Actor X stated Y`), never as objective truth of the underlying claim (which still requires `>= 2` independent chains). In `Standard Research` and `Deep Research`, `Analyst` and `Red-Team Reviewer` cross-check official and NGO actor statements against **Tier A historical evidence / institutional track record** (e.g., peer-reviewed studies or prior court findings) when evaluating credibility in `Discussion` and `Red-Team Critique` (`Fact Checker` at Gate 1—the input fact-checking gate—performs provenance and binary attribution gating only).
- **Tier C (Unverified Secondary & Social Media)**: Local press releases, partisan outlets, anonymous commentary, and social media posts (`X`, `Instagram`, `Threads`, `YouTube` commentary), including creator/explainer channels (`Malaka Project` social/video) unless backed by Tier A/B citations.
  - *Rule*: Cannot reach `VERIFIED` alone for factual claims; must be corroborated by Tier A or Tier B, otherwise marked `DISPUTED` or `REJECTED`.
  - *Tier C Observational Discourse Exception*: Social media posts or engagement records with verified URL, author handle, capture timestamp (`YYYY-MM-DD HH:MM`), and raw metrics may be marked `VERIFIED` **strictly as observed discourse/telemetry artifacts** (*"Account X posted Y at time T with metrics M"*). Any underlying factual claim inside the post remains `DISPUTED` or `REJECTED` unless corroborated by Tier A or Tier B.

### Three-Leg Source Neutrality Rule
- At intake, `Lead` sets `contested_sociopolitical: true | false` (`Quick Review` is exempt).
- When `true`, `Collector` consults [SOURCES.md](SOURCES.md) and queries three mutually exclusive legs—**Leg 1: Official Government/State**, **Leg 2: Independent Researchers/Academia**, and **Leg 3: NGOs & Independent Investigative/Documentary** (mainstream/international journalism is tracked separately as `Media`)—recording the leg tag in `Verification Notes` for deterministic auditing.
- If Leg 2 or Leg 3 returns zero event-specific results (common on breaking news), `Collector` logs contextual Tier A background (if available) or `Leg Unavailable (Zero Event-Specific Results)` with the attempted queries. `Red-Team Reviewer` records a **Limitation** rather than triggering `REVISE`/`DEADLOCK` (issuing `REVISE` only if `Collector` skipped searching an available leg).

### Mandatory Provenance Fields
Every `evidence_log.md` row must include: `EV-###` ID, Claim/Data Summary, Source Title, Author/Publisher, Publication Date (`YYYY-MM-DD`), Access Date (`YYYY-MM-DD`), Canonical URL or DOI, Source Tier (`A | B | C`), Attribution vs. Fact classification, Status (`UNVERIFIED | VERIFIED | DISPUTED | REJECTED`), and Verification Notes. For `Tier C Observational Discourse` / social baseline items, `Claim/Data Summary` or `Verification Notes` must also record capture timestamp (`YYYY-MM-DD HH:MM`), post age at capture, raw metrics (`views/likes/reposts/replies`), and `Visibility Check Method`.

---

## 4. IMRaD & Social Research Methodology

All `Analyst` reports must separate empirical observation from interpretation using IMRaD:
- **Introduction**: Research question, socio-political context in Indonesia, and scope/time window.
- **Methods**: Search strategy, source selection criteria, and analytical framework (e.g., process tracing, stakeholder mapping, framing analysis).
- **Results**: Empirical findings strictly grounded in `EV-###` citations (`VERIFIED` and `DISPUTED` only). No ungrounded speculation.
- **Discussion & Competing Hypotheses**: Interpretation, causal hypotheses, limitations, and explicit counter-hypotheses surfaced by `Red-Team Reviewer`.

---

## 5. Mandatory `humanizer` Skill & Final Delivery Rules

1. **Applying `humanizer`**: Every time `Analyst`, `Sentiment Analyzer`, or `Social Media Analyst` synthesizes hypotheses or narrative prose—and when `Lead` prepares the final user-facing output—the agent **must** read and apply `/Users/asthiseta/.gemini/config/skills/humanizer/SKILL.md` to strip AI writing tells (not-X-but-Y contrasts, forced triads, stock AI words, inflated claims, bold-label filler) without changing factual meaning, caveats, `[Confidence: ...]` metadata tags, or `EV-###` citations. Set `humanized: true` in report frontmatter once applied.
2. **Final Output Ownership**: Only **Lead** delivers the final response to the user, and only after `Fact Checker` passes the pre-publication citation audit. All other roles write exclusively to workspace artifacts.
3. **Language Policy**: Write internal artifacts and final reports mainly in **English**, adaptable to Bahasa Indonesia when requested. Preserve primary-source quotes in their **original language** (e.g., Bahasa Indonesia) with an English translation or summary alongside when writing in English.
