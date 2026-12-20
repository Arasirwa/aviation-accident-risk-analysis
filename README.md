# ✈️ Aviation Accident Risk Analysis

**Which aircraft should a company new to aviation buy, and how should it operate them safely?**
An exploratory data analysis of 40 years of U.S. aviation accidents (NTSB, 1982–2022).

📊 **[View the interactive Tableau dashboard](https://public.tableau.com/app/profile/william.arasrwa/viz/complete_17512834785220/Dashboard1)** · 📑 **[Download the stakeholder presentation](presentation/aviation_risk_analysis_presentation.pptx)**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data%20analysis-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-dashboard-E97627?logo=tableau&logoColor=white)

---

## 📌 Table of Contents
- [Overview](#-overview)
- [Business Problem](#-business-problem)
- [Data](#-data)
- [Approach](#-approach)
- [Key Findings](#-key-findings)
- [Recommendations](#-recommendations)
- [Limitations & Next Steps](#-limitations--next-steps)
- [Repository Structure](#-repository-structure)
- [How to Run](#-how-to-run)
- [Tools](#-tools)
- [Author](#-author)

---

## 🔭 Overview

My company is expanding into aviation and plans to buy and operate aircraft for commercial and private enterprises, but it has no experience of aviation risk.
In this project I clean and analyse **82,000+ U.S. accident records** to find which aircraft and types of operation carry the lowest risk, and turn the results
into recommendations for the head of the new aviation division.

**Headline results:**
- Accidents fell **~65%** since 1982, but **~18%** of them are still fatal.
- **Poor-visibility weather (IMC)** is the biggest severity factor: **57%** of IMC accidents are fatal, against **15%** in good weather.
- Accident severity varies **6x between common aircraft models**, mostly explained by how often each model is flown in bad weather.
- Airline operations are the safest by far: **<1%** of people on board die in an airline accident, against **~17%** in private flying.

---

## 🧠 Business Problem

> Determine which aircraft are the **lowest risk** for the company to start this new business endeavour, and translate the findings into **actionable insights**
> that the head of the new aviation division can use to decide which aircraft to purchase.

**Guiding questions**
1. Have accidents become less frequent and less severe over time?
2. How do **weather**, **season** and **day of the week** affect accident outcomes?
3. Which **types of operation** (training, personal, business, airline) are the most severe?
4. Do **engines**, **amateur-built status** and **aircraft type** matter?
5. Which **aircraft models** have the safest record **for each kind of job**?

---

## 🗂 Data

- **Source:** [NTSB Aviation Accident Database (Kaggle)](https://www.kaggle.com/datasets/khsamaha/aviation-accident-database-synopses): 88,889 records, 31 columns
- **Scope:** U.S. events only (92.5% of records), 1982–2022 → **82,241 accidents**
- **Key fields:** date, location, aircraft make/model, engines, amateur-built, purpose of flight, FAR regulation part, weather, aircraft damage, injury counts

**Measuring risk:** the data only includes flights that *had* an accident; there are no flight hours. So instead of "how often" I measure **severity**:

> **Fatal rate** = the % of a group's accidents in which at least one person died.

This answers "when something goes wrong, how bad does it get?" and lets me compare groups of very different sizes fairly.

---

## 🛠 Approach

| Phase | Notebook | What I did |
|---|---|---|
| **1. Data understanding** | `01_data_cleaning_and_eda` | Explored structure, types and missing values; researched NTSB codes, FAR parts and weather terms |
| **2. Data cleaning** | `01_data_cleaning_and_eda` | Standardised names and categories, split location into city/state, merged full state names, handled missing values column by column |
| **3. Data preparation** | `02_aviation_risk_analysis` | Validated the cleaning, re-coded injury severity, corrected helicopter labels, grouped models into families (`172N` → `Cessna 172`), added time features |
| **4. EDA** | `02_aviation_risk_analysis` | Univariate → bivariate → multivariate analysis, comparing **rates** rather than raw counts |
| **5. Risk scorecard** | `02_aviation_risk_analysis` | Ranked aircraft model families by role on 2000–2022 data |

---

## 🔍 Key Findings

### 1. Accidents became rarer, but not less deadly
Accidents fell from ~3,560 a year to ~1,250, but the share that were fatal stayed at about 15–21% throughout. Safety progress has **prevented** accidents more than it has made them **survivable**.

![Accidents and fatal rate over time](images/01_trend_count_vs_fatal_rate.png)

### 2. Weather is the biggest severity factor
Only ~7% of accidents happen in poor visibility (IMC), but they are almost **4x as likely to be fatal**.

![Fatal rate by weather](images/02_weather_fatal_rate.png)

### 3. Summer is busiest; winter is deadliest
July has 2.2x as many accidents as January, but Nov–Dec accidents are the most often fatal (~23% against ~16% in summer). Monthly fatal rate tracks the share of IMC accidents (r = 0.87).

![Seasonality](images/03_seasonality.png)

### 4. Training is the least severe operation; business flying among the most
Instructional flights: **9%** fatal. Business: **25%**. In the *same* good weather, business and personal flights are about equal (18% vs 17%): business flights look worse because schedule pressure pushes them into bad weather.

![Fatal rate by purpose of flight](images/04_purpose_fatal_rate.png)

### 5. Single vs twin engine: a Simpson's paradox
Overall, twin-engine accidents look more severe (24% vs 18%). But **in poor weather, twins are much safer (45% vs 64%)**. They are simply flown in IMC far more often.

![Engines by weather](images/05_engines_simpsons_paradox.png)

### 6. The aircraft you choose matters
Fatal rates range from ~5% to ~35% across common small-aircraft families. Models that fly into bad weather more often have deadlier accidents (r = 0.83). The Boeing 737 is the exception: lots of IMC exposure, only ~3% fatal.

![IMC exposure vs fatal rate by model](images/07_imc_vs_fatal_by_model.png)

### Other findings
- **Amateur-built** aircraft accidents are **1.6x** as likely to be fatal, and their share of accidents doubled since the 1980s.
- **Airline (Part 121)** accidents killed **0.8%** of people on board; charter (Part 135) **~14%**; private (Part 91) **~17%**.
- **Balloons** have the lowest fatal rate of any aircraft type (~7%); weight-shift trikes the highest (34%).
- **Alaska** has the 4th-most accidents in the U.S. (with ~0.2% of the population) but the **lowest fatal rate** (11%).
- **Mid-air / multi-aircraft** accidents are 1.7x as likely to be fatal.
- **Modern design alone doesn't lower severity:** Cirrus SR22 accidents (2000–2022) are ~30% fatal, against 11% for the Cessna 172.

---

## ✅ Recommendations

**1. Enter through a structured, professional operation and run it to airline standards.**
Start with Part 135 charter and grow toward Part 121. Adopt airline practices voluntarily: two-pilot crews, a safety management system, formal dispatch.

**2. Make weather the company's #1 safety policy.**
Buy aircraft equipped for instrument flight, keep crews instrument-current, and set weather limits the schedule can never override, especially in winter.

**3. Buy aircraft by role, using the risk scorecard (2000–2022):**

| Role | Recommended (lowest severity) | Higher severity |
|---|---|---|
| Flight training | Cessna 152 / 172 (~10–11% fatal) | Piper PA-28 (~18%) |
| Utility / bush | Piper PA-18 Super Cub, Cessna 170 / 180 (~6–7%) | |
| Helicopter | Schweizer 269, Robinson R22, Bell 47 (~7–11%) | Robinson R44, Bell 206 (~15–18%) |
| Personal / business travel | Cessna 177 / 182 / 210 (~16–18%) | Piper PA-32, Cirrus SR22, Beech A36 (28–32%) |
| All-weather twin | Piper PA-34 Seneca (~22%) | Beech 58, Piper PA-31 (30–33%) |
| Airline service | Boeing 737 (~2%) | |

**4. Fly certified aircraft only, and check each aircraft's accident history by tail number before purchase.**

**5. Plan for winter:** extra weather margins, de-icing and IMC training from November to February.

---

## ⚠️ Limitations & Next Steps

**Limitations**
- No flight-hour or fleet-size data, so the analysis measures **severity**, not accident **frequency**.
- Some fields (`far_description`, `schedule_type`) were partly imputed during cleaning, so results using them are approximate.
- Correlation is not causation: pilot experience, terrain and night flying are not in the data.

**Next steps**
- Add FAA General Aviation Survey flight hours to calculate accidents per 100,000 hours.
- Use `phase_of_flight` to see *when* in a flight severe accidents happen.
- Fit a logistic regression to estimate the probability that an accident is fatal.

---

## 📁 Repository Structure

```
├── data/
│   ├── aviation_data_cleaned.csv        # cleaned U.S. dataset
│   ├── aviation_data_tableau.csv        # prepared data used by the Tableau dashboard
│   └── raw/                             # raw Kaggle files (not tracked by git)
├── notebooks/
│   ├── 01_data_cleaning_and_eda.ipynb   # data understanding & cleaning
│   └── 02_aviation_risk_analysis.ipynb  # preparation, EDA, scorecard, recommendations
├── images/                              # charts used in this README
├── presentation/                        # stakeholder presentation slides
├── requirements.txt
└── README.md
```

---

## 💻 How to Run

```bash
git clone https://github.com/Arasirwa/aviation-accident-risk-analysis.git
cd aviation-accident-risk-analysis

conda create --name aviation-risk python=3.10
conda activate aviation-risk
pip install -r requirements.txt

jupyter notebook notebooks/
```

- `02_aviation_risk_analysis.ipynb` runs directly on the included cleaned data.
- To re-run the cleaning, download `AviationData.csv` and `USState_Codes.csv` from [Kaggle](https://www.kaggle.com/datasets/khsamaha/aviation-accident-database-synopses) into `data/raw/`.

---

## 🧰 Tools

- **Python**: pandas, NumPy, Matplotlib, Seaborn, Plotly
- **Jupyter Notebook**
- **Tableau**: [interactive dashboard](https://public.tableau.com/app/profile/william.arasrwa/viz/complete_17512834785220/Dashboard1) (accidents over time, monthly trends, severity by model, FAR impact, with weather / FAR / schedule filters)
- **Slides**: [stakeholder presentation](presentation/aviation_risk_analysis_presentation.pptx) (opens in PowerPoint, Keynote or Google Slides)

---

## 👤 Author

**William Arasirwa**
GitHub: [@Arasirwa](https://github.com/Arasirwa)

### Acknowledgements
- [NTSB Aviation Accident Database](https://www.ntsb.gov/Pages/AviationQueryv2.aspx) and [Kaggle](https://www.kaggle.com/datasets/khsamaha/aviation-accident-database-synopses) for the data
- [Federal Aviation Administration](https://www.faa.gov/regulations_policies/faa_regulations) for regulation references
- Wikipedia and National Geographic's *Air Crash Investigation* for aviation background
