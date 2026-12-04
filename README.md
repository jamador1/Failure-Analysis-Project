# Fatigue Crack Growth Rate Prediction

**MECH 509/698 — Failure Analysis | Phase III Final Project**

This project uses fracture-mechanics relationships and machine learning to predict fatigue crack growth rate (da/dN) from stress intensity factor range (ΔK) and available experimental descriptors. It compares a Paris-law baseline, Ridge regression, monotone XGBoost, and unconstrained XGBoost. A second experiment investigates the effect of adding ASTM A572 Grade 50 measurements from a supplementary Mendeley dataset.

The notebooks are designed for **Google Colab** and contain their own Python regression engine. No local Python installation, GPU, or MATLAB installation is required to run the two main notebooks with the supplied data.

## 1. Repository organization

Keep the following files at the repository root for compatibility with the existing notebook input cells. The `docs/`, `results/`, and `archive/` directories are suggested locations for supporting files; they are not required by the main analysis code.

```text
fatigue-crack-growth/
├── README.md
├── FCGR_PhaseIII_DatabaseOnly_Colab.ipynb
├── FCGR_Mendeley_Controlled_Before_After_Colab.ipynb
├── Database.xlsx
├── Mendeley_A572_CAL_Provisional_FCGR.csv
├── FCGR_DatabaseOnly_Results (2).zip
├── FCGR_PhaseIII_Mendeley_Supplement_Colab.ipynb  # optional
├── Exported_CSV.zip                             # optional
├── Mendeley_A572_Conversion_Audit.csv            # optional
├── docs/
│   ├── FCGR_Final_Project_Report_5S.docx
│   ├── FCGR_PhaseIII_Syllabus_Aligned_Presentation.pptx
│   └── FCGR_PhaseIII_Syllabus_Aligned_Speaker_Script.docx
├── results/
│   └── FCGR_Mendeley_Before_After_Results.zip
└── archive/                                     # optional older versions
```

The repository name is an example. The filenames above match the project files. Keep **only one** `FCGR_DatabaseOnly_Results*.zip` at the working directory root when running the comparison notebook. It selects the first matching archive containing `run_manifest.json`, rather than asking which run to use. Keep older or newly regenerated baseline archives in a separate folder.

Before publishing data, course materials, or research articles to a public repository, confirm that redistribution is permitted. If a source cannot be redistributed, provide its original citation and acquisition instructions instead. Users can upload the required data directly into Colab as described below.

## 2. Choose a notebook

| Notebook | Purpose | Required inputs |
|---|---|---|
| `FCGR_PhaseIII_DatabaseOnly_Colab.ipynb` | Rebuild the primary model, evaluate independent experiments and unseen conditions, and export the baseline results. | `Database.xlsx` |
| `FCGR_Mendeley_Controlled_Before_After_Colab.ipynb` | Reconstruct baseline models and compare against models augmented with Mendeley data using fixed validation groups. | `Database.xlsx`, `Mendeley_A572_CAL_Provisional_FCGR.csv`, `FCGR_DatabaseOnly_Results (2).zip` |
| `FCGR_PhaseIII_Mendeley_Supplement_Colab.ipynb` | Optional historical baseline notebook with appended raw-data conversion cells. | `Database.xlsx`, `Exported_CSV.zip` |

**Recommended first run:** open the controlled before-and-after notebook if the archived baseline is supplied. It refits the baseline itself using the saved split and hyperparameters; you do not need to rerun the full baseline notebook first. Run the database-only notebook separately to reproduce the primary analysis and its unseen-material/environment tests.

Do not use the earlier unified/S355 notebooks for the final comparison. The separate S355 workbook overlaps with `Database.xlsx`; including it again would duplicate observations.

## 3. Open a notebook in Google Colab

