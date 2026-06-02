Data can be accessed at the following link 

https://baltravens-my.sharepoint.com/:f:/r/personal/derrick_yam_ravens_nfl_net/Documents/Important%20Ravens/Resumes/Data%20Scientist%202026/Project%20Data/nfl-big-data-bowl-2025?csf=1&web=1&e=ZP4uEH 

Nickel personnel is on the field for roughly half of all NFL run plays. Despite that, most evaluation systems grade run defense as a monolithic skill across all alignments. NRSOE is a tracking-based metric that isolates how well individual slot corners and box safeties perform their run-defense assignments specifically when the defense is in a five-defensive-back package.

The project is structured in two parts:

- **Part I** uses six seasons of play-by-play data (2020–2025) to establish that nickel run defense is a load-bearing pillar of overall defensive quality at the team level.
- **Part II** builds the player-grade tool using NFL Big Data Bowl 2025 tracking data (2022 season, Weeks 1–9), grading 76 slot corners and down safeties on five movement behaviors and three situation-adjusted outcomes.

---

## Repository Structure

```
├── nickel_run_support_over_expected_final.qmd   # Full analysis (Quarto source)
├── nickel_run_support_over_expected_final.html  # Rendered HTML report
├── outputs/
│   ├── nrsoe_player_scores.csv                  # Full rated player scores (76 players)
│   ├── slot_corner_run_support_leaderboard.csv  # Slot/nickel corner leaderboard
│   ├── down_safety_run_support_leaderboard.csv  # Down safety leaderboard
│   ├── NRSOE_Executive_Summary_v2.docx          # 1-page executive summary (non-technical)
│   ├── NRSOE_Technical_Report.docx              # Technical methods report
│   ├── fig_pff_nrsoe.png                        # NRSOE vs. PFF run defense grade scatter
│   ├── fig1_top15_no_grid.png                   # Top 15 leaderboard bar chart
│   ├── nrsoe_quadrant.png                       # Process vs. outcome quadrant
│   └── nrsoe_explosive.png                      # Explosive run prevention scatter
└── README.md
```

---

## Data

The tracking data used in Part II comes from the NFL Big Data Bowl 2025. It is not included in this repository due to file size. You can download it here:

**[NFL Big Data Bowl 2025 Data](https://baltravens-my.sharepoint.com/:f:/r/personal/derrick_yam_ravens_nfl_net/Documents/Important%20Ravens/Resumes/Data%20Scientist%202026/Project%20Data/nfl-big-data-bowl-2025?csf=1&web=1&e=ZP4uEH)**

Once downloaded, place all files in a directory called `data/` at the root of the repository:

```
├── data/
│   ├── tracking_week_1.csv
│   ├── tracking_week_2.csv
│   ├── ...
│   ├── tracking_week_9.csv
│   ├── plays.csv
│   ├── players.csv
│   ├── games.csv
│   └── tackles.csv
```

The Part I play-by-play data is pulled automatically at runtime via the `nflreadpy` package and does not require a separate download.

---

## Reproducing the Analysis

### Requirements

```bash
pip install pandas numpy scipy scikit-learn statsmodels matplotlib nflreadpy
```

### Running

The analysis is written as a Quarto document. To render it end to end:

```bash
quarto render nickel_run_support_over_expected_final.qmd
```

This will regenerate the HTML report and all output figures. The data directory must be in place before rendering (see above). By default the pipeline looks for tracking files at `data/tracking_week_{n}.csv`. You can override the path by setting the environment variable:

```bash
export BDB_DATA_DIR=/path/to/your/data
quarto render nickel_run_support_over_expected_final.qmd
```

Alternatively, the `.qmd` file can be opened and run cell-by-cell in VS Code with the Quarto extension or in Jupyter via `jupytext`.

---

## Key Results

| Archetype | Top Player | NRSOE |
|---|---|---|
| Down Safety | Kamren Curl | +1.97 |
| Down Safety | Vonn Bell | +1.75 |
| Down Safety | Kyle Dugger | +1.63 |
| Slot/Nickel Corner | Mike Hilton | +1.41 |
| Slot/Nickel Corner | Roger McCreary | +0.97 |
| Slot/Nickel Corner | Michael Carter | +0.83 |

NRSOE correlates positively with PFF run defense grades (Pearson r = 0.231, p = 0.058, n = 68). The moderate correlation is expected and by design: PFF grades reflect all run-defense alignments, not slot contexts exclusively. The divergence between the two is the metric's primary use case.

---

## Metric Construction

NRSOE is a reliability-weighted blend of four components:

| Component | Weight | Source |
|---|---|---|
| Process score | ~53% | Tracking traits: trigger speed, closing, leverage, block defeat, finish |
| Run stop over expected | ~28% | Residual from situation model (down, distance, formation, run concept, box count) |
| EPA over expected | ~10% | Residual from Stage 1 OLS model |
| Explosive prevention | ~9% | Residual from Stage 1 logistic model |

Weights are derived from split-half reliability estimation rather than set by hand. Process dominates because tracking-derived movement behaviors are more stable at single-season sample sizes than play-outcome residuals. All components are shrunk toward the population mean via empirical-Bayes before blending.

---

## Limitations

- **Sample window:** 2022 season, Weeks 1–9 only. Year-over-year stability is untested.
- **Block defeat geometry:** Approximated using nearest-blocker distance rather than charted gap assignments.
- **No interior/edge run split:** Run direction is controlled in the situation model but process features are not yet computed separately by run type.
- **Scheme context:** Trigger speed is not adjusted for pre-snap shell. Players in two-high or RPO-heavy systems may show lower trigger scores that reflect coaching rather than instinct.

---

## Additional Work

This project is part of a broader research portfolio submitted with my application. Related work includes:

- **Bayesian Personnel Optimizer** — a three-stage Bayesian hierarchical model that prescribes base, nickel, or dime coverage based on EPA outcomes, offensive tendencies, and game context. Improved on an XGBoost baseline by 6.9 percentage points in play type accuracy and 22.8% in run EPA RMSE.
- **WR Contract Comp Engine** — a deployed Streamlit tool benchmarking receivers against 475 cap-adjusted signing events using LASSO regression and weighted similarity scoring.
