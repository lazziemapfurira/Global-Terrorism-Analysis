# Global Terrorism Analysis Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%7C%20Power%20Query-F2C811?logo=powerbi&logoColor=black)

An interactive Power BI dashboard analysing global terrorist incidents: where and when attacks happen, who is targeted, which methods are used and what they cost in lives. Built from global terrorism incident records.

![Overview page](overview.png)

## Headline numbers
| Attacks | Victims killed | Victims wounded | Suicide attacks |
|---|---|---|---|
| **137K** | **298K** | **239K** | **4,010** |

## Key insights
- **Iraq is the most targeted nation**, with 15.8K attacks, followed by Pakistan (10.8K), India (8.8K), Colombia (6.9K) and Afghanistan (6.8K).
- **Bombings dominate:** 67K bombing attacks, against 35K armed assaults and 17K assassinations. Explosives account for 55% of weapons used and firearms for 38%.
- **Attacks follow a seasonal pattern**, rising from March to a peak in May and easing towards December.

![Summary page](Summary.png)

## Dashboard features
- **Two report pages:** Overview (KPIs, attack map, trends, targets, attack and weapon types) and Summary (target analysis, known motives, insights)
- **Slicers** for year, incidents lasting over 24 hours, successful attacks and multi-part incidents
- **Q&A visual** so users can ask questions of the data in plain English
- **Custom visuals:** advanced donut and delta charts

## Data preparation and DAX
- Cleaned and transformed the data in Power Query, replacing nulls and correcting inconsistent values
- Created measures for the KPI cards, for example:

```DAX
Suicide cases =
CALCULATE (
    [No of Terrorist Attacks],
    Terrorism[suicide] = 1
)
```

![Measures](Measure.png)

## Known issue and next steps
- The *Casualties by Region* chart overstates totals (for example, 4,428M for Europe). This is an aggregation error in the measure behind that visual. Correcting it, and the related insight on the Summary page, is the next fix.
- Add a year-on-year trend page and a country drill-through.

## How to view
Download [`Global_Terrorism_Dashboard.pbix`](Global_Terrorism_Dashboard.pbix) and open it in Power BI Desktop (free).

## Author
**Lazarus Mapfurira**: Data Analyst, Harare · [GitHub](https://github.com/lazziemapfurira) · [LinkedIn](https://www.linkedin.com/in/lazarusmapfurira10/)
