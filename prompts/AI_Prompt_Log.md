# AI prompts, project changes, and verification

This log documents how AI was used in **Halifax Permit Insights**. The full detailed notebook-building instructions are preserved in [`ChatGPT_Work_Halifax_Permit_Project_Prompt.md`](ChatGPT_Work_Halifax_Permit_Project_Prompt.md).

| Stage / prompt theme | How AI helped | What I reviewed or changed |
|:--|:--|:--|
| Explore the Halifax building-permit and processing-time datasets; find a specific problem suitable for a four-day CS project. | Suggested comparisons of approval times across project sizes, locations, and processing stages. | I challenged the assumption that larger projects taking longer was an interesting or actionable discovery. The focus changed to permits that each add one home. |
| Write a clear pitch and a realistic four-day work plan for Google Colab. | Drafted the research question, hypothesis, and notebook workflow. | I revised housing jargon, limited the scope, and avoided promising a solution in advance. |
| Should the project use a classifier? | Explained the distinction between explaining patterns and predicting outcomes. | I chose descriptive analysis because prediction would not answer where time is recorded; a classifier or dashboard would add unnecessary complexity. |
| **Full ChatGPT Work notebook-building prompt (attached Markdown file).** | Instructed AI to clean and join the two CSVs, check duplicates, validate stage durations, make three charts, assess limitations, and suggest a possible improvement. | I inspected each section, rechecked sample sizes, charts, and the results against the original source files, and retained the distinction between stage labels and causation. |
| Review the final work for submission and reproducibility. | Helped check the completed notebook and prepare shareable outputs. | I required a filter audit and an after-cleaning export so the findings are inspectable. The original notebook is preserved unchanged in the repository. |

## What needed correction or qualification

1. **Overly obvious initial research angle:** comparing larger and smaller developments would likely reflect normal differences in project complexity; I changed the question.
2. **Risk of overstating the meaning of `Customer` stages:** these entries are *not* necessarily mistakes, rejected applications, or verified resubmissions. The conclusion was written to reflect only what the data records.
3. **Unnecessary implementation scope:** a dashboard or classifier was not required to answer the hypothesis, so those features were dropped.
4. **Source-data inconsistencies:** 68 otherwise eligible permits differed by over one day between stage-duration totals and date-derived approval time. They were excluded from the main comparison and a sensitivity check was performed. This is a dataset discrepancy, **not an invented AI coding error**.

## Verification record

- Re-executed the original notebook's cleaning and analysis calculations on the two uploaded source CSV files.
- Confirmed the core sample comprises **2,752** distinct permits: **2,200 new buildings**, **440 renovations**, and **112 additions**.
- Confirmed median total days of **12**, **31**, and **48.5**, respectively.
- Confirmed **68** exclusions from the one-day timeline-consistency step.
- Checked the CSV after cleaning against a prior independently exported version; every exported row and column matched.
- Confirmed the published after-cleaning file does not include `Permit_Number` or address columns.
