# 🇱🇰 Sri Lanka Tourism Pulse — Power BI Dashboard

An interactive Power BI dashboard analysing **international tourist arrivals to Sri Lanka from January 2015 to November 2026**, built from official Sri Lanka Tourism Development Authority (SLTDA) monthly reports.

![Overview](overview.png)

---

## 📌 Project Overview

Tourism is one of Sri Lanka's most important sources of foreign exchange, and it has been hit by several shocks over the past decade: the 2019 Easter Sunday attacks, the COVID-19 pandemic and the 2022 economic crisis.

This dashboard answers three questions:

1. **How many tourists came, and how fast did Sri Lanka recover?**
2. **Where do Sri Lanka's visitors come from?**
3. **When do tourists come, and how far has tourism recovered compared with the 2018 peak?**

---

## 📊 Dashboard Pages

### 1. Overview
KPI cards (Total Arrivals, YoY Growth %, Average Monthly Arrivals, Recovery vs 2018), a monthly trend from 2015 to 2026 and annual totals. A year slicer drives the KPI cards.

![Overview](overview.png)

### 2. Source Markets
Top source countries, arrivals by region, trends for key markets (India, UK, Russia, China, Germany) and a full country table with market share.

![Source Markets](source_markets.png)

### 3. Seasonality & Recovery
A Year × Month heatmap, average arrivals by month, recovery against the 2018 level and a table of key events with their impact.

![Seasonality & Recovery](seasonality.png)

---

## 🔍 Key Insights

- **2018 was the pre-crisis peak** with **2,333,796** arrivals.
- After the 2019 Easter Sunday attacks, arrivals in **April 2019 fell 7.5% YoY**, and 2019 ended at 82.0% of the 2018 level.
- **COVID-19** closed the airport to tourists: arrivals were **zero from April to November 2020**, and 2021 recorded only **194,495** arrivals (8.3% of 2018).
- Recovery accelerated from 2023, and **2025 set a new record of 2,362,521 arrivals — 101.2% of the 2018 level**.
- **India is the largest source market**, with a **22.5% share in 2025** (531,511 arrivals).
- **December to March is the peak season**; May and June are the quietest months.

---

## 🛠️ Tools & Techniques

| Area | Details |
|---|---|
| **Power BI Desktop** | Report design, 3 pages, page navigation |
| **Power Query** | Data import, data type cleaning |
| **Data modelling** | Star-style model: DAX date table related one-to-many to monthly fact table |
| **DAX** | Time intelligence (`SAMEPERIODLASTYEAR`, `TOTALYTD`), `CALCULATE`, `TREATAS`, `TOPN`, `DIVIDE` |
| **Design** | Custom JSON theme, custom page backgrounds, exact pixel layout, conditional formatting heatmap |
| **Data preparation** | Figures compiled from SLTDA PDF reports into a clean Excel dataset |

### Sample DAX measures

```DAX
Total Arrivals = SUM ( Monthly_Arrivals[Arrivals] )

Arrivals LY = CALCULATE ( [Total Arrivals], SAMEPERIODLASTYEAR ( 'Date'[Date] ) )

YoY Growth % = DIVIDE ( [Total Arrivals] - [Arrivals LY], [Arrivals LY] )

Arrivals 2018 Same Period =
CALCULATE (
    [Total Arrivals],
    REMOVEFILTERS ( 'Date' ),
    'Date'[Year] = 2018,
    TREATAS ( VALUES ( 'Date'[MonthNo] ), 'Date'[MonthNo] )
)

Recovery vs 2018 % = DIVIDE ( [Total Arrivals], [Arrivals 2018 Same Period] )
```

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `SL_Tourism_Dashboard.pbix` | Power BI report (open with Power BI Desktop) |
| `Sri_Lanka_Tourist_Arrivals_2015_2026.xlsx` | Clean dataset: monthly arrivals, country arrivals, annual totals, sources |
| `SL_Tourism_Pulse_Theme.json` | Custom Power BI theme |
| `*.png` | Dashboard screenshots |

---

## 📚 Data Source

- **Sri Lanka Tourism Development Authority (SLTDA)** — Monthly Tourist Arrivals Reports, 2015–2026 ([sltda.gov.lk](https://www.sltda.gov.lk))
- 2026 data covers **January–November** (latest available at the time of building).
- Where SLTDA revised a figure in a later report, the revised figure is used.

---

## 👤 Author

**Thayanithy Shabojithan**
BSc (Hons) Financial Mathematics & Industrial Statistics — University of Ruhuna

📧 [shabothaya@gmail.com](mailto:shabothaya@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/thayanithy-shabojithan-8586622b6)

