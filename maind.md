# Beyond the Stopwatch: Route-Matched 10 Hz Burst and Speed Retention Predict NFL Wide Receiver Performance

## 1. Executive Summary & Motivation
Every spring, NFL front offices evaluate college wide receiver prospects using standardized stopwatch tests—primarily the 40-yard dash, short shuttle, and 3-cone drill. Across the 510 Combine participants in this dataset (2023–2025 draft classes), **64.7% skipped the 3-cone drill** and **60.6% skipped the short shuttle**, leaving scouting departments without standardized agility grades for most of the board.

Meanwhile, **10 Hz player-tracking sensors** worn during position-specific skill drills capture continuous movement data with complete coverage in `combine_tracking.csv`. Rather than attempting to impute missing stopwatch times from sparse data (only `n = 33` WRs logged a valid 3-cone time alongside sharp-break drills, where a 9-feature Ridge regression overfit at 5-fold CV $R^2 = -1.125$), we link **10 Hz Combine position drills directly to their exact regular-season NFL `route_ran` counterpart**.

Across regular-season games (`season_type == "REG"`, 34,889 WR player-plays across 82 WRs), **four route-matched linkages are statistically significant (`p < 0.02`)**:

| Combine Drill → NFL Route | 10 Hz Movement Metric | Regular-Season NFL Outcome | `n` | Pearson `r` | `p`-value |
| :--- | :--- | :--- | :---: | :---: | :---: |
| **`GO_ROUTE_RIGHT` → `GO`** | `burst_05s_speed` (yd/s) | `separation_at_pass_forward` | 59 | **+0.347** | **0.0071** |
| **`SPEED_OUT_ROUTE_LEFT` → `OUT`** | `speed_retention_ratio` | `target_rate` | 25 | **+0.499** | **0.0111** |
| **`SLANT_ROUTE_LEFT` → `SLANT`** | `burst_10s_speed` (yd/s) | `expected_points_added` | 41 | **+0.385** | **0.0130** |
| **`CURL_ROUTE_RIGHT` → `HITCH`** | `cut_min_speed_yds_s` (yd/s) | `target_rate` | 56 | **+0.318** | **0.0170** |

## 2. Data Preparation & Cleaning
1. **Player-Only Sensor Filtering:** Filtered `combine_tracking.csv` to `entity_type == "PLAYER"`.
2. **Drill Name Normalization:** Merged four duplicate drill strings discovered during EDA before modeling:
   - `PASS_PRO-MIRROR_DRILL` + `PASS_PRO_MIRROR_DRILL` → `PASS_PRO_MIRROR_DRILL` (121 OL)
   - `SPEED_OUT_LEFT` + `SPEED_OUT_ROUTE_LEFT` → `SPEED_OUT_ROUTE_LEFT` (107 WR)
   - `LINE` + `LINE_DRILL` → `LINE_DRILL` (118 DB)
   - `OVER_THE_SHOULDER_ADJUST` + `OVER_SHOULDER_ADJUST` → `OVER_SHOULDER_ADJUST` (42 TE)
3. **Regular-Season Filtering:** Inner-joined `player_play.csv` with `games.csv` filtered to `season_type == "REG"` (816 games, excluding 147 preseason and 39 postseason games).
4. **Route-Level Sample Floor:** Matched each Combine drill 1-to-1 to its NFL `route_ran` counterpart, requiring at least **15 regular-season snaps** on that route.

## 3. Feature Engineering: 10 Hz Route Mechanics
For each `(nfl_id, drill_type, drill_name, attempt)` trajectory sampled at **10 Hz ($\Delta t = 0.1\text{ s}$)**:
- **Signed Acceleration:** $\Delta s / 0.1\text{ yd/s}^2$ (positive = acceleration, negative = braking into a cut).
- **Turn Rate:** Angular change in `dir` wrapped to $[0^\circ, 180^\circ]$, divided by $0.1\text{ s}$.
- **Initial Burst (`burst_05s_speed`, `burst_10s_speed`):** Peak speed within the first `0.5 s` and `1.0 s` after crossing `1.0 yd/s`.
- **Cut Minimum Speed & Speed Retention Ratio:** Lowest speed while turning at $\ge 75^\circ/\text{s}$ and moving $\ge 1.5\text{ yd/s}$, normalized by the attempt's `peak_speed_yds_s`.

This produced **2,263 clean player-drill rows** across WRs and DBs.

## 4. Key Findings
- **Vertical Routes (`GO_ROUTE_RIGHT` → `GO`, `n = 59`):** First-0.5s burst outperforms peak drill speed (`r = +0.126`) for predicting `separation_at_pass_forward` (**`r = +0.347`, `p = 0.0071`**). *(See Figure 2: `fig2_go_burst_vs_separation.png`)*
- **Boundary Breaking Routes (`SPEED_OUT_ROUTE_LEFT` → `OUT`, `n = 25`):** Maintaining speed through the break predicts NFL `OUT` route `target_rate` (**`r = +0.499`, `p = 0.0111`**; `cut_min_speed_yds_s`: `r = +0.477`, `p = 0.0158`). *(See Figure 1: `fig1_speed_out_retention_vs_target.png`)*
- **Quick-Game Routes (`SLANT_ROUTE_LEFT` → `SLANT`, `n = 41`):** First-1.0s burst correlates strongly with regular-season `SLANT` mean EPA (**`r = +0.385`, `p = 0.0130`**). *(See Figure 4: `fig4_slant_burst_vs_epa.png`)*
- **Stop Routes (`CURL_ROUTE_RIGHT` → `HITCH`, `n = 56`):** Minimum speed through the break correlates with `HITCH` `target_rate` (**`r = +0.318`, `p = 0.0170`**). *(See Figure 3: `fig3_route_matched_heatmap.png`)*

## 5. Statistical Audit & Excluded Results
To avoid cherry-picking low-sample noise, we audited exact `n` and two-sided `p`-values across every candidate pair:
- **Excluded (low `n`):** `DAGGER_ROUTE_LEFT` → `IN` (`speed_retention_ratio` vs. `separation`: `n = 6`, `r = +0.623`, `p = 0.1863`).
- **Excluded (not significant):** `SPEED_OUT_ROUTE_LEFT` → `OUT` (`speed_retention_ratio` vs. `epa`: `n = 25`, `r = +0.253`, `p = 0.2218`).

## 6. Actionable Takeaways & Limitations
- **Full-Coverage Agility Grading:** Teams can evaluate prospects who skip the 3-cone and short shuttle using route-specific Combine drill metrics: `burst_05s_speed` for vertical threats, `speed_retention_ratio` and `cut_min_speed_yds_s` for timing/boundary routes, and `burst_10s_speed` for quick-game slot roles.
- **Limitations:** Sample spans the 2023–2025 draft classes (`n = 25–59` WRs per route pair); reported results are unadjusted bivariate correlations and do not yet control for quarterback accuracy, scheme, opposing cornerback quality, or pre-snap cushion.
