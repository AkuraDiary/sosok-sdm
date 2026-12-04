# Multi-Agent Research Workflow & Standards (v1)

This document defines the orchestration protocol, research tiers, fact-checking standards, IMRaD analytical methodology, and output rules for the workspace.

**Execution Runtime (v1)**: Markdown guidelines and role prompts executed via Antigravity subagents (isolated agent sessions spawned per role).

---

## 1. Research Tiers & Resource Scaling

A **5-agent single-instance run (`Standard Research`) is the default**. `Lead` selects the tier at intake using the criteria below:

| Tier | Active Agents | Role Breakdown | Selection Criteria | `review_tier` Tag |
| :--- | :---: | :--- | :--- | :--- |
| **Quick Review** | 4 | 1 Lead, 1 Collector, 1 Fact Checker, 1 Analyst (no Red-Team Reviewer) | Single-event fact check, breaking-news verification, or narrow factual lookup requiring fast turnaround. | `quick_review` |
| **Standard Research (Default)** | 5 | 1 Lead, 1 Collector, 1 Fact Checker, 1 Analyst, 1 Red-Team Reviewer | Default for socio-political analysis, hypothesis synthesis, and contested events. | `standard_research` |
| **Deep Research** | 8–12 | 1 Lead, 2–3 Collectors, 2–3 Fact Checkers, 2 Analysts, 1–2 Red-Team Reviewers | Multi-actor conflicts, longitudinal studies, or high-dispute topics with large primary and academic corpora. | `deep_research` |

### Deep Research Partitioning & Single-Writer Rules
- **Lead remains capped at 1** across all tiers to prevent split-brain tasking.
- **Collectors** are partitioned by source domain (e.g., Collector 1: Indonesian news & official records; Collector 2: NGO/think-tank reports; Collector 3: academic literature).
- **Analysts** are partitioned by report section (e.g., Methods/Results vs. Discussion), with **Lead** performing the single-writer merge into `research_report.md`.
- **Stateless Collection**: `Collector` instances are invoked statelessly per request so hypotheses from `Analyst` or `Red-Team Reviewer` do not leak across contexts.

---

## 2. End-to-End Execution Lifecycle

1. **Intake & Scoping (`Lead`)**:
   - Translates user intent into a scoped research brief, selects the research tier, and initializes `knowledge_base/<topic>/evidence_log.md` and `knowledge_base/<topic>/research_report.md` from [templates/evidence_log.md](templates/evidence_log.md) and [templates/research_report.md](templates/research_report.md).
2. **Collection (`Collector`)**:
   - Gathers primary records, news, NGO reports, and academic papers; logs every item with status `UNVERIFIED` and assigned `EV-###` IDs.
3. **Input Fact-Checking Gate (`Fact Checker`)**:
   - Evaluates each `UNVERIFIED` entry using the source-tier rules in Section 3 and updates status to `VERIFIED`, `DISPUTED`, or `REJECTED`.
   - If core evidence is `REJECTED`, `Fact Checker` triggers targeted re-collection by `Collector`.
4. **IMRaD Synthesis (`Analyst`)**:
   - Drafts `research_report.md` using only `VERIFIED` and `DISPUTED` records (citing `EV-###` inline), following Section 4 (IMRaD) and Section 5 (`humanizer` skill).
5. **Adversarial & Method Critique (`Red-Team Reviewer`)** *(skipped in `Quick Review`)*:
   - Reads the draft `research_report.md` and `evidence_log.md` in an isolated context.
   - Issues `PASS`, `REVISE` (capped at **2 revision cycles**), or `DEADLOCK` (escalated to `Lead` after 2 cycles).
6. **Pre-Publication Citation Audit (`Fact Checker`)**:
   - Audits every factual assertion in the final `research_report.md` draft to verify it carries a valid `EV-###` ID, accurately reflects the underlying `VERIFIED`/`DISPUTED` record, and preserves caveats.
   - Any unverified claim or misattribution bounces back to `Analyst` before sign-off.
