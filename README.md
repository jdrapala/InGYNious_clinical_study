![InGYNious clinical study — computational companion. Conceptual illustration of the clinical and analytical scope.](artifacts/figures/companion_banner.png)

# Clinical outcomes and factors associated with complications after InGYNious anterior mesh repair

This repository accompanies a single-centre observational study of 574 women undergoing transvaginal mesh repair for pelvic organ prolapse with the InGYNious anterior system. All patients underwent anterior and apical mesh repair; 266 also underwent concomitant posterior colporrhaphy.

The analysis examines recorded clinical outcomes and factors associated with mesh erosion, wound-healing and infectious complications, haematoma, anatomical recurrence and postoperative urinary retention. Particular attention is given to the relationship between preoperative posterior compartment anatomy, operative scope and clinical outcomes.

## How to read the notebook

**[Open the analysis notebook](main_analysis.ipynb)**

The notebook is designed to be read alongside the article. It combines analytical reasoning, Python code, tables, figures and interpretation in three parts:

| Part | Content |
| --- | --- |
| I — Understanding the data | Variable definitions, data preparation, quality checks, cohort characteristics and availability of postoperative follow-up. |
| II — Clinical outcomes | Recorded anatomical outcomes, complications, their severity and comparisons by operative scope. |
| III — Factors associated with clinical outcomes | Association models, alternative specifications, sensitivity analyses and methodological considerations. |

Readers interested in the clinical findings may follow the narrative and saved results; those interested in the statistical methods may inspect the code alongside them. The analytical strategy was refined through exploratory analyses and clinical consultation. The study examines statistical associations rather than identifying causal effects. Illustrative graphics represent analytical concepts and hypotheses, not established causal mechanisms or quantitative estimates.

## Data availability and computational transparency

Patient-level clinical data are not included in this repository because of confidentiality requirements. The purpose of this companion material is to make the analytical workflow, variable definitions, model specifications and reported results transparent, allowing readers to inspect the analysis without access to the original dataset.

Independent numerical reproduction of the clinical results requires authorised access to the corresponding source data. Access to those data is not provided or implied by this repository.

## Running the notebook locally

For researchers with authorised access to the corresponding clinical dataset, a local Python environment can be prepared using the dependencies listed in [`requirements.txt`](requirements.txt). For example, after creating and activating a virtual environment:

```bash
python -m pip install -r requirements.txt jupyterlab
jupyter lab
```

Run the notebook from the repository root. The input workbook is expected at `data/dataset_mesh_poprawiony.xlsx` (worksheet `Do statystyki`); the path is defined in the notebook's setup section. The workbook must remain local and must not be committed. Without it, the data-dependent cells cannot be re-executed.
