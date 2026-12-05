# Real vs Synthetic Crash Data

How well can synthetic data stand in for real data? This project generates a synthetic copy of 67,286 US fatal crash records. It then puts the real, synthetic and combined data through the same analysis to see what survives and what doesn't.

## Data

US NHTSA Fatality Analysis Reporting System (FARS), accident files for 2015 and 2016. Each row is one fatal crash: 9 numerical columns (vehicle, occupant, pedestrian, fatality and drunk-driver counts, plus date parts) and 16 categorical ones (state, road class, light, weather, crash type, time of day).

## Method

1. **Clean** the raw files and add derived features: season, time-of-day period, fatality category.
2. **Generate** synthetic data with a **stratified Gaussian Copula** (SDV), fitting one model per time-of-day × rural/urban × weekday/weekend group:
   - Count columns are encoded in numeric order, so the model knows 3 is more than 2.
   - Crash event, collision manner and single/multi-vehicle are modelled as one joint column.
   - Rows that break crash logic are rejected and the rest are reweighted, so every row is a crash that could really happen.
3. **Evaluate** the synthetic data with KS, Wasserstein and Jensen–Shannon distances, correlation and Cramér's V comparisons, crash-logic checks and an exact-copy check.
4. **Analyse** three datasets side by side (Real, Synthetic, Combined): univariate, bivariate, multivariate and time trends.
5. **Advanced analysis:**
   - Pearson and Spearman correlation
   - PCA, UMAP and t-SNE
   - K-Means clustering
   - Feature importance (train on synthetic, test on real)
   - Isolation Forest anomaly detection
   - A real-vs-synthetic classifier

## Key results

| Measure | Real | Synthetic v1 (plain copula) | Synthetic v2 (stratified) |
|---|---|---|---|
| Vehicles × occupants correlation | 0.67 | 0.32 | 0.64 |
| Saturday ÷ Tuesday crashes | 1.45 | 1.02 | 1.47 |
| California share of crashes | 9.9% | 1.9% | 9.8% |
| Rows breaking crash logic | 0.12% | 42.5% | 0.11% |
| Urban − rural pedestrian gap | 21 pp | 6 pp | 22 pp |
| Drunk-driver model AUC, tested on real | 0.82 | 0.71 | 0.77 |
| Real vs synthetic classifier AUC (0.5 = indistinguishable) | – | 0.98 | 0.90 |

**Verdict:** version 2 can stand in for real data for summaries, category shares, trends and the main relationships, with zero exact copies of real rows. It still under-produces the largest pile-ups and multi-fatality crashes, and it flattens the late-night drunk-driving peak. Extreme-event analysis and final models should use real data. Combining real and synthetic data doubles the row count but adds no new information, so it gives false precision.

## Structure

```
Data/
  cleaned_real_accidents.csv      cleaned real data
  synthetic_accidents.csv         synthetic data (v2)
  combined_accidents.csv          both, with a Data_Source column
  archive/                        v1 synthetic data and the v1 vs v2 comparison
Notebooks/
  Data_Exploration_And_Processing.ipynb
  02_Synthetic_Data_Generation.ipynb
  Synthetic_Data_Quality_Evaluation.ipynb
  04_Scenario_Comparative_and_Advanced_Analysis.ipynb
Visualizations/                   figures by scenario (Real, Synthetic, Combined, Comparative, Advanced)
Tables/                           every comparison table as CSV
```

## Run it

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn sdv==2.2.0 umap-learn jinja2 jupyter
jupyter notebook
```

Run the notebooks in the order listed above. Every random step uses seed 42, so a rerun with the same library versions reproduces the same synthetic data.

## Accessibility

Every chart uses the colour-blind-safe Okabe-Ito palette, and each dataset also has its own hatch, marker and line style, so no chart depends on colour alone. Every figure comes with alt text, saved in `Tables/figure_index_with_alt_text.csv`.

## Built with

Python, pandas, Seaborn, Matplotlib, SciPy, scikit-learn, SDV, UMAP
