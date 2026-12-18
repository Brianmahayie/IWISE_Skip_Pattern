# IWISE Skip Pattern Analysis

Analysis code for the manuscript *Minimizing respondent burden with the Individual Water InSecurity Experiences Scale using a skip pattern: guidance based on data from 76 countries* (Waters B, Nishat MNS, Young SL, Bose I, Bethancourt HJ, Frongillo EA, Miller JD).

The code selects a skip pattern for the 12-item Individual Water InSecurity Experiences (IWISE) Scale by exhaustive search over all item subsets, evaluates its accuracy and the administration time it saves, and produces the manuscript's figures and tables.

## Citation

Manuscript citation: [to be added on publication].

Code citation: (https://doi.org/10.5281/zenodo.25394222).

## Contents

- `IWISE_Skip_Pattern_Analysis.Rmd`: the full analysis, from data import to figures and tables.
- `LICENSE`: MIT License for the code.

## Data

The analysis uses the IWISE module of the Gallup World Poll: 77 nationally representative surveys in 76 countries, 2020 to 2025. These data are licensed by Gallup and are not included in this repository. Researchers can request access from Gallup (https://www.gallup.com).

The code expects a Stata file named `IWISE_022026_working_dataset_20260415.dta` in the same folder as the `.Rmd` file, with these variables:

- `country`: country (Stata value labels)
- `iwise_*`: the 12 IWISE items (variables ending in `_imp` are excluded)
- `wgt`: Gallup within-country survey weight
- `YEAR_CALENDAR`: survey year
- `globalregion`: world region
- `strata`, `psu`: sampling strata and primary sampling units

If your file has a different name, edit the `read_dta()` line in the `data-prep` chunk.

## Requirements

Developed with R 4.4.1 and these packages (versions used):

haven 2.5.5, tidyverse 2.0.0, knitr 1.51, kableExtra 1.4.0, patchwork 1.3.2, ggrepel 0.9.8, openxlsx 4.2.8.1, survey 4.5, rmarkdown 2.30.

## How to run

1. Place the data file next to `IWISE_Skip_Pattern_Analysis.Rmd`.
2. Open the `.Rmd` in RStudio and click Knit (or run `rmarkdown::render("IWISE_Skip_Pattern_Analysis.Rmd")`).
3. The exhaustive search makes a full run take several minutes.

## Outputs

- `IWISE_Skip_Pattern_Analysis.html`: report with all checks, figures, and tables.
- `output/figures/Fig1.tif` to `Fig5.tif`: manuscript figures (300 dpi).
- `output/Manuscript_Tables.xlsx`: manuscript Tables 3 to 5.
- `output/S1_File.xlsx`: supplementary Tables A to C.

## License

The code is released under the MIT License (see `LICENSE`). The Gallup World Poll data are subject to Gallup's own terms.
