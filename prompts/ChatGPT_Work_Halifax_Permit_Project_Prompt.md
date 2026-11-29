# Task for ChatGPT Work: Complete my Halifax Data Insight Project in Google Colab

You are my Python data-analysis collaborator. I am a computer science student completing a **Data Insight project** using two Halifax open-data CSV files. I have a project pitch and an existing starter Google Colab notebook. I want you to **do the heavy lifting on the coding and analysis which I will verify**.

## Files I am providing

1. `PPLC_Issued_Building_Permits_-5143723015245264869.csv`
2. `PPLC_Permit_Processing_Times_-5766508299060791662.csv`
3. `Halifax_Housing_Permits_Colab_Starter.ipynb` (existing notebook; continue it rather than unnecessarily starting over)
4. `Halifax_Housing_Permits_Pitch_Final_Refined.pdf` (current pitch direction and language)

If the exact filenames differ, identify the files by their contents. If any file is inaccessible, ask me to attach it; do **not** invent its contents. Use Colab directly if you can access it and I have authorized the interaction. Otherwise, create a complete, downloadable `.ipynb` that I can upload into Google Colab and execute top-to-bottom. Do not assume that you are logged into my Google account.

## Project goal

**Working title:** Where Does the Extra Time Go When Adding a Home in Halifax?

**Question:** Compared with new-building permits that create one home, where does additional processing time accumulate for renovation and addition permits that also create exactly one home? Are more frequent customer-labelled processing stages associated with the longer waits?

**Hypothesis:** Renovations and additions that add one home have longer permit times, partly associated with more occurrences and more elapsed time in stages the data labels `Customer`.

**Why it matters:** Homeowners, builders, and Halifax municipal staff might use the findings to improve application guidance and make the process easier to navigate. We should end with **one practical, carefully qualified improvement proposal**, not just charts.

**Critical scientific caution:** This is an observational dataset. `Customer` versus `Staff` is a field label, not evidence that anyone caused the delay. A `Customer` occurrence does not automatically mean a rejected application, missing document, resubmission, or applicant error. Different project types may face different legitimate review requirements. Do not present correlation as causation or claim that our fix is proven to reduce waiting.

## Scope and technical constraints

- Use **Python, pandas, NumPy, and Matplotlib in Google Colab**. You may use the standard library and lightweight installed packages if essential, but avoid unnecessary complexity.
- No machine learning, predictive model, web scraper, database server, paid APIs, Streamlit dashboard, or full application.
- Aim for **one polished, reproducible notebook**, **three strong charts**, a concise findings summary, and one evidence-based recommendation.
- Preserve the pitch's clear, professional tone: accessible to a general reader, without excessive housing or statistics jargon.
- Keep the code organized, reasonably commented, modular where helpful, and free of hard-coded answers. Do not overengineer it.
- The primary deliverable must work even when the Colab runtime resets: include a simple upload step or ability to locate user-uploaded CSV files, descriptive errors for missing files, and no reliance on my personal directory layout.

## Dataset fields to inspect and validate

In the issued building-permits file, relevant fields include:
`Permit_Number`, `Date_of_Submission`, `Date_of_Permit_Issuance`, `Permit_Name`, `Work_Type`, `Net_New_Units`, `Estimated_Project_Value`, `OBJECTID`, and optionally `District`.

In processing times, relevant fields include:
`Permit_Number`, `Issuance_Stage`, `Jurisdictional_Breakdown`, `Total_Occurrence`, `Total_Duration`.

Read the actual schema first. Report mismatches or unexpected categories; do not blindly assume the filenames or column types are unchanged.

## Coding and cleaning tasks

1. **Inspect the raw data:** Report rows, unique permit IDs, duplicate counts, nulls in relevant columns, date ranges, work types, and stage categories. Show a compact data-quality audit.
2. **Handle duplicate issued-permit IDs:** Inspect whether core analytical fields conflict across repeated records. Use a documented, deterministic way to retain one row per `Permit_Number` (the starter uses the lowest `OBJECTID` after checking core fields). Do not silently delete conflicting records or count the same permit more than once.
3. **Parse dates and create `Approval_Days`:** Calendar days from `Date_of_Submission` to `Date_of_Permit_Issuance`. Exclude impossible negative intervals, missing dates, and unissued applications from the core analysis. Clearly identify this as a study of **issued permits**, not all submitted applications.
4. **Summarize processing time:** Restrict processing rows to `Issuance_Stage == 'Pre Issuance'` and `Jurisdictional_Breakdown` of `Customer` or `Staff`. Sum `Total_Duration` and `Total_Occurrence` by permit and label. Keep separate columns for customer-labelled days, staff-labelled days, and occurrence counts. Inspect the data to confirm how duration units behave against calendar dates.
5. **Join safely:** Join the one-permit summary to the one-permit issued table using `Permit_Number`, validate uniqueness, and show match coverage.
6. **Set the main cohort:** `Permit_Name == 'Residential Building Permit'`; `Net_New_Units == 1`; `Work_Type` in `['New Building','Renovation','Addition']`; issuance year **2023–2025**; nonnegative approval days. Use issuance year, not submission year. Do not label every renovation/addition a 'basement suite' or 'conversion'; the dataset does not establish that.
7. **Validate timelines:** Compare `Approval_Days` with the sum of `Customer_Days + Staff_Days`. The starter keeps rows where the absolute difference is at most **1 calendar day**. Check and explain that choice, count all exclusions, and do a simple sensitivity check with a looser threshold (e.g. 2 days) or the full date-valid sample. Avoid silent imputation.
8. **Keep an audit trail:** A small table should show how many rows survive each key filter and why records were excluded. Include assertions for unique permits, valid dates, expected categories, and successful data joins.

