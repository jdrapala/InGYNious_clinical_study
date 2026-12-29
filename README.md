# Clinical outcomes and factors associated with complications after InGYNious anterior mesh repair

*Computational companion to an observational clinical study*

> Working version for clinical discussion. The manuscript and the publication version of the analysis are in preparation.

This repository is intended to accompany a single-centre observational study of 574 women undergoing transvaginal mesh repair for pelvic organ prolapse with the InGYNious anterior system. All patients underwent anterior and apical mesh repair; 266 also underwent concomitant posterior colporrhaphy.

The analysis examines recorded clinical outcomes and factors associated with mesh erosion, wound-healing and infectious complications, haematoma, anatomical recurrence and postoperative urinary retention. Particular attention is given to the relationship between preoperative posterior compartment anatomy, operative scope and clinical outcomes.

## Selected result

![Forest plot of odds ratios for recorded mesh erosion in relation to six postoperative event indicators, adjusted for concomitant posterior repair.](artifacts/figures/mesh_erosion_associations.png)

*Associations between recorded postoperative events and mesh erosion. Each estimate comes from a separate Firth logistic regression model adjusted for concomitant posterior repair (N = 574; 22 recorded erosions). The broader composite includes wound dehiscence, vaginal infection or abscess. The figure is redrawn from the aggregate model results in Section 16.4 of the working notebook (26 December 2026). These exploratory associations do not establish the chronology or causal direction of the events.*

## How to read the notebook

**[Open the analysis notebook](main_analysis.ipynb)**

The notebook is designed to be read alongside the manuscript. It combines analytical reasoning, Python code, tables, figures and interpretation in three parts:

| Part | Content |
| --- | --- |
| I — Understanding the data | Variable definitions, data preparation, quality checks, cohort characteristics and availability of postoperative follow-up. |
| II — Clinical outcomes | Recorded anatomical outcomes, complications, their severity and comparisons by operative scope. |
| III — Factors associated with clinical outcomes | Association models, alternative specifications, sensitivity analyses and methodological considerations. |

Readers interested in the clinical findings may follow the narrative and saved aggregate outputs; those interested in the statistical methods may inspect the code alongside them. The analytical strategy was refined through exploratory analyses and clinical consultation. It is not a prospectively specified analysis plan or a causal-effect study.

## Data availability and computational transparency

The patient-level clinical data are not included in this repository because of confidentiality requirements. The publication version of the notebook is intended to retain reviewed, non-identifying aggregate outputs so that the analysis can be inspected without access to the original dataset.

The purpose of this companion material is to make the analytical workflow, definitions, model specifications and reported results transparent. Independent numerical reproduction of the clinical results requires authorised access to the corresponding source data. Access to those data is not provided or implied by this repository.

## Running the notebook locally

For researchers with authorised access to the corresponding clinical dataset, a local Python environment can be prepared using the dependency list in [`requirements.txt`](requirements.txt). For example, after creating and activating a virtual environment:

```bash
python -m pip install -r requirements.txt jupyterlab
jupyter lab
```

Run the notebook from the repository root. In the current configuration the input workbook is expected at `data/dataset_mesh_poprawiony.xlsx` (worksheet `Do statystyki`); the path is defined in the notebook's setup section. The workbook must remain local and must not be committed. Without it, the data-dependent cells cannot be re-executed. The dependency list is provisional and will be aligned with the verified computational environment for the publication release.

---

*Study and computational companion in preparation. The manuscript reference and an archived analysis version will be added when available.*
