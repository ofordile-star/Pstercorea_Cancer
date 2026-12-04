# Pstercorea_Cancer

Analysis code for *Prevotella stercorea, Innate Immune Tone, and the Global Distribution of Cancer* (Ofordile, 2026).

The repository has two independent parts: (A) the ecological country-level analysis (Python) and (B) the individual-level IHAT-GUT CRP analysis (R). Input data are public or deposited elsewhere and are **not** redistributed here; each script's header lists the files it expects.

## Part A: ecological analysis (Python 3.12)

Run from the repository root, in this order. Outputs are written to the working directory.

| Step | Script | Needs | Produces |
|---|---|---|---|
| 1 | `01_prep_prevotella_data.py` | Human Microbiome Compendium files `taxonomic_table.csv.gz`, `sample_metadata.tsv` | `country_prevotella_summary.csv`, `prevotella_country_pct.json` |
| 2 | `02_prep_cancer_data.py` | GLOBOCAN 2024 and CI5-XII downloads (see script header) | `ci5_country_period_avg.csv`, `cancer_ci5_by_country.json`, `cancer_globocan_by_country.json` |
| 3 | `03_Figure2_GlobalMap.py` | outputs of 1 and 2, `world-110m.json` | Figure 2 (PDF/PNG) |
| 4 | `04_genus_scan.py` | outputs of 1 and 2, `owid-covid-latest.csv` | `genus_country_pct.csv`, `genus_scan_results.csv` |
| 5 | `05_Figure3_GenusScan.py` | `genus_scan_results.csv` | Figure 3 |
| 6 | `06_covariate_scan.py` | outputs of 1, 2 and 4, OWID covariates | `table_s3_full.csv` (Table S3, including E-values), `genus_hdi_scan.csv` |
| – | `07_Figure4_Diagram.py` | none | Figure 4 (schematic) |

Python packages: see `requirements.txt`.

## Part B: IHAT-GUT individual-level analysis (R)

1. Download the IHAT-GUT analysis datasets from Mendeley Data (https://doi.org/10.17632/fr5p4cgc7j.2) and place `Merged_Illness_Cohorts_WithBiomarkers.csv` and `Adverse Events.csv` in `data/` (rename if the downloaded file names differ).
2. `01_DataPrep.R` builds the analysis objects in `rds/`.
3. `Figure1_CRP_DoseResponse.R` reads `rds/mb_full.rds` and writes the Figure 1 outputs to `output/`.

R packages: tidyverse (including lubridate), broom.

## Input data sources

| Data | Source |
|---|---|
| Human Microbiome Compendium v1.0.1 | https://doi.org/10.5281/zenodo.10452633 (Abdill et al., Cell 2025) |
| Cancer incidence, CI5-XII | https://ci5.iarc.who.int (IARC; free download under IARC terms of use) |
| Cancer incidence, GLOBOCAN 2024 | https://gco.iarc.who.int/today |
| Median age, smoking prevalence | Our World in Data, `owid-covid-latest.csv` |
| HDI, GDP per capita | Our World in Data grapher CSVs (URLs in the header of `06_covariate_scan.py`) |
| IHAT-GUT trial datasets | https://doi.org/10.17632/fr5p4cgc7j.2 |
| IHAT-GUT 16S sequences | ENA accession ERP110905 |
| World map topology | https://github.com/vega/vega-datasets (`world-110m.json`) |

## Statistical methods implemented

- Raw associations: Pearson correlation across countries.
- Adjusted associations: residual-method partial correlation (OLS residuals of each variable on the covariates, then correlated).
- Genus scan (`04_genus_scan.py`): Benjamini–Hochberg FDR across the 50 genera, applied to the adjusted p-values. The FDR for the raw Prevotella p-value quoted in the manuscript is rank 1 of 50, i.e. raw p × 50.
- E-values (`06_covariate_scan.py`, `e_value`): partial r converted to a standardised mean difference, d = 2r / √(1 − r²); RR = exp(0.91 · |d|); E = RR + √(RR · (RR − 1)) (VanderWeele and Ding, 2017).

## Notes

- Figure 4 and the bivariate classification in Figure 2 panel C are illustrative; their provenance is described in the headers of `03_Figure2_GlobalMap.py` and `07_Figure4_Diagram.py`.
- Contact: ogo@stercora.bio
