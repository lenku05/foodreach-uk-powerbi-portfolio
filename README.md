# FoodReach UK: food bank demand dashboard

A personal Power BI project by ALLAN MPAA. It explores where and when demand for food parcels is highest, using four years of monthly data.

> **FoodReach UK is a fictional charity and the data is synthetic.** The project was built for practice. It was not used by a real organisation, and nothing here describes real food bank demand.

## The scenario

A national food charity wants to plan volunteers and resources better. The dashboard is designed to answer:

- Which regions have the highest demand?
- How does demand change through the year?
- Who refers people for support?
- What share of parcels goes to children?

## What the data shows

All figures below are calculated directly from [the CSV file](Data/uk_foodbank_data_2021_2024.csv).

| Question | Finding in the synthetic data |
|---|---|
| Is demand growing? | Yes, each year: 10.7% in 2022, 12.5% in 2023 and 6.0% in 2024 |
| When is demand highest? | December to February, 21% above June to August |
| Which region has the most demand? | North East, with 189,225 parcels over four years |
| Who refers most people? | Jobcentre Plus, at 35% of parcels |
| What share goes to children? | 37.5% of parcels |

| Year | Total parcels |
|---|---|
| 2021 | 340,472 |
| 2022 | 377,029 |
| 2023 | 424,086 |
| 2024 | 449,468 |

### How a charity could use this

- Plan volunteers and stock ahead of the December to February peak.
- Review capacity in the North East first.
- Work with Jobcentre Plus as the main referral route.

These are suggestions drawn from the analysis, not actions that were taken.

## Dashboard status

The dashboard file is a work in progress and is being corrected. Known issues in the current version and in its screenshots:

- **Year filter:** selecting a year shows the total for every other year. For example, selecting 2023 shows 1,166,969 parcels, which is the total for 2021, 2022 and 2024.
- **Year-over-year growth:** the cards show more than 50%. The correct figures are in the table above.
- **Parcels per 1,000 people:** the values need checking against the population table.
- **Deprivation chart:** the axis adds deciles together, so it runs beyond the 1 to 10 scale.

Until these are fixed, use the figures in this README rather than the screenshots.

## Approach

1. **Prepare:** cleaned the data in Power Query and labelled missing referral sources (90 of 2,112 records) as "Unknown".
2. **Model:** built a star schema with one fact table and date, location and referral dimensions, plus a population table.
3. **Measure:** wrote 12 DAX measures covering totals, time comparison, ranking and growth alerts. See [the measures and notes](DAX/measures.md).
4. **Present:** designed three pages: executive overview, demographic insights and operational planning.

![Data model showing the food bank fact table linked to date, location and referral tables, with population linked to location](Screenshots/Data_Model.png)

## The dataset

- 2,112 monthly records, January 2021 to December 2024
- 44 local authorities across 11 UK regions
- Fields: date, region, local authority, total, children's and adults' parcels, referral source, deprivation decile

## Repository contents

| Folder | Contents |
|---|---|
| [`Data`](Data) | Dataset, data dictionary and Power BI file (`FoodReach_Dashboard_WIP.pbix`) |
| [`DAX`](DAX) | Measures with explanations |
| [`Documentation`](Documentation) | Written notes |
| [`Screenshots`](Screenshots) | Dashboard pages and data model |

To open the dashboard, download the `.pbix` file and open it in Power BI Desktop.

## Limitations

- Synthetic data cannot support conclusions about real food insecurity.
- There was no stakeholder testing.
- The population figures are not updated for each year.

## Contact

ALLAN MPAA: [email](mailto:allanmpaalinkedin@gmail.com), [LinkedIn](https://www.linkedin.com/in/allan-mpaa-16611a3a8)

## Licence and credits

Code and documentation are under the [licence in this repository](LICENSE). The scenario was inspired by the work of the Trussell Trust, which is not affiliated with this project. Anthropic's Claude was used for technical guidance during development.
