# Data Cleaning Documentation

**Input:** raw survey sheet (`Survey_Raw`, two header rows, 251 respondents, 116 columns)
**Output:** `AL_Survey_Clean.xlsx` (251 rows, 116 original + 22 derived columns)

**Principles:** nothing is deleted, nothing is imputed, every change is logged.

---

## 1. Cleaning Log

| # | Step | Column(s) | Rule | Rows / cells affected |
|---|---|---|---|---|
| 1 | Headers | all 116 | Two header rows read as one; converted to snake_case; duplicate `Price` and `Safety` headers prefixed `rate_` | 116 columns |
| 2 | `QNAs` | all | Made blank (question not asked) | 1,557 |
| 3 | `No Response Recorded` | all | Made blank | 618 |
| 4 | `NA` (skip logic) | block columns | Made blank, never imputed | 8,232 |
| 5 | Spaces and line breaks | text columns | Trimmed and collapsed | 768 |
| 6 | Case and spelling variants | text columns | Harmonised to the most common form | 27 |
| 7 | Typos | `te_next_purchase` | e.g. "Ashok Leyland Vehcile", "Ashoka Leyland" corrected | 5 |
| 8 | Numbers stored as text | `breakdown_days` | Converted to number | 2 |
| 9 | Text in a numeric rating | `rate_performance` | Made blank; text moved to `perf_text_comment` | 27 |
| 10 | Not-recorded pain points | boss / ecomet / te pain points | "Response not recorded" and "nothing" made blank | 53 |
| 11 | Zero maintenance | `maintenance_inr` | Kept as is and flagged in `maint_zero` | 53 (51 in North) |
| 12 | Derived columns | 22 added | See `Data_Dictionary` sheet | 251 |

## 2. Logic Checks

| Check | Result |
|---|---|
| Row count 251 in = 251 out | Passed |
| All 116 original columns kept (including `scratch_note`) | Passed |
| Region split: North 150, South 101 | Passed |
| Brand owned: AL 161, Tata 45, Eicher 45 | Passed |
| AL models: Boss 79, Ecomet 82 | Passed |
| Buyer type: First-time 117, Replacement 111, Upgrade 23 | Passed |
| `ftl_days` + `ltl_days` = 30 | Passed (251 of 251) |
| Laden mileage <= unladen mileage | Passed (251 of 251) |
| Valid performance ratings (numeric 1-5) | 220 valid, 31 blank |
| Remaining `QNAs` strings | 0 |

## 3. Free-Text Standardisation

Mapped using keyword rules. Full raw-to-standard tables with counts are in the `Mappings` sheet.

| Raw column | Result |
|---|---|
| `load_type` | 44 raw values into 6 groups (`load_group`) |
| `te_next_purchase` / `next_purchase` | 71 spellings into 9 brands (`next_purchase_brand`) |
| `most_critical_factor` | 12 free-text answers mapped into standard factors (`most_critical_group`) |
| `boss_pain_points`, `ecomet_pain_points`, `te_pain_points`, `con_*` | Grouped into 12 themes; an owner counts once per theme |
| `ecomet_why_not_boss` | Grouped into `ecomet_why_not_boss_theme` |

## 4. Derived Columns (22)

| Column | Meaning |
|---|---|
| `region` | North (NCR, Lucknow) or South (Chennai, Bengaluru) |
| `buyer_type_full`, `brand_full`, `model_group` | Readable labels for codes (FTB, R, U) and models |
| `bs_norm_rank` | Emission norm (BS) as an ordered rank |
| `load_group`, `return_load_group` | Standardised load types |
| `next_purchase_brand`, `most_critical_group` | Standardised brand and factor |
| `ecomet_why_not_boss_theme` | Theme of why Ecomet owners did not pick Boss |
| `perf_text_comment` | Text answers moved out of `rate_performance` |
| `boss_pain_themes`, `ecomet_pain_themes`, `te_pain_themes`, `con_themes` | Pain-point themes |
| `avg_rating` | Mean of the 20 ratings |
| `mileage_drop` | Unladen minus laden mileage |
| `rev_per_km` | Monthly revenue / km per month |
| `maint_ratio` | Maintenance / revenue |
| `uptime` | (30 - breakdown days) / 30 |
| `net_rev` | Revenue minus maintenance |
| `maint_zero` | True if the owner reports zero maintenance |
| `respondent_no` | Row identifier |

## 5. Known Data Caveats

- Mileage unit (km/l for diesel, km/kg for CNG) was not recorded.
- Maintenance period is not stated; 53 owners report zero, so maintenance ratio **excludes** them.
- Revenue, km and break-even are owner estimates.
- Tata and Eicher owners exist only in the North.

## 6. Reproducibility

1. Read `Survey_Raw` with both header rows.
2. Apply steps 1-12 in order.
3. Run logic checks in section 2.
4. Compare the result with the `Clean_Data` sheet.