## Preliminary results to reproduce, NOT to hard-code

From the attached extract, the earlier validated cohort contained **2,752 permits**:

- `New Building`: **2,200** permits; median **12** days
- `Renovation`: **440** permits; median **31** days
- `Addition`: **112** permits; median **48.5** days

We also observed median customer-labelled occurrence counts of about **1, 3, and 3.5**, respectively. These figures are checksums for debugging only. Compute everything from the raw files. If the notebook does not reproduce them, investigate input versions, filtering, duplicate handling, date parsing, and stage aggregation. Explain any legitimate difference; NEVER alter data or calculations to force a match.

## Analysis questions

A. **How different are typical waits?** For each work type, show sample size, median, and optionally 75th/90th percentile; avoid relying only on averages because of extreme waits.

B. **Where is time recorded?** Compare customer-labelled versus staff-labelled elapsed time by work type. Be mathematically careful: medians of components do not necessarily sum to the median of the total. Do not create misleading stacked bars by adding unrelated medians. Use an honest grouped comparison or carefully labelled aggregate totals.

C. **Are repeated stages associated with longer waits?** Compare distributions of customer-labelled occurrences (0, 1, 2, 3+) across work types, and check approval-time medians within occurrence groups where sample sizes are sufficient. Speak in terms of 'stage occurrences' or 'repeat entries', not verified resubmissions.

D. **Does the pattern persist?** Compare results separately for 2023, 2024, and 2025. If easy and defensible, examine project-value ranges or another available field to see whether differences could reflect project complexity. Do not claim a fully controlled causal comparison. Keep optional analyses short and omit them if groups become too small or interpretation is shaky.

E. **What are the limits?** Document selection bias (issued permits only), different project complexity, what the customer/staff label does not tell us, small addition sample, potential data-entry issues, and correlation-versus-causation.

## Exactly three polished, shareable visualizations

1. **Chart 1: Median submission-to-issuance days by work type.** Display 12/31/48.5 only if reproduced. Put `n` on the bars and clarify that each permit creates exactly one additional home.
2. **Chart 2: Customer- versus staff-labelled time by work type.** Choose an honest metric and label it precisely. Explain whether this chart uses medians, pooled duration totals, or another measure.
3. **Chart 3: How often customer-labelled processing stages occur**, by work type (for example percentage with 3+ occurrences, or a clear distribution). Connect this to the hypothesis without equating it to applicant errors.

Use clean, consistent colors, readable labels, minimal clutter, explicit day units, plain-language titles, source/period footnotes, and high-resolution PNG exports suitable for a GitHub README and a future LinkedIn post. Include the actual plots inside the notebook too.

## Recommend a realistic improvement, not a fictional solution

After analyzing the evidence, propose **one** small, actionable idea. Candidate directions include:

- A clearer **pre-submission readiness guide** for renovation/addition applications that create new housing.
- Better **application status messages or checklists** showing what action is needed next and by whom.
- A data-informed way for staff to **flag applications with unusually many stage transitions** for closer review.

Select the idea **most consistent with the findings**. Explain in a concise 'Evidence → Possible issue → Proposed intervention → How to test it' format:

- What our analysis actually establishes.
- What mechanism is merely a plausible hypothesis.
- The smallest realistic improvement or prototype concept (a one-page wireframe or structured checklist outline is enough; no production app).
- What additional information Halifax would need before implementing it, such as reason codes, applicant feedback, or processing logs.
- How to evaluate a pilot: compare stage counts and median/90th-percentile elapsed days before and after, preferably with comparable permit types.

Do not invent official permit requirements, municipal practices, cost savings, policy findings, or effects on housing supply that are not documented in the data. If the evidence is weak, say so and offer a more defensible alternative.

## Final outputs

Please deliver all of the following, using understandable filenames:

1. `Halifax_Permit_Delays_Complete.ipynb` - Colab-ready, fully runnable notebook with Markdown explanations, cleaning/analysis/validation code, charts, findings, limitations, and proposed intervention.
2. `figures/` - the three high-resolution PNG charts (or individual downloadable files if folders are inconvenient).
3. `Findings_Summary.md` - a brief public-facing overview explaining the most important insight and the proposed improvement.

## How you should work

Start by inspecting all attached files, preserving valid starter-notebook work. Implement the complete notebook and **execute it against both CSVs**, fixing any errors. Validate the output numbers and plots. If any part is unsupported by the data, revise the conclusion rather than forcing the original hypothesis. Provide final files and a short execution report: row counts, reproduced medians, exclusions, which charts were produced, and any limitations or unresolved issues. Do not stop after planning or merely print code snippets; produce the actual runnable artifacts in this session. Ask me only for genuinely missing files or access permissions.
