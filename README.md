# Motor Claims \& Risk Monitor

A Power BI Desktop demo built end to end on public sample data: data cleaning, a star-schema model, DAX measures and six report pages for a motor-insurance claims portfolio, aimed at an automotive client.

> Sample public data. No employer data used. Personal project built on a personal computer.

## What is in the report

| Page | What it answers |
| --- | --- |
| Executive Summary | Portfolio size, cost, fraud rate and where claim cost comes from |
| Vehicle \& Make | Which makes drive cost and who is above or below the portfolio average claim |
| Make Detail (drill-through) | Make and model detail, with red/amber/green fraud-rate flags |
| Fraud \& Severity | Where fraud cost comes from, what goes with a fraud flag, fraud rate by severity |
| Automotive Insights | Weekly claims and fraud rate, total-loss share by make, claim size by vehicle age with a switchable metric |
| Recommendations | Key findings, an illustrative savings scenario with a slider, and one recommendation |
| About | Data source, licence, definitions and limits |

## Headline findings (full sample, no filters)

- 1,000 claims, total claim amount about 52.8M, average claim about 52,762.
- 24.7% of claims are flagged as fraud, but they carry 28.2% of claim cost.
- Major Damage claims have a fraud rate of 60.5%, about 5.5 times the rate of all other claims (11.05%).
- 28.0% of claims are total losses and 9.4% are vehicle thefts.
- Vehicle age shows no clear link with average claim size.

These are patterns in a small sample, not conclusions. See Limits.

## How it was built

- **Power Query:** unknown values labelled, make names corrected, vehicle age and age bands added.
- **Model:** one claims fact table with vehicle, location and date dimensions (star schema), an inactive date relationship used through USERELATIONSHIP.
- **DAX:** claim counts and amounts, average severity, fraud rate, fraud cost share, total-loss and theft share, severity versus portfolio, cumulative cost share, and a what-if savings measure.
- **Report features:** drill-through, tooltip page, bookmarks (reset filters), synced slicers, field parameter, conditional formatting, custom theme, page navigator.

## Data and licence

- Dataset: "insurance\_claims", Aqqad, Abdelrahim (2023), Mendeley Data, V2, doi: 10.17632/992mh7dk9y.2
- Copy used: Kaggle upload by mexwell, https://www.kaggle.com/datasets/mexwell/insurance-claims
- Licence: CC BY 4.0. The data was cleaned, extended and aggregated for this report.

## Limits

- Claims only: no premium or exposure data, so no loss ratio or claim frequency.
- The author states the claims come from several insurers and were anonymised. This could not be verified.
- Incident dates cover about two months (1 January to 1 March 2015). Roughly 70 claims per make means large random noise in per-make rates.
- The fraud flag is the outcome of the original assessments, which cannot be checked.
- Personal traits such as sex, hobbies and occupation are left out of the fraud analysis on fairness and data-protection grounds.
- The savings figure is an illustration: it assumes every prevented fraudulent claim is fully avoided cost and ignores investigation cost.

## How to open

1. Download `MotorClaims_Demo.pbix` and open it in the free Power BI Desktop.
2. In Desktop, Ctrl+click is needed to use buttons such as Reset filters.
3. To refresh from the CSV, point the Power Query source to your local copy of the data file.

## Author

Yashaswini Sandeep 

LinkedIn: [www.linkedin.com/in/yashaswinisandeep27](http://www.linkedin.com/in/yashaswinisandeep27)

GitHub: [github.com/Yashaswini-Sandeep](https://github.com/Yashaswini-Sandeep) 
