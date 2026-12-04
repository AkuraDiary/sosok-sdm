---
id: SMA-papua-conflict-dec-2026-20261204
topic: papua-conflict-dec-2026
review_tier: standard_research
status: PUBLISHED
author_role: social_media_analyst
verified_by: fact_checker
approved_by: lead
humanized: true
language: en
date: 2026-12-04
---

# Social Media Exposure & Shadowban Brief: Papua Conflict (1 to 4 December 2026)

## Executive Suppression & Exposure Summary
- **Visibility Coverage**: `Partial` (X views are observable on target accounts, while likes/replies on several X posts and all Instagram view counts sit behind login walls).
- The three X accounts with baselines show no algorithmic suppression (`EV-037`, `EV-038`, `EV-054`, `EV-056`, `EV-057`, `EV-058`). `@war_noir` (`EV-038` vs `EV-056`) and `@News_jubi` (`EV-037` vs `EV-058`) show above-baseline amplification on breaking posts despite younger ages, while `@ArnoldBelau` (`EV-054` vs `EV-057`) stays within normal views (`[Confidence: HIGH]` on `@war_noir`; `[Confidence: MEDIUM]` on `@News_jubi` and `@ArnoldBelau` with 4 baseline posts each).
- Both Instagram accounts (`@indonesiago.id`, `EV-059` vs `EV-040`; `@humaspoldapapua_`, `EV-060` vs `EV-041`) are capped at **Baseline Unavailable** / **Unattributed Exposure/Engagement Anomaly** (`[Confidence: LOW]`). Instagram's login wall left 1 observable baseline post each and hid all views.
- Five-region Papua telecom and power outages on 2 to 3 Dec 2026 (`EV-015`, `EV-020`, `EV-039`) restrict local posting and reading, creating a physical bottleneck separate from platform moderation.

## Same-Account Baseline vs. Target Post Comparison
| Account / Platform | Target Post (`EV-###`) | Baseline Posts (`EV-###`, 5–10 prior) | Post-Age & Engagement Delta | Visibility Check Method |
| :--- | :--- | :--- | :--- | :--- |
| `@war_noir` (X) | `EV-038` (3 Dec, ~1d): `113,150` views, `417` likes, `70` reposts, `38` replies | `EV-056` (9 Nov posts, 4 to 21d): `5,497` to `30,400` views (median `~11,600`) | **~9.8x** median baseline views and **3.7x** peak baseline at younger age; above-baseline amplification | `tavily_search` + `tavily_extract` (`2026-12-04 12:48 WIB`) |
| `@News_jubi` (X) | `EV-037` (2 Dec, ~2d): `2,484` views, `83` likes, `58` reposts, `1` reply | `EV-058` (4 posts, 3 to 11d): `105` to `1,485` views (`18` likes, `7` reposts on Nov 30) | **1.67x** peak baseline views and **~17 to 24x** typical baseline (`105` to `147` views); sub-tweets walled | `tavily_search` + `tavily_extract` (`2026-12-04 12:49 WIB`) |
| `@ArnoldBelau` (X) | `EV-054` (1 Dec, ~60h: `714` views; 2 Dec, ~48h: `4,656` views; 4 Dec: walled) | `EV-057` (4 posts, 11 to 85d): `353` to `9,668` views (`672` likes on Nov 22 peak) | Within historical variance; 2 Dec beats 3 of 4 older baseline posts. Target likes/reposts walled | `tavily_search` + `tavily_extract` (`2026-12-04 12:47–12:49 WIB`) |
| `@indonesiago.id` (IG) | `EV-040` (3 Dec carousel): metrics and slides walled | `EV-059` (1 observable post, 21d: `161` likes, `3` comments; 5+ walled) | **Baseline Unavailable**: `<5` baseline posts and target metrics walled | `tavily_search` (`2026-12-04 12:48 WIB`) |
| `@humaspoldapapua_` (IG) | `EV-041` (3 Dec Reel, ~21h): `61` likes, `0` comments (views walled; 2 Dec post walled) | `EV-060` (1 observable post, 22d: `14` likes; 4 posts and all views walled) | **Baseline Unavailable**: target likes exceed 1 older post (`61` vs `14`), `<5` baseline posts, zero views | `tavily_search` (`2026-12-04 12:48 WIB`) |
| Unbaselined X / IG (`EV-051`, `EV-052`, `EV-053`, `EV-055`) | `EV-051` (`@VeronicaKoman`, `52,951` views); `EV-052`, `EV-053` walled; `EV-055` (`3,047` IG likes `@hariankompas`) | None captured | High absolute reach on `EV-051` and `EV-055`; no same-account baseline for relative testing | `tavily_search` + `tavily_extract` (`2026-12-04 12:47–12:49 WIB`) |

