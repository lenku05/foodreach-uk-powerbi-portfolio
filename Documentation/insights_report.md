# Insights report: FoodReach UK dashboard

**Author:** ALLAN MPAA

> FoodReach UK is a fictional charity and the data is synthetic. This report shows how I would read and present the results. No real organisation used it, and none of the suggestions below were carried out.

All figures come from [the CSV file](../Data/uk_foodbank_data_2021_2024.csv): 2,112 monthly records for 44 local authorities, January 2021 to December 2024.

## 1. Demand grows every year, but growth slows in 2024

| Year | Total parcels | Change on previous year |
|---|---|---|
| 2021 | 340,472 | n/a |
| 2022 | 377,029 | +10.7% |
| 2023 | 424,086 | +12.5% |
| 2024 | 449,468 | +6.0% |

**What a charity could do:** plan for continued growth, and watch whether the slower 2024 rate holds.

## 2. Winter is the peak

December to February has 21% more parcels than June to August across the four years.

**What a charity could do:** build up stock and volunteers before December.

## 3. The North East has the highest total

The North East has 189,225 parcels over four years, followed by the North West with 170,996. London has 145,221.

**What a charity could do:** review capacity in the North East first. Totals do not account for population, so a checked rate per 1,000 people is the next step.

## 4. Children receive just over a third of parcels

Children's parcels make up 37.5% of the total. The share stays between 36.6% and 38.0% in every calendar month, so this data shows no clear school holiday effect.

## 5. Jobcentre Plus is the largest referral source

| Referral source | Share of parcels |
|---|---|
| Jobcentre Plus | 35.0% |
| Social Services | 16.9% |
| School or college | 11.9% |
| Health Services | 9.5% |
| Housing Services | 7.5% |
| Self referral | 7.2% |
| Citizens Advice | 4.9% |
| Unknown | 4.5% |
| Other agency | 2.6% |

**What a charity could do:** treat Jobcentre Plus as its main referral partner.

## 6. Deprived areas account for 40% of parcels

Areas in deprivation deciles 1 to 3 account for 40% of parcels. This describes where parcels went in the synthetic data. It does not show that deprivation causes demand.

## What I learned

- Check headline figures against the source data before writing about them.
- Totals and rates per person can tell different stories, so both need checking.
- A correlation is not proof of a cause.

## What I would do next

1. Correct the dashboard issues listed in the [README](../README.md#dashboard-status).
2. Add a forecast of next quarter's demand.
3. Test the dashboard with the people who would use it.
