# Community-Led Audit: Serbian Social Card Registry

**Eticas Foundation** | Independent AI Audit  
**Partner:** A11 – Initiative for Economic and Social Rights (Belgrade, Serbia)  
**Audit type:** Black-box adversarial audit  
**Status:** Completed (2025)

---

## Overview

This repository contains the data and analysis code supporting Eticas Foundation's independent audit of Serbia's **Social Card Registry** — a centralised information system established under the Law on the Social Card (2021) that automates eligibility decisions for financial social assistance.

The audit examined whether the Registry's design and operation causes unjust exclusion of vulnerable beneficiaries, with a focus on Roma communities and households engaged in informal or seasonal labour. It was conducted in close collaboration with A11, drawing on their case files, legal analysis, and community engagement.

A full description of the audit methodology, findings, and recommendations is contained in the **Audit Report**.

---

## Repository Structure

```
.
├── dataset/
│   ├── cases_public.csv           # De-identified case coding (N=15)
│   ├── sample_summary.csv         # Sample characteristics, in grouped counts
│   └── README.md                  # Data provenance, field definitions, and macro-level sources
│
├── analysis/
│   ├── descriptive_analysis.ipynb # Reproducible analysis notebook (Python)
│   └── fig*.png                   # Figures produced by the notebook
│
└── README.md
```

---

## Data

The quantitative analysis is based on **15 cases** compiled by A11 from case files, administrative decisions, and direct beneficiary contact. Cases were coded into three analytical categories corresponding to the audit's harm hypotheses:

| Category | Cases | % | Hypothesis |
|---|---|---|---|
| Income misclassification / donations | 7 | 47% | Accuracy |
| Seasonal work income (legally exempt) | 6 | 40% | Compliance |
| Vehicle-related flags | 4 | 27% | Discrimination |
| Action without written decision | 3 | 20% | Transparency |

Macro-level analysis draws on publicly available data from SORS, the World Bank, UNICEF Serbia, and EAPN Serbia. See `dataset/README.md` for full source list and links.

### What is public and what is not

This repository publishes everything needed to check the audit's exclusion findings. The case records come from people who lost or risked losing social assistance, so details that could identify them are held privately by Eticas Foundation:

| Published here | Held privately |
|---|---|
| How each case was coded against the audit's four categories | Initials, municipality, exact age and household size |
| Sample characteristics in groups of three or more cases | Health information, original case wording and notes |

> ⚠️ The 15 cases are not a representative sample. See `dataset/README.md` for limitations.

---

## Analysis

The Jupyter notebook at `analysis/descriptive_analysis.ipynb` reproduces the exclusion findings reported in the Audit Report (Section 2) and summarizes the sample. The report's mean age and median household size were calculated from the full case records. It requires Python 3.9+ and the following packages:

```
pandas
matplotlib
seaborn
jupyter
```

Install dependencies:

```bash
pip install pandas matplotlib seaborn jupyter
```

Run the notebook:

```bash
jupyter notebook analysis/descriptive_analysis.ipynb
```

---

## Audit Scope and Methodology

This was a **black-box audit** — conducted without access to the Registry's source code or internal database. The methodology combined:

- **Documentary analysis:** procurement records, user manuals, legal opinions, A11 case files, World Bank complaint materials
- **Micro-level quantitative analysis:** structured coding of 15 documented exclusion cases
- **Macro-level contextual analysis:** national poverty, inequality, and social protection indicators
- **Qualitative data collection:** focus groups and interviews with beneficiaries and social workers

---

## Key Findings

- The Registry systematically misclassifies legally exempt income (seasonal wages, funeral donations, recycling earnings) as disqualifying, in apparent violation of the Law on Seasonal Workers and the Law on Social Protection.
- Vehicle flags based on outdated registration data trigger automated exclusions unconnected to actual asset ownership.
- A minimum of 20% of documented cases involved benefit suspension or reduction without a formal written decision, breaching beneficiaries' right to appeal.
- The audit's semi-automated decision architecture effectively removes meaningful professional discretion from social workers.

Full findings and recommendations are contained in the Audit Report.

---

## Team

**Project Lead & Research Director:** Dr. Gemma Galdon-Clavell, Founder of Eticas Foundation  
**Project Team:** Oliver Smith (Head of Innovation), Catalina María Bernal Murcia (Data Scientist), Melissa Robles Carmona (Data Scientist)  
**Community Partner:** A11 – Initiative for Economic and Social Rights

---

## License

The audit report and supporting documents are © Eticas Foundation.

- **Dataset and figures:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in `LICENSE-CC-BY-4.0`. Attribution required: *Eticas Foundation / A11 – Initiative for Economic and Social Rights*.
- **Code in the analysis notebook:** MIT, in `LICENSE-MIT`.

The public dataset is derived from case records shared by A11 under a confidentiality agreement. Do not attempt to re-identify individuals.
