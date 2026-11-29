# Halifax Permit Insights

**Understanding where approval time accumulates when adding a home in Halifax**

A reproducible Python data-analysis project comparing residential building permits for **new buildings, renovations, and additions** that each add **exactly one net new home**. It examines how long issuance takes, where that time is recorded in the permit system, and whether more frequent Customer-labelled processing stages are associated with longer waits.

**Tools:** Python · pandas · NumPy · Matplotlib · Google Colab  
**Data:** Halifax Regional Municipality building-permit and permit-processing extracts  
**Study period:** Permits issued in 2023–2025

> **Key finding:** In 2,752 validated permits, the median time from submission to issuance was **12 days for new buildings**, **31 days for renovations**, and **48.5 days for additions**. The longer-waiting groups also had more recorded Customer-stage occurrences. These are associations, **not proof of applicant error or avoidable municipal delay**.

## Why I built this

My starting idea was to compare approval times for large and small developments. But bigger projects naturally involve more review, so that comparison alone would not reveal much. I narrowed the question to permits adding the **same number of homes (one)**, then asked:

**Where does the additional processing time appear for renovations and additions, and is it associated with repeated Customer-labelled stages?**

This approach demonstrates data cleaning, cross-dataset joins, validation, exploratory analysis, and careful interpretation of imperfect real-world data. It does not assume that the work types have identical technical requirements.

## Main findings

### 1. Typical approval times differ

![Median submission-to-issuance time for one-home permits](figures/01_approval_days.png)

| Permit work type | Validated permits | Median days | 90th percentile |
|:--|--:|--:|--:|
| New building | 2,200 | **12** | 58 |
| Renovation | 440 | **31** | 171.1 |
| Addition | 112 | **48.5** | 134.8 |

The same ordering of median approval times appeared in **2023, 2024, and 2025**. The spread, particularly among renovations, shows why looking only at the average would obscure the slower cases.

### 2. More time is recorded under both processing labels

![Median duration recorded under Customer and Staff labels](figures/02_stage_days.png)

| Permit work type | Median Customer-labelled days | Median Staff-labelled days |
|:--|--:|--:|
| New building | 1.6 | 7.7 |
| Renovation | 14.8 | 13.8 |
| Addition | 24.2 | 18.5 |

Both labels show longer durations for renovations and additions, with the larger observed difference in the **Customer-labelled** category. These component medians are calculated separately and **should not be added together** to recreate the total median.

The labels are simply categories in the source data. A Customer-labelled period does **not** tell us who caused a delay, what action was required, or whether a resubmission occurred.

### 3. Repeated Customer-stage occurrences accompany longer waits

![Percentage of permits with at least three Customer-stage occurrences](figures/03_repeat_stages.png)

| Work type | Share with 3+ Customer occurrences |
|:--|--:|
| New building | 24.8% |
| Renovation | 57.3% |
| Addition | 67.9% |

Within renovations, the median wait increased from **15 days with one occurrence** (56 permits) to **23 days with two** (124 permits) and **45 days with three or more** (252 permits). This supports the hypothesis that repeated recorded stages are *associated* with longer timelines; it does not identify their underlying cause.

## Data and methodology

The project joins two municipal CSV extracts using `Permit_Number`:

- **Issued Building Permits:** permit details, work type, number of net new units, and submission/issuance dates.
- **Permit Processing Times:** recorded pre-issuance durations and occurrence counts, grouped by the source system's `Customer` and `Staff` labels.

The original extracts contained **19,588 building-permit rows** and **161,345 processing-time rows**. The cleaning workflow:

1. Inspects the source schemas, missing values, and repeated permit numbers.
2. Checks that key fields agree across repeated building-permit records, then retains one record per permit using the smallest `OBJECTID`.
3. Converts date fields and calculates calendar days from submission to issuance.
4. Aggregates **Pre Issuance** durations and occurrence counts by permit and processing label.
5. Joins the permit-level summaries and filters for issued residential permits adding **one net new home**, with work type `New Building`, `Renovation`, or `Addition`, issued during **2023–2025**.
6. Compares the sum of recorded stage durations with calendar approval days, retaining records that agree within **one day**.
7. Rechecks the results with a looser timeline rule and compares years separately.

**Audit trail:** 2,820 otherwise eligible date-valid permits were identified; **68** did not pass the one-day timeline check, leaving **2,752** for the main analysis. Using all 2,820 date-valid candidates changes the renovation median from **31 to 32 days**; new-building and addition medians are unchanged.

The [cleaning audit](data/Halifax_Permits_Cleaning_Audit.csv) lists the retained and removed counts at every stage. The [after-cleaning dataset](data/Halifax_Permits_After_Cleaning_2023_2025.csv) holds the **2,752 analysis-ready rows** used to reproduce the charts.

### The after-cleaning dataset

