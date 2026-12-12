# When to ride at Magic Kingdom

**Kresentia Sefa Hadiputri**  
Student ID (NIM) 2802448401  
Class LA18  
Final Project, Enterprise Analytics (ISYS6933003)  
https://github.com/sefa1521/uas-2802448401-magic-kingdom

A visitor wants to ride TRON at 18:00 and is free from 09:00 to 19:00. Can a different hour shorten the wait? This independent case helps a Magic Kingdom guest planning manager test a timing guide for one ride at a time. It combines a ranking from a public ride summary with estimates from a separate hourly profile. For this example, the model suggests 09:00 and estimates about 32 minutes less waiting. The result depends on access, ride operation and how well the profile fits the day.

## Open the project

| File | Purpose |
|---|---|
| [Dashboard](dashboard/dashboard.html) | Download the HTML file and open it locally in a browser with JavaScript enabled. No sign-in or server is needed. GitHub's code viewer displays the source. |
| [Report](report/Report_2802448401_Kresentia_Sefa_Hadiputri.docx) | Read the management recommendation, figures, and references. |
| [Python notebook](notebook/2802448401_analysis.ipynb) | Review all five steps, code and saved outputs. |
| [Pipeline diagram](pipeline/data_pipeline.png) | Follow the six stages from public data to the dashboard. |
| [Dashboard screenshots](dashboard/screenshots/) | Preview all three views. |

![TRON example in the ride planner](dashboard/screenshots/planner.png)

## Key questions and answers

| Question | Finding | Implication |
|---|---|---|
| Q1. Which rides have the longest average waits, and how do waits change during the day? | TRON leads at 58 minutes. For 16 rides with complete profiles, the mean rises from 18.5 minutes at 09:00 to 37.7 at 18:00. | Check an earlier option for a high-wait ride. |
| Q2. How close is a predicted typical wait for a known ride at a withheld hour? | Random forest MAE is 2.64 minutes across 57 test slots. The ride-mean baseline has 6.29 minutes of error. | Use the estimate to compare times. Small differences can be unreliable. |
| Q3. Which available hour should a guest choose, and how much waiting could the change avoid? | For TRON, moving an 18:00 plan to 09:00 within 09:00–19:00 could save about 32 minutes. If the earliest time is noon, 14:00 could save about 20 minutes. | Ask for the visitor's schedule before suggesting a time. |

## Data sources and license

Data from **Rope Drop News**, used under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). See the [publisher's data documentation](https://ropedropnews.com/developers). This project standardizes labels, reshapes the hourly table and produces new estimates, comparisons, charts and an interactive dashboard.

- [Ride summary CSV](https://ropedropnews.com/parks/magic-kingdom/best-times.csv) → [best-times.csv](data/raw/best-times.csv). The supplied 20-row summary has six fields. Its original capture date is unknown. It replaces the different summary embedded in the earlier notebook.
- [Best time to ride at Magic Kingdom](https://ropedropnews.com/parks/magic-kingdom/best-times) → [hourly.csv](data/raw/hourly.csv). The earlier notebook preserves this transcription and labels it 28 November 2026. It has 20 rides and 15 hourly slots per ride. Twelve slots are missing.
- Both files are fixed copies. The public site can change. The [source manifest](data/processed/source_manifest.csv) records origins and checksums. The [name audit](data/processed/coverage.csv) matches 19 attractions. Mickey's PhilharMagic appears only in the summary and Dumbo only in the hourly file. The name join checks coverage. It never adds a summary measure to a model feature.

These tables have no calendar dates for individual observations. The test evaluates withheld ride-hour combinations inside a typical daily profile. The planner fits the selected model again on all 288 known values and excludes missing hours. Its suggestions do not predict a specific day or guarantee a saving. Read the [test predictions](data/processed/holdout_predictions.csv) separately from the [planning estimates](data/processed/planner.csv).

## Reproduce the analysis

1. Download or clone the full repository. Extract the ZIP before running any files. Use Python 3.12 and start in the repository root.
2. Install the packages and open JupyterLab.

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

3. Open [the analysis notebook](notebook/2802448401_analysis.ipynb). Choose **Kernel → Restart Kernel and Run All Cells**, then save the notebook with outputs visible. The seed is 42. All input paths are relative.
4. Check for 288 known slots, 231 training slots, 57 test slots and a forest MAE of 2.64 minutes. The last cell rebuilds [dashboard/dashboard.html](dashboard/dashboard.html) using [the layout template](dashboard/template.html.in). Open the HTML directly. The template and CSVs are required for a rebuild. The saved HTML runs by itself.
5. To refresh the analysis, capture both source tables together, preserve the earlier version, update the snapshot notes and run again. Review changed labels, coverage and scores before updating the report and screenshots. The notebook generates the processed CSVs, analysis figures and dashboard HTML. It displays the existing pipeline diagram stored in the pipeline folder. It does not rewrite the report, notes or screenshots.

## AI Disclosure

OpenAI ChatGPT was used to assist with Python coding,
debugging, analytical methods, dashboard development,
data pipeline visualization, and report preparation.

I reviewed the analytical outputs, ran the notebook
in Google Colab, updated the pipeline diagram, and
organized the project files for submission.