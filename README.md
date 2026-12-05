# Machine Learning Case Studies: Regression & Clustering

College assignment with two independent case studies. Each case has its own folder with its own data, notebook, outputs and report. One virtual environment at the root is shared by both.

| Case | Topic | Method | Status |
|---|---|---|---|
| **Case 1** | What drives a graduate's starting salary? | Linear regression (OLS) | Complete |
| **Case 2** | Who are our customers? | K-means clustering | To do |

---

## Project Structure

```
ml-case-studies/
├── venv/                              # shared virtual environment (do not submit)
├── requirements.txt                   # package list for both cases
├── .gitignore                         # files Git should not track (venv, caches, secrets)
├── README.md                          # this file
│
├── case1_regression/
│   ├── data/
│   │   └── case1_placement_ctc.csv    # 300 graduates (put the dataset here)
│   ├── case1_regression.ipynb         # full analysis, Q1 to Q11
│   ├── outputs/
│   │   ├── figures/                   # charts (auto-created by the notebook)
│   │   └── tables/                    # result tables as CSV (auto-created)
│   └── report/
│       └── case1_report.docx          # final write-up
│
└── case2_clustering/
    ├── data/
    │   └── case2_customers.csv
    ├── case2_clustering.ipynb
    ├── outputs/{figures,tables}/
    └── report/
```

---

## Run This Project After Cloning

Follow these steps in order. They work on a fresh computer with nothing set up except Python and Git.

### Step 1: Check the prerequisites

```bash
python --version     # should be 3.9 or newer (use python3 on Mac/Linux if needed)
git --version        # any recent version
```

If either command fails, install it first: Python from python.org (tick "Add Python to PATH" on Windows) and Git from git-scm.com.

### Step 2: Clone the repository

```bash
git clone <your-repository-url>
cd ml-case-studies
```

Replace `<your-repository-url>` with the HTTPS link from the green **Code** button on GitHub. If your folder name is different, `cd` into that folder instead.

### Step 3: Create a virtual environment

The `venv/` folder is not stored in Git, so you create it yourself. Run this from the project root:

```bash
python -m venv venv
```

### Step 4: Activate the virtual environment

| OS | Command |
|---|---|
| Windows (CMD) | `venv\Scripts\activate` |
| Windows (PowerShell) | `venv\Scripts\Activate.ps1` |
| Mac / Linux | `source venv/bin/activate` |

You should now see `(venv)` at the start of your terminal line.

If PowerShell blocks the script, run this once and try again:
```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

### Step 5: Install the dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Check that everything installed:
```bash
python -c "import pandas, numpy, matplotlib, scipy, seaborn, statsmodels, sklearn; print('All good')"
```

### Step 6: Register the Jupyter kernel

This lets the notebook use the packages you just installed instead of your system Python.

```bash
python -m ipykernel install --user --name=ml-case-studies
```

### Step 7: Check that the dataset is present

```bash
# Windows
dir case1_regression\data

# Mac / Linux
ls case1_regression/data
```

You should see `case1_placement_ctc.csv`. If the file is missing (for example, the data is kept out of Git), copy it into `case1_regression/data/` before continuing.

### Step 8: Open and run the notebook

Move into the case folder first, because the notebook uses relative paths like `data/...`:

```bash
cd case1_regression
jupyter notebook case1_regression.ipynb
```

In the browser tab that opens:

1. Select the kernel: **Kernel > Change kernel > ml-case-studies**
2. Run everything: **Kernel > Restart & Run All**
3. Wait for all cells to finish (usually under a minute).

VS Code users can open the folder instead, open the `.ipynb` file, click **Select Kernel** (top right), choose the `venv` interpreter, and press **Run All**.

### Step 9: Find the results

| What | Where |
|---|---|
| Charts (PNG) | `case1_regression/outputs/figures/` |
| Result tables (CSV) | `case1_regression/outputs/tables/` |
| Interpretations and recommendations | Inside the notebook (fill in the marked cells) |

The `outputs/` folders are created automatically if they do not exist.

### Step 10: Leave the environment when finished

```bash
deactivate
```

Next time, you only need to repeat **Step 4** (activate) and **Step 8** (open the notebook).

### Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: No module named 'statsmodels'` (or any package) | The notebook is using the wrong kernel. Select **ml-case-studies** (Step 8), and confirm `(venv)` was active during Step 5. |
| `FileNotFoundError: data/case1_placement_ctc.csv` | You launched Jupyter from the wrong folder, or the CSV is missing. Run `cd case1_regression` first and check Step 7. |
| `python` is not recognized | Use `python3` (Mac/Linux) or `py` (Windows), or reinstall Python with "Add to PATH" ticked. |
| Kernel `ml-case-studies` not in the list | Repeat Step 6 with the virtual environment active, then restart Jupyter. |
| PowerShell says scripts are disabled | Run the `Set-ExecutionPolicy` command shown in Step 4. |
| Plots do not appear | Make sure the first cell ran without errors, and restart the kernel with **Restart & Run All**. |

