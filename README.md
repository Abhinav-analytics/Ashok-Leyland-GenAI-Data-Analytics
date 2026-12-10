# Ashok Leyland: Boss vs Ecomet

**Why do truck buyers choose what they choose? A North vs South analysis of 251 Intermediate Commercial Vehicle (ICV) owners.**

A GenAI-assisted data analytics case study built with Claude. It cleans a customer survey, tests hypotheses statistically, and turns the findings into a 21-slide business deck with recommendations for Ashok Leyland (AL).

---

## Business Question

Ashok Leyland sells two ICV trucks, **Boss** and **Ecomet**. AL does not lose the sale either way, but it needs to know **which model to push in which region, and why**.

## Dataset

| Item | Detail |
|---|---|
| Source | AL ICV customer survey, Jan-Feb 2024 |
| Respondents | 251 truck owners |
| Cities | NCR, Lucknow (North); Chennai, Bengaluru (South) |
| Brands | Ashok Leyland 161 (Boss 79, Ecomet 82), Tata 45, Eicher 45 |
| Columns | 116 original survey columns + 22 derived columns |

> Tata and Eicher owners were surveyed in the North only, so competitor comparisons are made within the North.

## Key Findings

- **Same company, opposite choices:** Boss is 25% of AL owners in the North (15 of 60) vs 63% in the South (64 of 101).
- **North buyers** are mostly replacement (69%), fleet (73%) and CNG (47%) buyers. **South buyers** are 86% first-time diesel owners.
- **Top buying factor:** Rated payload in the North (40%), service in the South (29%).
- **Mileage:** Boss beats Ecomet only in the North (5.9 vs 4.9 laden, p=0.007). In the South they tie.
- **Revenue:** North Ecomet owners earn more (Rs 1.56 vs 1.10 lakh a month) by running 66% more km.
- **Awareness gap:** Only 7% of North Ecomet owners considered Boss (vs 35% in the South); 24% had no information on it.
- **Biggest Boss weakness:** Service quality, named by 46% of Boss owners.
- **Competition:** 18 of 45 North Ecomet owners plan to buy Tata next; only 15 (33%) plan another AL.

**Recommendation in one line:** North needs Boss awareness, parts and resale. South needs Boss service quality and loyalty.

## Methodology

1. **Data cleaning**: 8 rules, 9 checkpoints, 251 rows in and 251 rows out. See [DATA_CLEANING.md](DATA_CLEANING.md).
2. **Standardising free text**: 44 load types into 6 groups, 71 next-purchase spellings into 9 brands, pain points into 12 themes.
3. **Statistical testing** (alpha = 0.05, two-sided):
   - Chi-square and Cramer's V for category vs category
   - Welch t-test for means
   - Mann-Whitney for 1-5 ratings
   - Fisher exact for small groups
4. **Hypothesis testing**: 5 supported, 2 rejected, 1 needs more data.
5. **Business deck**: findings, recommendations for North and South, limitations and appendices.

## Repository Structure

```
.
├── README.md
├── DATA_CLEANING.md
├── AL_Survey_Clean.xlsx              # Cleaned data, data dictionary, cleaning log, mappings
├── AL_Insights_Boss_vs_Ecomet.pptx   # Final 21-slide insights deck
└── screenshots/                      # Slide and data previews
```

### Sheets in `AL_Survey_Clean.xlsx`

| Sheet | Contents |
|---|---|
| `Clean_Data` | 251 rows x 138 columns (116 original + 22 derived) |
| `Data_Dictionary` | Clean name, Excel column, original header, block, type and rule used |
| `Cleaning_Log` | Every cleaning step with rows or cells affected |
| `Mappings` | Raw free-text value to standard value, with counts |

## Screenshots

<!-- Add your screenshots to the screenshots/ folder and update the file names below -->

| | |
|---|---|
| ![Title slide](screenshots/01_title.png) | ![Executive summary](screenshots/02_exec_summary.png) |
| ![North vs South](screenshots/05_north_vs_south.png) | ![KPI dashboard](screenshots/06_kpi_dashboard.png) |
| ![Recommendations](screenshots/17_recommendations.png) | ![Cleaned data](screenshots/data_preview.png) |

## Limitations

- **Small groups:** Boss North = 15, Upgrade buyers = 23. Read percentages with care.
- **North-only competitors:** Tata and Eicher were not surveyed in the South.
- **Region mixed with buyer type:** South is 86% first-time buyers; some regional gaps may reflect buyer type.
- **Self-reported data:** Revenue, km and break-even are owner estimates. Mileage unit (km/l or km/kg) and the maintenance period were not recorded.
- **Opinions, not sales:** The survey shows views, not market share. No multiple-test correction was applied.

## Suggested Next Steps

- Add dealer sales and price data to test findings against real market share.
- Survey Tata and Eicher owners in Chennai and Bengaluru.
- Grow the Boss North sample from 15 to 50 or more owners.
- Add fuel price and EMI to build a true profit and break-even model.

## How This Was Built (GenAI Workflow)

This project was built with **Claude** as an AI analyst: prompting for data cleaning rules, statistical test selection, chart design and slide writing. All numbers in the deck trace back to `AL_Survey_Clean.xlsx`.

## Tech Stack

Python (pandas, SciPy), Excel, PowerPoint, Claude (GenAI)

## License

This project is for educational and portfolio purposes. The survey data belongs to its original source.
