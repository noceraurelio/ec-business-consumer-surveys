# EC Business and Consumer Surveys Dashboard

**Live report: https://noceraurelio.github.io/ec-business-consumer-surveys/** (last built 04 December 2026)

> This is a showcase repository: it contains the published report and a description of the data and methods. The source code (Python package, configuration, tests and the automated build) is **available on request** - LinkedIn: https://www.linkedin.com/in/aurelio-nocera/.

Interactive dashboard of the European Commission (DG ECFIN) Business and Consumer Surveys:
confidence indicators, price and employment expectations across the five surveys
(industry, services, retail trade, construction, consumers), plus every individual question,
for the euro area and its members. Python rewrite of my earlier R project European-Commission-Survey
(flexdashboard + crosstalk + DT).

Two outputs:

* `app.py` - a **Streamlit** app (filters, three transformations, latest values, data table,
  CSV download);
* `build_static.py` - a static HTML snapshot (the [report](https://noceraurelio.github.io/ec-business-consumer-surveys/)) for GitHub Pages.

## Improvements over the original R version

| Topic | R version | Python version |
|---|---|---|
| Paths | `setwd("C:/Users/Elio/Downloads/...")` | relative paths from `config.yaml` |
| Quarterly data | reader commented out but still called - the script stopped with an error | monthly and quarterly sheets read |
| Series code | 5th field treated as "sa" and dropped | kept as `stat` (BS = balance, F1S... = shares), so different statistics are not merged |
| Empty columns | `data[colSums(!is.na(data)) > 0]` not assigned | removed |
| Euro area | no Croatia, no Bulgaria | both included |
| Labels | consumer Q3/Q4 labelled "3 months" (they are 12 months); retail price expectations missing from the common view (label typo); services Q4 unlabelled | labels in `questions.yaml`, fixed |
| Published HTML | `self_contained: false` but the `_files/` folder was not committed, so the page is broken | static report loads Plotly from a CDN; the app runs anywhere |
| Analysis | levels only | level, deviation from long-run average, z-score; country x sector heatmap |

## Series codes

`INDU.EA.TOT.1.BS.M` = sector . country . sub-sector . question . statistic . frequency

* sectors: `INDU`, `SERV`, `RETA`, `BUIL`, `CONS`
* `COF` = confidence indicator; numbers = questions (labels in `questions.yaml`)
* statistic: `BS` balance; other codes (e.g. shares for limiting factors) are shown with
  their code in brackets

The "common indicators" view combines questions that exist in several surveys: confidence
indicator, price expectations (3 months for firms, 12 months for consumers) and employment
expectations. Check the confidence-indicator definitions against the latest
[BCS user guide](https://economy-finance.ec.europa.eu/economic-forecast-and-surveys/business-and-consumer-surveys_en):
DG ECFIN has revised some of them.

## Code and reproducibility

* Python 3 - pandas, Plotly, Jinja2, requests; data pulled from official APIs at every build, with a disk cache and retries.
* Everything configurable from a YAML file (countries, series, titles, charts) - no hard-coded dates or numbers.
* Offline demo mode with synthetic data (clearly watermarked), a pytest suite (formulas, API parsers, end-to-end build) and a GitHub Actions workflow, in the code repository, for scheduled rebuilds.
* Shared toolkit across all my reports: one data layer, one chart style (colour-blind-safe palette), one HTML report engine.

Full code available on request - LinkedIn: https://www.linkedin.com/in/aurelio-nocera/.
