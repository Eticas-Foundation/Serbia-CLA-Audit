# Data

## Provenance

The case records were compiled by **A11 – Initiative for Economic and Social Rights** (Belgrade, Serbia) from case files, administrative decisions, and direct contact with affected beneficiaries of Serbia's Social Card Registry. A11 shared them with Eticas Foundation under a confidentiality agreement for the purposes of this audit.

The files here are de-identified. The full records are held privately by Eticas Foundation. **N = 15 cases.** Do not attempt to re-identify individuals.

## cases_public.csv

One row per case. Rows are sorted by category, so their order and case numbers carry no information about individuals.

| Field | Type | Description |
|---|---|---|
| `case` | string | Case label (`case_01` to `case_15`) |
| `exclusion_category_vehicle` | boolean | TRUE if vehicle ownership or registration was a stated factor in the exclusion |
| `exclusion_category_income_misclassification` | boolean | TRUE if misclassification of income (including donations treated as income) was a stated factor |
| `exclusion_category_seasonal_work` | boolean | TRUE if seasonal work income was a stated factor (legally exempt under the Law on Seasonal Workers) |
| `exclusion_without_written_decision` | boolean | TRUE if benefit was suspended or reduced without a written administrative decision |

## sample_summary.csv

Counts by gender, age band, household size, work status and location. Each group holds at least three cases, and the counts are not linked to individual cases.

## How the data was de-identified

- **Removed:** initials, municipality, exact age, exact household size, original case wording and notes.
- **Grouped:** work status is reported as seasonal work, informal work or not in work. Health-related reasons for not working are not published.
- **Separated:** personal characteristics are published only as totals, never next to a case.

## Macro-Level Data Sources

The macro-level analysis in the audit report draws on publicly available sources only. No proprietary datasets were used. Key sources:

- **Statistical Office of the Republic of Serbia (SORS)** – Poverty and Social Inequality Indicators 2024. https://www.stat.gov.rs
- **World Bank – Poverty and Inequality Platform** – Gini Index for Serbia (2023). https://pip.worldbank.org
- **UNICEF Serbia** – Poverty Projections: Economic Impact of the Ukraine Crisis, 2023. https://www.unicef.org/serbia
- **EAPN Serbia** – Poverty Watch 2023. https://www.eapn.eu/wp-content/uploads/2023/10/eapn-Poverty-Watch-Serbia-2023.pdf
- **World Bank** – Western Balkans Regular Economic Report, 2024. https://www.worldbank.org/en/region/eca/publication/western-balkans-regular-economic-report

## Limitations

- The dataset (N=15) is not a random or representative sample. It reflects cases brought to A11's attention through complaints and community outreach, and is therefore likely to overrepresent the most severe or well-documented exclusions.
- The dataset does not permit statistical inference or generalisation to the broader population of Social Card Registry beneficiaries.
- The audit was conducted as a black-box exercise; no direct access to the registry's source code or internal data was granted.
