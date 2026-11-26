# 🥖 CrustCount — Yield, Waste & Cost of Poor Quality (Power BI)

A management dashboard for an industrial **bakery and biscuit plant** that turns waste into money: a mass balance from dough input to sellable product, waste valued by the **stage** and **destination** where it happens, giveaway from overweight packs, retail returns, and a full **cost of poor quality (COPQ)** view with a what-if savings page.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-7A4B22?style=flat)
![Status](https://img.shields.io/badge/status-complete-4C8C4A?style=flat)

## 💡 In plain words

In a bakery, waste is not only flour. A loaf lost at the packing stage has already cost dough, baking energy and packaging; a returned baguette has travelled to a shop and back. This dashboard shows **where kilograms disappear, what each loss really costs, and what a manager could save**.

## 📊 Dashboard pages

| Page | What it shows |
|---|---|
| **Executive Summary** | Actual vs standard yield, net waste cost, returns cost, total COPQ, monthly COPQ by category, key insights |
| **Yield & Mass Balance** | Waterfall from dough input to sellable product, actual vs standard yield by product, monthly yield |
| **Waste & COPQ** | Pareto by net cost next to ranking by weight, PAF split, giveaway by product, returns by weekday and customer |
| **Savings Scenarios** | Three what-if sliders (giveaway, returns, baking defects) with annual savings and COPQ after |

## 🖼️ Screenshots

![Executive Summary](screenshots/executive-summary.png)
![Yield & Mass Balance](screenshots/yield-mass-balance.png)
![Waste & COPQ](screenshots/waste-copq.png)
![Savings Scenarios](screenshots/savings-scenarios.png)

*(Replace the file names above with your actual screenshot names.)*

## 📈 Key results (simulated data)

| Finding | Result |
|---|---|
| Actual yield vs standard | 84.4% vs 86.2% |
| Net waste cost | €483,660 (gross €586,449 − recovery €105,016 + disposal €2,227) |
| Giveaway (overweight packs) | 87,857 kg = €110,988 |
| Retail returns cost | €540,880 |
| Total COPQ | €1,276,310 = 6.2% of sales value |
| COPQ split | prevention 5.0% · appraisal 6.0% · internal failure 46.6% · external failure 42.4% |
| What-if (default sliders) | ≈ €246k annual savings, about 19% of COPQ |

**Main insight:** ranking waste by kilograms and by euros gives different priorities. Dough scrap is first by weight but mostly goes back into production, so broken and over-baked product cost more.

## 🧮 Key DAX measures

```DAX
Net Waste Cost € =
    [Gross Waste Cost €] - [Recovery Value €] + [Disposal Cost €]

Gross Waste Cost € =
SUMX(
    Fact_Waste,
    Fact_Waste[Waste_kg] *
    SWITCH(
        RELATED(Dim_WasteCause[Stage]),
        "Dough",  RELATED(Dim_Product[Dough_Cost_per_kg]),
        "Baking", RELATED(Dim_Product[Baked_Cost_per_kg]),
        RELATED(Dim_Product[Packed_Cost_per_kg])
    )
)

COPQ € = [Prevention €] + [Appraisal €] + [Internal Failure €] + [External Failure €]
```

The full measure list is in `PowerBI_Guide_Bakery_Waste_COPQ.docx`.

## 🗂️ Data model

Star schema: dimensions `Dim_Date`, `Dim_Product`, `Dim_Line`, `Dim_Shift`, `Dim_WasteCause`, `Dim_Destination`; facts `Fact_Production` (about 5,000 rows), `Fact_Waste` (about 64,500), `Fact_Returns` (about 18,400) and `Fact_QualityCosts` (monthly).

## ⚠️ About the data

Real plant data is confidential, so the dataset is **simulated**. Costs (EUR), waste rates, recovery values and event dates are **illustrative assumptions, not measurements from a real plant**. The data deliberately contains a few built-in patterns (a giveaway problem fixed by a calibration programme, an oven drift on one line and shift, Monday start-up losses, retail returns by weekday and customer). The what-if savings are assumptions, and implementation costs are not included.

## 🛠️ Tools & skills

Power BI Desktop · DAX (`SUMX`, `RELATED`, `SWITCH`, `RANKX`, `CALCULATE`, `DATATABLE`) · star-schema modelling · what-if parameters · waterfall and Pareto charts · cost-of-poor-quality (PAF) analysis.

## 📁 Repository contents

- `CrustCount.pbix` — the Power BI file
- `Bakery_Waste_Cost_Dataset.xlsx` — simulated source data with a ReadMe sheet
- `PowerBI_Guide_Bakery_Waste_COPQ.docx` — build guide with all DAX measures
- `bakery-dashboard-reference.html` — interactive design reference
- `screenshots/` — dashboard page previews

## 👤 Author

**Zoha Shirazi** — Food Tech | QC (dairy production and food colorant manufacturing)