The public CSV includes `Record_ID` (a synthetic sequential identifier), `Work_Type`, `Issuance_Year`, `Approval_Days`, `Customer_Days`, `Staff_Days`, `Customer_Occurrences`, `Staff_Occurrences`, and `Timeline_Difference_Days`.

**Original municipal permit identifiers and street addresses are not included.** This is a *de-identified* analytical extract, not a guarantee of full anonymity. The original raw CSVs are intentionally not uploaded to this repository.

## A possible improvement to test

The findings suggest a question worth investigating: **would clearer communication about the next processing step help applicants navigate repeat stages?** They do not establish that unclear instructions are the cause.

One small intervention to **propose, not claim to have built**, is a clearer status message that explains:

- what action, if any, is needed next;
- who is expected to act; and
- how the applicant will know the step is complete.

Before implementing it, Halifax would need stage reason codes and feedback from applicants. If those confirm communication gaps, a small pilot could compare stage occurrences, median and 90th-percentile days, and clarity ratings against comparable permits using existing messages. **No intervention was tested as part of this project.**

## How to run the analysis

1. Open [`Halifax_Permit_Insights.ipynb`](Halifax_Permit_Insights.ipynb) in [Google Colab](https://colab.research.google.com/).
2. Obtain the two **original** Halifax datasets from the municipal sources listed below (or the provided copies).
3. Choose **Runtime → Run all** and upload both source CSV files when prompted. The notebook recognizes them by their column headers rather than relying on one exact filename.
4. Review the cleaning checks, sample audit, three charts, sensitivity analysis, and conclusion in the notebook.
5. Compare the results with the supplied files under [`data/`](data/) and [`figures/`](figures/).

**Important:** The notebook in this repository is the **original, unedited notebook**; only its filename was shortened for GitHub. Its own analysis is reproducible from the raw CSVs, but it does **not** contain a separate CSV-export cell. The two files under `data/` were generated by re-executing its cleaning and filtering logic against the same source extracts, and their counts and statistics were checked against the notebook outputs.

No classifier, dashboard, paid API, or deployment is needed.

## Repository layout

```text
halifax-permit-insights/
├── README.md
├── Halifax_Permit_Insights.ipynb        # analysis notebook
├── data/
│   ├── Halifax_Permits_After_Cleaning_2023_2025.csv
│   └── Halifax_Permits_Cleaning_Audit.csv
├── figures/
│   ├── 01_approval_days.png
│   ├── 02_stage_days.png
│   └── 03_repeat_stages.png
└── prompts/
    ├── ChatGPT_Work_Halifax_Permit_Project_Prompt.md
    └── AI_Prompt_Log.md
```

## Reliability and limitations

**Validation performed:** I reviewed each part of the notebook, checked its methodology and outputs, and compared the calculations with the original files. The analysis was re-executed against both datasets; the final sample, group medians, figures, filtering exclusions, and exported CSV were checked for consistency. The full build instructions and [AI prompt log](prompts/AI_Prompt_Log.md) document where AI assisted and what was revised.

Interpret the results with care:

- **Issued permits only:** pending, rejected, withdrawn, and never-issued applications do not appear in the main sample.
- **Not identical project complexity:** adding one unit does not make renovation, addition, and new-building applications directly equivalent.
- **No process reason codes:** Customer and Staff are dataset labels, not explanations of responsibility or error.
- **Smaller addition sample:** the addition group contains 112 permits.
- **Recording limitations:** 68 otherwise eligible permits did not pass the one-day consistency rule.
- **Observational analysis:** the work identifies relationships, not causes or proven improvements.

## Project evolution and AI use

The idea evolved from a broad comparison of project sizes to a more specific **one-home comparison** after I questioned whether the original finding was meaningful. I deliberately avoided a classifier and dashboard to keep the project focused. The final workflow emphasizes reproducibility, verification, and a recommendation only if the data supports exploring one.

AI helped with brainstorming, Python implementation, debugging, visualization, and reporting. I reviewed the code and outputs rather than accepting AI-generated conclusions automatically. See the [original build prompt](prompts/ChatGPT_Work_Halifax_Permit_Project_Prompt.md) and [AI use and verification log](prompts/AI_Prompt_Log.md).

## Data sources and reuse

- [Halifax PPL&C Issued Building Permits](https://services2.arcgis.com/11XBiaBYA9Ep0yNJ/ArcGIS/rest/services/PPLC_Issued_Building_Permits/FeatureServer/0)
- [Halifax PPL&C Permit Processing Times](https://www.arcgis.com/home/item.html?id=ba0ed0900b274984bcd9e05063ffb388)

The notebook attributes the **Open Government Licence – Halifax**. The links and current reuse conditions should be checked against the official source before making the derived CSV public. The source extracts may change over time, so a fresh download can produce different results.