7. **Final Sign-Off & Delivery (`Lead`)**:
   - Resolves any `DEADLOCK` deterministically by publishing both competing hypotheses as `DISPUTED` with their supporting `EV-###` IDs.
   - Marks `research_report.md` as `PUBLISHED` and delivers the final response (with `humanizer` applied) to the user.

---

## 3. Fact-Checking Standard & Epistemic Rules

### Verification States
- `UNVERIFIED`: Newly collected raw material; cannot be cited as fact.
- `VERIFIED`: Confirmed per the source-tier rules below.
- `DISPUTED`: Credible sources conflict; both sides and their provenance must be recorded.
- `REJECTED`: Fabricated, misattributed, or contradicted by primary evidence; excluded from factual claims.

### Indonesian Source Tiers & State-Transition Rules
- **Tier A (Primary & Peer-Reviewed)**: Indonesian laws/regulations, Badan Pusat Statistik (BPS), Komisi Pemilihan Umum (KPU), Mahkamah Konstitusi (MK) rulings, official government/court datasets, and peer-reviewed academic journals.
  - *Rule*: 1 Tier A source suffices for `VERIFIED` on objective records/data. Official political or party statements are `VERIFIED` **only as attributed statements** (`Actor X stated Y`), never as objective truth of the underlying claim.
- **Tier B (Established Secondary)**: Credible national/international journalism (e.g., investigative desks) and recognized NGOs/think tanks.
  - *Rule*: Requires **at least 2 independent Tier B sources with distinct reporting chains** to reach `VERIFIED`. Syndicated wire copy (such as Antara republished across multiple portals) counts as **1 source**, not 2.
- **Tier C (Unverified Secondary)**: Local press releases, partisan outlets, anonymous commentary, or social media.
  - *Rule*: Cannot reach `VERIFIED` alone. Must be corroborated by Tier A or Tier B; otherwise marked `DISPUTED` or `REJECTED`.

### Mandatory Provenance Fields
Every `evidence_log.md` row must include: `EV-###` ID, Claim/Data Summary, Source Title, Author/Publisher, Publication Date (`YYYY-MM-DD`), Access Date (`YYYY-MM-DD`), Canonical URL or DOI, Source Tier (`A | B | C`), Attribution vs. Fact classification, Status (`UNVERIFIED | VERIFIED | DISPUTED | REJECTED`), and Verification Notes.

---

## 4. IMRaD & Social Research Methodology

All `Analyst` reports must separate empirical observation from interpretation using IMRaD:
- **Introduction**: Research question, socio-political context in Indonesia, and scope/time window.
- **Methods**: Search strategy, source selection criteria, and analytical framework (e.g., process tracing, stakeholder mapping, framing analysis).
- **Results**: Empirical findings strictly grounded in `EV-###` citations (`VERIFIED` and `DISPUTED` only). No ungrounded speculation.
- **Discussion & Competing Hypotheses**: Interpretation, causal hypotheses, limitations, and explicit counter-hypotheses surfaced by `Red-Team Reviewer`.

---

## 5. Mandatory `humanizer` Skill & Final Delivery Rules

1. **Applying `humanizer`**: Every time `Analyst` synthesizes hypotheses or ideas—and when `Lead` prepares the final user-facing output—the agent **must** read and apply `/Users/asthiseta/.gemini/config/skills/humanizer/SKILL.md` to strip AI writing tells (not-X-but-Y contrasts, forced triads, stock AI words, inflated claims, bold-label filler) without changing factual meaning, caveats, or `EV-###` citations. Set `humanized: true` in `research_report.md` frontmatter once applied.
2. **Final Output Ownership**: Only **Lead** delivers the final response to the user, and only after `Fact Checker` passes the pre-publication citation audit. All other roles write exclusively to workspace artifacts.
3. **Language Policy**: Write internal artifacts and final reports mainly in **English**, adaptable to Bahasa Indonesia when requested. Preserve primary-source quotes in their **original language** (e.g., Bahasa Indonesia) with an English translation or summary alongside when writing in English.