## Shadowban & Suppression Hypotheses (`SB-##`)
- **`SB-01 (Null Hypothesis: Organic Crisis Amplification & Normal Variance)` (`[Confidence: HIGH]`)**: Breaking conflict video and crisis reporting drove above-baseline reach on X for `@war_noir` (`EV-038` vs `EV-056`) and `@News_jubi` (`EV-037` vs `EV-058`), while `@ArnoldBelau` (`EV-054` vs `EV-057`) stayed inside its established view band. No X telemetry supports shadowbanning.
- **`SB-02 (Physical Infrastructure & Telecom Bottleneck)` (`[Confidence: MEDIUM]`)**: Power cuts and five-region telecom disruptions across Jayapura, Wamena, Sorong, Manokwari, and Nabire on 2 to 3 Dec (`EV-015`, `EV-020`, `EV-039`) can depress local posting and interaction without platform filtering. TelkomGroup denied an intentional shutdown (`EV-020`), an attributed statement without an independent audit.
- **`SB-03 (Login-Wall Observability Gap / Unattributed Instagram Anomaly)` (`[Confidence: LOW]`)**: Login walls on Instagram (`EV-059`, `EV-060`) and parts of X (`EV-052`, `EV-053`, `EV-054`) block view counts, carousel metrics (`EV-040`), and `>=5` comparable baseline posts. Instagram findings remain **Unattributed Exposure/Engagement Anomaly** / **Baseline Unavailable**.

## Advisory Follow-Up Queries (For Lead)
- **For `Collector` (via Lead)**:
  1. Capture authenticated Instagram metrics (`>=5` baseline posts, views, `EV-040`/`EV-041`) for `@indonesiago.id` (`EV-059`) and `@humaspoldapapua_` (`EV-060`), plus walled X metrics for `@konde_co` (`EV-052`), `@indepenSumatera` (`EV-053`), and `@ArnoldBelau` (`EV-054`).
  2. Add 1+ baseline X post each for `@ArnoldBelau` (`EV-057`) and `@News_jubi` (`EV-058`) to reach 5, and pull a 5-post baseline for `@VeronicaKoman` (`EV-051`).
- **For `Red-Team Reviewer`**:
  1. Should `SB-01` drop from `HIGH` to `MEDIUM` confidence because `@ArnoldBelau` and `@News_jubi` have 4 baseline posts instead of 5, even though `@war_noir` has 9 (`EV-056`)?

## Red-Team Critique & Revision Log
- **Cycle 1 Verdict**: `PASS`
- **Notes**:
  1. **Response to Author Query on `SB-01` Confidence (`HIGH` vs. `MEDIUM`)**: Retaining `[Confidence: HIGH]` for `SB-01` as a **null-hypothesis rejection of blanket X shadowbanning** is justified because 0 of 3 baselined X accounts show suppression and `@war_noir` (`EV-038` vs. `EV-056`, `n=9`) shows ~9.8x median amplification; however, the per-account split in the Executive Summary (`HIGH` for `@war_noir`; `MEDIUM` for `@News_jubi` and `@ArnoldBelau` due to `n=4 < 5` baseline posts and login-walled likes/reposts) should be preserved at `Fact Checker` sign-off.
  2. **Cross-Artifact Consistency (`SB-01`–`SB-03` vs. `sentiment_analysis.md` `H-03`)**: `SB-01` aligns with `H-03`: international/exile accounts (`@war_noir`, `@VeronicaKoman`) achieve higher *absolute* reach, while local accounts (`@News_jubi`, `@ArnoldBelau`) show normal or above-baseline *relative* reach on X. Instagram's login-wall cap (`Baseline Unavailable` / `Unattributed Exposure/Engagement Anomaly`, `[Confidence: LOW]`, `SB-03`) is consistent with `sentiment_analysis.md` (`EV-059`, `EV-060`).
  3. **Counter-Evidence & Alternative Explanations**:
     - *Jubi X vs. Web Split (`EV-037`, `EV-050`, `EV-058`)*: `@News_jubi` achieved above-baseline X reach (`2,484` vs. `105–1,485` views), whereas `jubi.id` failed `tavily_extract` (`EV-050`). Any perceived Jubi visibility bottleneck is more plausibly tied to origin web-access/hosting limits or Papua telecom/power outages (`EV-015`, `EV-020`, `EV-039`) than X algorithmic suppression.
     - *Instagram Partial Signal (`EV-060`)*: `@humaspoldapapua_` Dec 3 Reel (`61` likes at `~21h`, `EV-041`) exceeded its 1 observable Nov 12 baseline post (`14` likes at `22d`), cutting against suppression, though `Baseline Unavailable` (`<5` posts, zero views) remains the correct epistemic cap.
  4. **Epistemic Rigor**: Tier C Observational Discourse boundaries are strictly maintained, no unverified individuals are labeled as *buzzers*, and underlying disputed claims (`EV-037`–`EV-041`, `EV-051`–`EV-054`) are not treated as verified fact.

## Pre-Publication Fact-Check Sign-Off
- **Citation Audit Status**: `PASSED`
- **Checked By**: `fact_checker`
- **Audit Notes**: Gate 2 citation audit passed (2026-12-04). All `EV-###` citations (`EV-015`–`EV-060` subset) resolve to `VERIFIED` or `DISPUTED` records in `evidence_log.md` (zero `UNVERIFIED`/`REJECTED` cited as fact). All `SB-01`–`SB-03` hypotheses carry `[Confidence: ...]` tags, per-account X baseline counts (`n=9` for `@war_noir`, `n=4` for `@News_jubi`/`@ArnoldBelau`) and statistics match `EV-056`–`EV-058`, TelkomGroup denial (`EV-020`) is strictly attributed, and Instagram claims (`EV-059`, `EV-060`) are capped at `LOW` confidence / `Baseline Unavailable`.