1. Sign in at [Google Colab](https://colab.research.google.com/).
2. Select **File → Open notebook → GitHub** (or use the GitHub tab in the notebook-opening dialog).
3. Enter the GitHub repository URL, select the correct branch, and open the desired `.ipynb` file.
4. Select **Connect**. A standard Python CPU runtime is sufficient.
5. Optionally select **File → Save a copy in Drive** to preserve personal changes.

After the repository is published, the maintainer may add direct Colab links using this URL pattern (replace the owner, repository, branch and path):

```text
https://colab.research.google.com/github/OWNER/REPOSITORY/blob/main/FCGR_PhaseIII_DatabaseOnly_Colab.ipynb
https://colab.research.google.com/github/OWNER/REPOSITORY/blob/main/FCGR_Mendeley_Controlled_Before_After_Colab.ipynb
```

Opening a notebook from GitHub does **not** automatically place the other repository files in the Colab runtime. Use one of the following two methods to supply data.

### Method A — Upload the input files (simplest)

Download the required files from the repository (use GitHub's raw/download option for individual files) or from the original data source. Run the notebook's dependency-installation cell followed by its input-loading cell. When prompted, select the required files from your computer. Alternatively, use the Files panel on the left of Colab to upload them to the current working directory (normally `/content`).

For the comparison notebook, upload all three required inputs together if none are already present. **Do not extract the baseline ZIP**; the code reads its contents directly.

### Method B — Clone the GitHub repository (all files available together)

For a public repository that contains the permitted data files, insert a new code cell at the beginning of the notebook and edit the URL below before running it. Run this once per fresh runtime.

```python
!git clone https://github.com/OWNER/REPOSITORY.git /content/fcgr_project
%cd /content/fcgr_project
```

Check that the inputs are present:

```python
from pathlib import Path
print('Working directory:', Path.cwd())
for name in ['Database.xlsx',
             'Mendeley_A572_CAL_Provisional_FCGR.csv',
             'FCGR_DatabaseOnly_Results (2).zip']:
    print(name, 'FOUND' if Path(name).is_file() else 'MISSING')
```

Do not rerun the clone command over an existing nonempty directory. If the repository is private, use authorized GitHub access or Method A; never put credentials or access tokens in a committed notebook. If a file is absent due to redistribution restrictions, upload an authorized copy into the working directory before running the relevant input cell.

## 4. Run the original database analysis

Open `FCGR_PhaseIII_DatabaseOnly_Colab.ipynb`.

1. Run the package installation cell. The notebook installs pandas, openpyxl, scikit-learn, XGBoost, matplotlib, joblib, and tabulate; NumPy is also used by the code. Restart the runtime if Colab requests it, then re-establish the working directory and inputs before continuing.
2. Run **Load `Database.xlsx`**. The notebook uses the `IDs` and `FCGR` worksheets. The `SN` worksheet is not used.
3. Execute the regression-engine cell to define the analysis functions.
4. In **Full validated configuration**, set `DEMO_MODE = False` for the complete analysis. Keep the default seed of 42 and grouped validation settings for reproducibility.
5. Run **Run the end-to-end pipeline** and the remaining cells in order, or use **Runtime → Run all** with the inputs available and the desired mode already set.
6. Review the data audit, model selection, held-out metrics, diagnostic plots, unseen-condition holdouts, permutation importance and sample prediction.
7. Run the final export cell to create and download `FCGR_DatabaseOnly_Results.zip`.

For a short classroom demonstration, `DEMO_MODE = True` reduces the tuning and bootstrap workload and skips unseen-condition stress tests. Its output is `FCGR_DatabaseOnly_DEMO.zip`; it is **not** the reportable full baseline and should not replace the archived comparison input.

### Expected data audit

| Check | Expected value for the original workbook |
|---|---:|
| FCGR rows before Stage II filtering | 18,870 |
| Stage II rows | 15,049 |
| Independent test IDs | 189 |
| Training experiments | 151 |
| Held-out experiments | 38 |
| Held-out measurement rows | 2,363 |

The model target is `log10_da_dN`, with predictions transformed back to mm/cycle. The model uses ΔK in N/mm^(3/2), and the split is made by experiment ID rather than randomly by individual measurement. The default selection criterion is experiment-balanced (macro) log-MAE on training-only grouped cross-validation.

## 5. Run the Mendeley before-and-after comparison

Open `FCGR_Mendeley_Controlled_Before_After_Colab.ipynb`.

1. Install dependencies with the first code cell (this notebook requires scikit-learn >= 1.6).
2. Supply the exact original `Database.xlsx`, the comparison-ready `Mendeley_A572_CAL_Provisional_FCGR.csv`, and `FCGR_DatabaseOnly_Results (2).zip`. Confirm the printed input paths refer to the intended files.
3. Run the embedded single-database regression engine and controlled augmentation functions.
4. Run **Execute both conditions: before and after**. The notebook reads the original training/test IDs, feature schema and model hyperparameters from `run_manifest.json` in the baseline ZIP. It reconstructs the original models rather than loading the archived joblib models.
5. Review the original held-out results, external A572 Test 3 results, comparison plots and interpretation sections.
6. Run **Export all analysis results** to download `FCGR_Mendeley_Before_After_Results.zip`.

### Controlled experimental design

| Condition | Training | Evaluation |
|---|---|---|
| Baseline | 151 original database experiments | Original 38 held-out experiments and A572 Test 3 |
| Augmented | Same 151 experiments + A572 Tests 1 and 2 (39 derived rows) | Exactly the same original holdout and A572 Test 3 (21 derived rows) |

Both conditions use the same model families, frozen hyperparameters, feature schema and evaluation groups. No data from A572 Test 3 are included in training or tuning. Test 3 is an unseen specimen, but it belongs to the same material and study as the two supplementary training specimens. This is not an independent demonstration of transfer to an entirely new material after augmentation.

Compare macro log-MAE (lower is better), log-scale R², original-scale error and the fraction of predictions within a factor of two. The archive also includes paired per-experiment error differences and bootstrap summaries. A negative log-scale R² is possible and indicates worse performance than predicting the evaluation target mean on that scale.

## 6. Optional: regenerate the Mendeley input data

The comparison-ready CSV is supplied with the project. **Skip this section if your goal is simply to reproduce the final comparison.**

The supplementary dataset was exported from MATLAB tables to `Exported_CSV.zip`. The optional `FCGR_PhaseIII_Mendeley_Supplement_Colab.ipynb` contains a final conversion section for three constant-amplitude middle-tension tests. In a separate runtime or working folder, run its dependency cell and appended conversion cell (`# Mendeley A572 Grade 50: guarded constant-amplitude conversion`) with `Exported_CSV.zip` available. The final cell prints a conversion summary, not a completed external model evaluation. The earlier sections repeat the database-only analysis and are not needed just to convert raw data.

The conversion uses inches-to-millimeters, three-point central secant estimates of da/dN, and a finite-width middle-tension stress intensity approximation. The conversion assumes width 50.8 mm, thickness 6.4 mm, and a center-crack half-length convention. The calculated ΔK values remain provisional, particularly for negative stress ratio and the treatment of compressive loading.

**Compatibility warning:** the optional conversion notebook writes the same CSV filename but uses several different column names. Do not overwrite the archived comparison-ready file. If investigating a regenerated copy, rename the output (e.g., `Mendeley_regenerated.csv`) and adapt it in a separate file:

```python
import pandas as pd

df = pd.read_csv('Mendeley_regenerated.csv').rename(columns={
    'Grade': 'grade',
    'Yield_MPa': 'yield_MPa',
    'W_Width_mm': 'width_mm',
    'B_Thickness_mm': 'thickness_mm',
})
df.to_csv('Mendeley_regenerated_compatible.csv', index=False)
```

Check the full schema, units, provenance, positive values, specimen IDs and row counts before using a regenerated file in a **new** comparison. A column rename alone does not prove that the regenerated data match the archived input or that the physical conversion is correct. The optional original conversion cell saves directly under the comparison-ready filename; edit that cell's `to_csv` destination before executing it if using the same directory.

The final comparison expects the following columns (additional columns are allowed):

```text
test_id, deltaK_MPa_sqrt_m, deltaK_N_mm_3_2, dadN_mm_cycle,
grade, R, width_mm, thickness_mm, yield_MPa, UTS_MPa
```

The expected IDs are `A572_CAL_1`, `A572_CAL_2`, `A572_CAL_3`. The supplied CSV also includes `environment` and conversion provenance. The code checks that ΔK in N/mm^(3/2) equals ΔK in MPa√m multiplied by √1000, and requires 39 training and 21 evaluation rows. Variable-amplitude Tests 4–5 and the stiffened box girder are outside the final regression training scope.

## 7. Understand and save the outputs

The notebook output folders are created under the current working directory. Colab runtime storage is temporary; download the ZIP files or copy them to persistent storage before disconnecting.

### Original database outputs

`FCGR_DatabaseOnly_Results/` (full mode):

| File | Contents |
|---|---|
| `run_manifest.json` | Workbook SHA-256, software versions, configuration, train/test IDs, feature schema, hyperparameters |
| `training_group_CV_tuning.csv` | Training-only grouped cross-validation scores |
| `heldout_test_metrics.csv` | Final model performance |
| `heldout_test_predictions.csv` | Actual and predicted crack-growth measurements |
| `unseen_condition_holdouts.csv` | Leave-condition-out stress tests (full mode) |
| `heldout_domain_shift_audit.csv` | Training/test distribution audit |
| `group_permutation_importance.csv` | Exploratory feature importance |
| `DatabaseOnly_actual_vs_predicted.png`, `DatabaseOnly_residuals.png`, `DatabaseOnly_per_test_error.png` | Diagnostic figures |
| `unseen_condition_stress_tests.png` | Out-of-distribution performance plot |
| `FCGR_DatabaseOnly_Trained_Models.joblib` | Serialized fitted model bundle |
| `PhaseIII_Analysis_Report.md` | Generated analysis summary |

### Controlled comparison outputs

`FCGR_Mendeley_Before_After_Results/`:

| File | Contents |
|---|---|
| `before_after_metrics.csv` | Metrics for each model, training condition and evaluation domain |
| `paired_metric_comparison.csv` | Direct differences between baseline and augmentation |
| `before_after_predictions.csv` | Sample-level predictions from both conditions |
| `per_experiment_errors.csv` | Error comparison grouped by specimen |
| `paired_bootstrap_delta.csv` | Uncertainty summaries for paired differences |
| `before_after_comparison.png` | Before-and-after performance figure |
| `comparison_manifest.json` | Input hashes, split and fixed settings |
| `before_after_fitted_models.joblib` | Baseline and augmented fitted models |

Use the archived results for the final report and presentation. Keep new runs separate and compare their manifests before replacing any published results. Never load joblib files from untrusted sources.

## 8. Reproducibility and troubleshooting

The supplied archived comparison used `FCGR_DatabaseOnly_Results (2).zip`. The original workbook and processed CSV were checked against the archived comparison manifest when preparing this README. To verify your local inputs in Colab, run:

```python
from pathlib import Path
import hashlib

expected = {
    'Database.xlsx': 'e2c0e958ea4d1092b704a52fb9685905f3bd173d713bb6c58612b803a3369a9e',
    'Mendeley_A572_CAL_Provisional_FCGR.csv': '34d34b17744b3826ddc826242bb3ea5f810385641551bc72bc39aa0f54da30ae',
}
for filename, digest in expected.items():
    path = Path(filename)
    if not path.is_file():
        print(filename, 'MISSING')
        continue
    actual = hashlib.sha256(path.read_bytes()).hexdigest()
    print(filename, 'MATCH' if actual == digest else 'DIFFERENT INPUT')
```

| Problem | Resolution |
|---|---|
| File not found / input assertion fails | Check `Path.cwd()`, exact filenames and capitalization. Upload or copy files into that directory. |
| Wrong baseline archive selected | Move other matching baseline ZIPs out of the working directory; retain `FCGR_DatabaseOnly_Results (2).zip`. |
| ZIP has no `run_manifest.json` | Use the original baseline results ZIP with the manifest at the archive root, not a comparison ZIP or a repackaged outer folder. |
| Workbook hash mismatch | Restore the exact original workbook. Opening and resaving it can change its checksum. Do not bypass the check. |
| Missing Mendeley columns | Restore the supplied comparison-ready CSV. See Section 6 if intentionally regenerating data. |
| Reconstructed R² differs from the archived score | Verify the baseline ZIP, original workbook and dependency versions. The code stops if the absolute log-R² discrepancy exceeds 0.02; do not remove this safeguard to force a result. |
| Installation/import errors | Rerun installation; restart if requested. Review the archived manifest's package versions and resolve compatible dependencies before retrying. |
| Full run is slow | Use CPU mode and allow the grouped CV to finish, or use `DEMO_MODE=True` only for a demonstration. |
| Runtime disconnects or outputs disappear | Reconnect, restore inputs and rerun needed cells; download outputs promptly. |

The archived baseline `(2)` manifest records Python 3.13.18, pandas 2.2.3, NumPy 2.4.6, scikit-learn 1.6.1, XGBoost 3.4.1 and joblib 1.6.0. These are **recorded archive values**, not a guarantee that each version is available in a particular Colab runtime. The existing installation cells specify minimum versions rather than a fully locked environment. Exact numerical reproduction across package versions is not guaranteed; record the actual runtime versions when generating new results. The baseline comparison uses a workbook checksum and a reconstructed-score tolerance as compatibility safeguards.

## 9. Engineering interpretation and limitations

- Supplementary training can help some models while worsening others; more measurements do not guarantee improved generalization.
- The A572 augmentation contains only two independent training specimens and one independent external test specimen. Correlated observations are not independent experiments.
- The A572 ΔK and da/dN estimates require further verification of geometry, crack-length definition, loading conventions and derivative uncertainty.
- The primary model is a Stage II crack-growth predictor, not a validated remaining-life, crack-initiation, threshold, final-fracture or structural certification tool.
- Do not use the held-out datasets to tune hyperparameters or choose a winning model after seeing test results.

For detailed results and the 5S framework, see `docs/FCGR_Final_Project_Report_5S.docx`. The presentation and speaker script provide the course-theory connections and live demonstration context.

## 10. References and data attribution

- Primary dataset: `Database.xlsx`, supplied for this project. Preserve its original source attribution and applicable data license in the repository.
- Supplementary dataset: Shen, L., Shojaeikhah, S., & Soliman, M. (2025). *Experimental analysis of crack propagation in stiffened box girders under variable-amplitude loading*. Journal of Constructional Steel Research, 235, 109812. [https://doi.org/10.1016/j.jcsr.2025.109812](https://doi.org/10.1016/j.jcsr.2025.109812). Cite the corresponding original Mendeley dataset record and license when publishing the data; the dataset DOI is not established here.
- Anderson, T. L. (2005). *Fracture Mechanics: Fundamentals and Applications* (3rd ed.).
- Schijve, J. (2009). *Fatigue of Structures and Materials* (2nd ed.).
- Stephens, R. I., Fatemi, A., Stephens, R. R., & Fuchs, H. O. (2000). *Metal Fatigue in Engineering*.
- Dowling, N. E., Kampe, S. L., & Kral, M. V. (2021). *Mechanical Behavior of Materials* (5th Global ed.).
- Recho, N. (2012). *Fracture Mechanics and Crack Growth*.

**Project maintenance:** preserve input provenance and independent validation splits, document changes to code/data and environments, and store each new analysis with its own manifest. Add the repository's confirmed licensing information and direct Colab links before public release.
