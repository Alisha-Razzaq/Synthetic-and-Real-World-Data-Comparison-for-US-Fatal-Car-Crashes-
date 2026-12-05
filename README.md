# How to Run the Notebooks

1. Open Anaconda Navigator and launch Jupyter Notebook from the Anaconda environment at `E:\anaconda3`, where the project packages are installed. If launching Jupyter from PowerShell instead, run:

   ```powershell
   & 'E:\anaconda3\python.exe' -m notebook
   ```

2. In Jupyter, open this project folder, then open `Notebooks`.
3. For each notebook, confirm that the selected kernel is **Python 3 (ipykernel)** from `E:\anaconda3`. The first code cell of Notebook 1 displays the Python executable and checks the required imports.
4. Run the notebooks in order. For each one, select **Kernel > Restart Kernel and Run All Cells** and wait for it to finish before continuing:
   1. `Data_Exploration_And_Processing.ipynb`
   2. `02_Synthetic_Data_Generation.ipynb` (version 2: stratified Gaussian Copula; also writes `Data/combined_accidents.csv`)
   3. `Synthetic_Data_Quality_Evaluation.ipynb`
   4. `04_Scenario_Comparative_and_Advanced_Analysis.ipynb` (Scenarios 1 to 3, comparative analysis, advanced analysis)
5. Notebook 4 also needs `scikit-learn`, `umap-learn` and `jinja2`. Its first cell prints the exact `%pip install ...` command if any is missing. Notebook 2 was run with SDV 2.2.0.
6. If Notebook 1 reports a missing package, run the exact `%pip install ...` command it displays in a notebook cell, restart the kernel, and run the notebooks again in order.
7. To stop Jupyter, return to the PowerShell window and press **Ctrl+C**.

## Outputs

* `Data/synthetic_accidents.csv` and `Data/combined_accidents.csv`: version 2 of the synthetic data and the combined table with `Data_Source`.
* `Data/archive/`: the version 1 synthetic data and the version 1 vs version 2 comparison table, kept for the report.
* `Visualizations/Real`, `Synthetic`, `Combined`, `Comparative`, `Advanced`: figures from Notebook 4. `Visualizations/Quality_Evaluation`: figures from Notebook 3.
* `Tables/`: every comparison table from Notebook 4 as CSV, including `powerbi_dax_reference_stats.csv` for checking the Power BI measures and `figure_index_with_alt_text.csv`.
