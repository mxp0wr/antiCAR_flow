# Anti-CAR T cell response analysis
Analysis code accompanying:
> Chen, Reynolds, Koch *et al.* **Anti-CAR immunity impedes GD2-CAR T cell therapy in diffuse midline glioma.** *Nature* (2026). doi:`<DOI>`

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24664760.svg)](https://doi.org/10.5281/zenodo.24664760)

Python-based processing, statistical analysis and visualization of flow cytometry data (FlowJo outputs) that are reported in the Paper. Data are T cell responses from GD2 CAR T cell-treated patients (and healthy controls) against a GD2 CAR peptide library.


## Contents

| File | Description |
|---|---|
| `antiCAR_flow_analysis.ipynb` | The analysis notebook. Includes the stored outputs and figures from the run used for the manuscript. |
| `antiCAR_flow_analysis.html` | Rendered export of the same notebook, readable in a browser without installing anything. |
| `requirements.txt` | Pinned package versions of the environment the analysis was run in. |
| `LICENSE` | MIT Licence. |

## Input data

The two input files are **not** included here; both are published with the manuscript.

| File | Content | Source |
|---|---|---|
| `DAY 9 ANALYSIS FULL DATASET SLIM.xlsx` (sheet `Sheet1`) | Tidy data frame, one row per sample: FlowJo-derived frequencies of cytokine- and activation-marker-positive CD4⁺/CD8⁺ T cells, plus sample metadata and gate counts | Supplementary Table 8 |
| `MatrixCode.csv` | Peptide-to-pool assignment of the three-dimensional peptide matrix (150 peptides × pools X/Y/Z) | Supplementary Table 6 |

Download both, put them in a single directory, and point `DATA_DIR` at it:

```
<your data directory>/
├── DAY 9 ANALYSIS FULL DATASET SLIM.xlsx
└── MatrixCode.csv
```

A data dictionary describing every column of the input table is the second cell of the
notebook.

## Running the analysis

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

```bash
jupyter lab antiCAR_flow_analysis.ipynb
```

In the **Set-up** section, replace the two placeholders with local paths:

```python
figures_path = '<PATH/TO/OUTPUT>'   # where figures and tables are written
DATA_DIR     = '<PATH/TO/DATA>'     # where the two input files are
```

Then run all cells top to bottom. The notebook creates its output sub-folders automatically
and does not modify the input files. A full run takes a few minutes, most of it in the
permutation tests.

Output sub-folders of `figures_path`:

| Folder | Content |
|---|---|
| `Paper/` | The manuscript panels |
| `Readout data_Final analysis/` | Source-data tables (one CSV per readout, plus the paired and magnitude tables) |
| `Overview_Final analysis/` | Exploratory figures, not part of the manuscript |

The permutation tests are seeded (`SEED` in the *Permutation test per patient level*
section), so p-values are reproducible run to run.

## Analysis overview

The notebook follows the order of the Methods section.

**Processing.** Samples that failed acquisition/gating QC or had fewer than 1,000 acquired
T cells are excluded. Each peptide-stimulated well is normalized by subtracting the mean of
that sample's two DMSO control wells. Response magnitudes are the sum of normalized
responses across peptide pools divided by three, which accounts for each peptide appearing
in three pools.

**Response definition.** A single peptide pool counts as a true antigen-specific response
only if all four criteria hold: it exceeds the control-derived cutoff (mean + 3 SD of the
healthy controls of that experiment), it is at least two-fold above the sample's own mean
DMSO control, the well contains ≥ 3,000 acquired T cells, and it contains ≥ 5
cytokine-positive events. Because two of the four experiments contain only one healthy donor
and one contains none, the per-experiment control mean and variance are shrunk toward the
pooled across-experiment estimate; the weighting and its single parameter are documented in
the notebook.

**Group comparisons.** Linear mixed-effects models on the normalized pool-level responses,
fitted by restricted maximum likelihood, with healthy controls as the reference level.
Patients enter as independent grouping units and a variance component gives each peptide
pool a random effect within patient, accounting for the repeated restimulation of the same
pool in the same donor across timepoints. Fixed-effect estimates are reported as β with
Wald 95% confidence intervals and shown as forest plots. `res.converged` is printed for
every model: with 12 donors some variance components are estimated at the boundary of the
parameter space, in which case the optimizer reports non-convergence while still returning
stable coefficients and standard errors.

**Within-patient comparisons.** Individual pool responses at the pre-CAR, pre-HACA and
post-HACA timepoints are compared with paired Wilcoxon signed-rank tests, Bonferroni
corrected across the three pairwise comparisons.

**Per-patient responder calls.** A patient is called a responder for a readout only when
both a one-sided permutation test (10,000 resamples from the pooled healthy-control
responses, matched to the patient's number of pools, Bonferroni corrected across patients)
and the pool-level response definition above are satisfied. Four calls close to the
detection limit are corrected manually; each is listed explicitly in the notebook with its
reasoning.

**Epitope mapping.** Responses are evaluated across the three orthogonal pool dimensions
(pools 1–5, 6–10, 11–16). Concordant responses across all three dimensions identify the
corresponding peptide; only unambiguous triplet intersections are considered. Where
overlapping high responses would inflate a peptide-level estimate, the value from the single
non-shared pool is used, and these cases are annotated in the code.

## Notes on reproducibility

- Package versions are pinned in `requirements.txt`. Mixed-model results depend on the
  `statsmodels` version in particular.
- The notebook is distributed with its stored outputs, so the reported numbers can be
  compared against a fresh run without re-executing anything.
- Figures are written as vector PDFs. Several manuscript panels are assembled from more than
  one PDF — the epitope map in particular is composed of the CD4 and CD8 bar panels plus two
  separate axis-label files, which are combined during figure assembly.

## Citation

If you use this code, please cite the paper above. The archived release of this repository is
available at doi:`10.5281/zenodo.24664760`.

## Licence

Released under the MIT Licence — see [`LICENSE`](LICENSE).

## Contact

Max Koch — maxkoch@stanford.edu
