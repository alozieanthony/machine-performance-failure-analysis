# Machine Performance & Failure Analysis

An analysis of 43,344 hourly sensor readings from 17 machines on 3 production lines, from 1 January to 30 April 2026, to answer management questions about how the machines perform and fail. Prepared by the Data Analytics team.

## The data

- **Source:** the manufacturing_sensor table in PostgreSQL, loaded into Power BI in Import mode
- **Size:** 43,344 rows, one reading per machine per hour
- **Machines and lines:** 17 machines (MCH-200 to MCH-214, plus MCH-300 and MCH-301) on 3 production lines (Line A, Line B and Line C)
- **Failures recorded:** 17

## What I did

I connected Power BI to the manufacturing_sensor table in PostgreSQL and did all the work in Power BI. A teammate had already removed the duplicates before the data reached me.

**1. Checked the data quality.** About 2% of temperature readings and 1% of vibration readings were empty, so I filled them down within each machine in time order. I checked that no machine has more than 2,880 rows. I found no impossible readings, and the failure column only holds 0 and 1 (43,327 zeros and 17 ones). MCH-300 and MCH-301 only have data from 28 April (72 rows each), so I kept them, flagged them, and compared machines by rates and averages instead of totals.

**2. Prepared the data.** I added Hour, Day Name, Month Name and a combined Timestamp, built a calendar table, and added columns that count down to each machine's next failure.

**3. Built the KPIs in DAX.** These include Total Machines, Total Failure Events, the averages for temperature, vibration and operating hours, and the Failure Event Rate (failure events divided by total records, times 100).

**4. Built the dashboard.** Four filters, Machine ID, Production line, Failure event status and the date range, work across all three pages.

The work is documented in three reports, listed below.

## Key results

- There are 17 failures in 43,344 readings, about 4 in every 10,000 (0.039%).
- Readings taken at a failure were about 10 °C hotter (73.28 °C against 63.21 °C), and vibration was almost double (1.520 against 0.785).
- Line B has the highest failure event rate: 0.048, against 0.035 for Line A and 0.034 for Line C.
- 11 of the 17 failures happened between 9 PM and 6 AM.
- Machines differ a lot in how hot they run and how much they shake, so one alert level for the whole factory would not work.
- The maintenance counter needs checking. Recorded run times before a failure range from 0.63 to 119.2 days, with an average of 57.1, but only 2 of the 17 are true gaps between failures.

The Business Insights report ends with six recommendations, such as putting MCH-202 and MCH-206 on a closer watch and looking at Line B first.

All of this rests on 17 failures in a dataset. We treat the findings as leads for the maintenance team to follow up, not as conclusions, and the real data may change them.

## Files in this repo

- `Business_Insights_and_Recommendations.pdf`: what the data shows and what we recommend
- `Data_Quality_Assessment_Report.pdf`: the checks on the data and what we did about each issue
- `KPI_Calculation_Documentation.pdf`: how every number on the dashboard is calculated
- `dashboard-page-1.png`, `dashboard-page-2.png` and `dashboard-page-3.png`: screenshots of the three dashboard pages

## Tools

Power BI, DAX, Power Query, PostgreSQL

## Dashboard preview

**Page 1: Overview**

![Dashboard page 1](dashboard-page-1.png)

**Page 2: Failure investigation**

![Dashboard page 2](dashboard-page-2.png)

**Page 3: Failure patterns**

![Dashboard page 3](dashboard-page-3.png)

---

Anthony Alozie | [LinkedIn](https://linkedin.com/in/alozieanthony) | [GitHub](https://github.com/alozieanthony)