---

## Creating the Project From Scratch (author only)

Skip this section if you cloned the project. Use it only if you are building the folder yourself for the first time. Run these from the **root** folder (`ml-case-studies/`).

```bash
# 1. Create the virtual environment
python -m venv venv

# 2. Activate it
#    Windows (CMD):        venv\Scripts\activate
#    Windows (PowerShell): venv\Scripts\Activate.ps1
#    Mac / Linux:          source venv/bin/activate

# 3. Install the packages
pip install pandas numpy matplotlib scipy seaborn statsmodels scikit-learn jupyter ipykernel

# 4. Register the environment as a Jupyter kernel
python -m ipykernel install --user --name=ml-case-studies

# 5. Save the versions for reproducibility
pip freeze > requirements.txt
```

To recreate the environment later: `pip install -r requirements.txt`

---

## How to Run Case 1

1. Place `case1_placement_ctc.csv` inside `case1_regression/data/`.
2. Open the notebook **from inside its folder** so the relative paths work:
   ```bash
   cd case1_regression
   jupyter notebook case1_regression.ipynb
   ```
3. Choose the kernel **ml-case-studies** (Kernel > Change kernel).
4. Run all cells in order (Kernel > Restart & Run All).
5. Charts are saved to `outputs/figures/` and tables to `outputs/tables/`.
6. Fill in the *"Your interpretation"* cells after each section, and replace the `...` in the Q11 recommendations with your own numbers.

---

## What Case 1 Covers

| Section | Task | Main tool | Saved output |
|---|---|---|---|
| Step 0 | Load data, quality checks | pandas | n/a |
| Q1 | Mean, median, SD, range, skewness of CTC | pandas | `q1_ctc_summary.csv`, histogram and boxplot |
| Q2 | Outliers by 1.5 x IQR, with and without sensitivity check | pandas, statsmodels | n/a |
| Q3 | Correlation with CTC | `df.corr()` | `q3_correlation_matrix.csv`, heatmap |
| Q4 | Average CTC by specialization | `groupby` | `q4_ctc_by_specialization.csv`, charts |
| Q5 | Simple regression: CTC ~ CGPA | statsmodels OLS | scatter with fitted line |
| Q6 | Multiple regression (Marketing baseline) | statsmodels formula API | `q6_regression_coefficients.csv` |
| Q7 | Standardized coefficients and ranking | z-scored OLS | `q7_standardized_coefficients.csv`, bar chart |
| Q8 | Multicollinearity | VIF | `q8_vif_table.csv` |
| Q9 | Prediction with 95% prediction interval, effect of a 3rd internship | `get_prediction` | n/a |
| Q10 | 75/25 split (`random_state=7`), compared with a mean baseline | scikit-learn | `q10_validation_comparison.csv`, actual vs predicted |
| Bonus | Residual diagnostics | matplotlib, scipy | residual plots |
| Q11 | Three recommendations | written | n/a |

---

## Key Methodology Notes

- **Baseline category:** Marketing is the reference specialization in every model. Specialization coefficients are read as "difference from Marketing, all else equal".
- **Prediction vs confidence interval:** Q9 reports the *prediction* interval (`obs_ci`) for one individual student, which is wider than the confidence interval for the average student.
- **Standardized coefficients (Q7):** the target and numeric predictors are z-scored so variables measured in different units can be ranked. Specialization dummies are left unscaled.
- **Baseline model (Q10):** always predicts the *training* mean, so the test comparison is fair.
- **Outliers (Q2):** flagged by the IQR rule but not removed automatically. The notebook shows who they are and re-fits the model without them to check whether conclusions change.

## Limitations

- One batch of 300 graduates, so results may not generalize to other years or colleges.
- The model is linear and finds associations, not proven causal effects.
- Factors such as college brand, city or interview performance are not in the data.

---

## Submission Checklist

- [ ] Notebook runs top to bottom without errors
- [ ] All *"Your interpretation"* cells are filled in
- [ ] Q11 recommendations use your own numbers
- [ ] `outputs/` figures and tables are generated
- [ ] Report written in `report/`
- [ ] `venv/` **excluded** from the zip and from Git (`.gitignore` handles Git; recreate with `requirements.txt`)
- [ ] `requirements.txt` is up to date (`pip freeze > requirements.txt` from the active venv)
