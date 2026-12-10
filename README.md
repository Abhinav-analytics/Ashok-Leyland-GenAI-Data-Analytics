# Ashok Leyland: Boss vs Ecomet | GenAI Data Analytics Case Study

![Domain](https://img.shields.io/badge/Domain-Data%20Analytics-blue) ![AI](https://img.shields.io/badge/GenAI-Claude-orange) ![Dataset](https://img.shields.io/badge/Survey-251%20Owners-green)

## Project Overview

An AI-assisted industry case study assigned by **Brillica Services** as part of the **Gen AI for Data Analytics** module. The project explores why customers prefer Ashok Leyland Boss or Ecomet across North and South India, evaluates vehicle economics and customer satisfaction, and develops regional business recommendations.

The final deliverable is a 22-slide insights presentation created with Claude AI assistance. This is a training portfolio project, not a claim of employment or direct consulting engagement with Ashok Leyland.

## Dataset Overview

| Attribute | Details |
|---|---|
| Survey period | January–February 2024 |
| Respondents | 251 truck owners |
| Original columns | 116 |
| Derived columns | 22 |
| North | NCR and Lucknow (150 owners) |
| South | Chennai and Bengaluru (101 owners) |
| Ashok Leyland | 161 owners: 79 Boss, 82 Ecomet |
| Competitors | 45 Tata and 45 Eicher owners (North only) |

## Business Objectives

- Understand regional preferences for Boss and Ecomet.
- Compare customer profiles, purchase drivers, mileage, revenue and vehicle reliability.
- Evaluate customer satisfaction, repeat-purchase intent and competitor advantages.
- Develop evidence-based recommendations for North and South India.

## Tools and Analytical Methods

- **Claude AI:** AI-assisted analysis, interpretation and presentation creation.
- **Microsoft Excel:** Source survey workbook format.
- **PowerPoint:** Final business insights presentation.
- **Analytical methods:** Cross-tabulation, descriptive statistics, KPI analysis, text categorization, hypothesis testing and data visualization.

## Data Cleaning and Transformation

The final presentation reports the following cleaning results:

| Cleaning operation | Reported result |
|---|---:|
| QNAs placeholders replaced with blanks | 1,557 cells |
| No Response placeholders replaced with blanks | 618 cells |
| Skip-logic NA values preserved as blanks | 8,232 cells |
| Whitespace and line breaks cleaned | 768 cells |
| Invalid text ratings moved to comments | 27 cells |
| Text breakdown values converted to numbers | 2 cells |
| Zero-maintenance records retained and flagged | 53 rows |
| Derived columns added | 22 |
| Records retained | 251 of 251 |

All 116 original columns were retained according to the final deck. Load types were grouped into six categories, next-purchase spellings into nine brands, and pain points into 12 themes. The deck also documents an initial 98-row sample-loading error identified through the 251-row validation checkpoint and corrected by rerunning the analysis.

## KPI Framework

| KPI | Definition |
|---|---|
| Boss share | Boss owners / (Boss + Ecomet owners) |
| Boss repeat intent | Owners intending to buy Boss again / Boss owners |
| Boss consideration | Ecomet owners who considered Boss / Ecomet owners |
| Mileage drop | Unladen mileage − laden mileage |
| Revenue per km | Monthly revenue / monthly kilometers |
| Maintenance ratio | Maintenance / monthly revenue |
| Break-even | Average reported months to break even |
| Uptime | (30 − breakdown days) / 30 |
| Top-2-box rating | Ratings of 4 or 5 / valid ratings |

## Key Findings

| Metric | North | South |
|---|---:|---:|
| Boss share among surveyed AL owners | 25% | 63% |
| Ecomet owners who considered Boss | 7% | 35% |
| Rated payload as top purchase factor | 40% | 3% |
| Boss repeat intent | 53% | 41% |

- North Ecomet owners reported average monthly revenue of ₹1.56 lakh versus ₹1.10 lakh for Boss owners, alongside greater distance travelled and payload.
- North Boss owners reported higher laden mileage (5.93 versus 4.93); mileage units were not recorded, and fuel types differ.
- Brand image was the leading purchase reason among South Boss owners (52%).
- Service quality was a top-three drawback for 46% of Boss owners.
- 40% of North Ecomet owners planned to purchase Tata next.
- Tata and Eicher showed competitive advantages in spare parts, resale and/or financing within the North sample.

## Statistical Analysis

The presentation reports chi-square tests, Cramér's V, Welch t-tests, Fisher exact tests and Mann–Whitney tests. Eight hypotheses were evaluated: five supported, two rejected and one requiring more data, as classified in the deck.

| Comparison | Reported result |
|---|---|
| Region vs model preference (AL owners) | p < 0.001; Cramér's V = 0.37 |
| Region vs top purchase factor | p < 0.001; V = 0.49 |
| North monthly revenue: Boss vs Ecomet | p = 0.004 |
| North laden mileage: Boss vs Ecomet | p = 0.007 |
| Boss repeat intent: North vs South | p = 0.37 (not significant) |

Tests used a 0.05 significance threshold without multiple-test correction. Findings are exploratory associations, not proof of causation.

## Business Recommendations

**North India:** Improve Boss awareness through dealer demonstrations and sales pitches; strengthen spare-parts availability and customer trust; explore buy-back and financing offers to retain customers.

**South India:** Improve after-sales service and parts support; develop loyalty and trade-in programs; emphasize cabin comfort, body strength and safety in marketing.

## Repository Contents

| File / folder | Description |
|---|---|
| `README.md` | Project overview and findings |
| `AL_Insights_Boss_vs_Ecomet.pptx` | Final 22-slide analysis presentation |
| `GenAI - Ashok Leyland Case Study Project Brief.pdf` | Original assignment brief, subject to sharing permission |
| `GenAI_Prompts.md` | Reconstructed AI prompt documentation (planned) |
| `Data_Cleaning.md` | Cleaning methodology documentation (planned) |
| `Screenshots/` | Project charts and visualizations (planned) |
| `Sample_Dataset.xlsx` | Non-sensitive sample dataset, subject to permission (planned) |

## Data Availability and Limitations

The complete original survey workbook is not included in the public repository. Any shared sample should be authorized and free of confidential information. The survey contains self-reported estimates, small subgroups, unspecified mileage units and no South-region competitor responses. It represents opinions collected in early 2024, not current market share. Regional differences may also reflect buyer-type differences.

The figures in this README are taken from the AI-assisted final presentation and have not been independently recalculated from the original workbook for this README.

## Acknowledgement

Thanks to Brillica Services for providing the case study under the Gen AI for Data Analytics module. Source: Ashok Leyland ICV customer survey (January–February 2024), as documented in the supplied project brief and final presentation.

## Author

**Abhinav Kumar** — Aspiring Data Analyst
