# Data Analytics & Applied Statistics Portfolio

A collection of end-to-end data analysis projects applying statistical inference, exploratory data analysis (EDA), and interactive application development to real-world business problems across retail, environmental, and mobility domains.

---

## About This Repository

Each project in this portfolio follows a consistent approach: validate the data, explore it visually, apply rigorous statistical methods to test assumptions, and translate findings into clear, actionable recommendations. Together, they demonstrate the ability to work across the full analytics lifecycle — from raw data to business decision-making — using Python's data science and visualization stack, with hands-on experience extending into interactive AI-powered applications.

| Project | Domain | Core Technique | Outcome |
|---|---|---|---|
| [Walmart Customer Purchase Analysis](#1-walmart-customer-purchase-behavior-analysis) | Retail | Central Limit Theorem, Confidence Intervals | Demographic targeting recommendations |
| [Yulu Bike Rental Demand Analysis](#2-yulu-bike-rental-demand-analysis) | Micro-Mobility | Hypothesis Testing, ANOVA, Chi-Square | Operational & demand-driver insights |
| [Forest Degradation Dashboard](#3-forest-degradation-monitoring-dashboard) | Environmental / AI | Interactive Dashboard, Generative AI Integration | Deployed data app with AI features |

---

## 1. Walmart Customer Purchase Behavior Analysis

**Objective:** Determine whether customer demographics (gender, age, marital status) drive statistically meaningful differences in spending, to guide Walmart's marketing and inventory strategy.

**Approach:**
- Cleaned and profiled 550,000+ transaction records across 10 features
- Performed univariate and bivariate EDA using count plots, histograms, and box plots
- Applied bootstrap resampling (1,000 iterations) and the Central Limit Theorem to construct confidence intervals (80–99%) for average spend across demographic segments

**Key Findings:**
- No statistically significant difference in spend between genders or marital status — confidence intervals overlap substantially
- The 26–35 age group represents the largest customer segment
- City B holds the largest customer base, followed by City C and City A
- Purchase amounts are right-skewed, with most transactions under $10,000

**Business Impact:** Recommended shifting from assumption-driven, demographic-targeted campaigns toward broad, segment-agnostic promotions backed by statistical evidence — directly challenging conventional retail targeting assumptions.

**Tech Stack:** Python, pandas, NumPy, Matplotlib, Seaborn

---

## 2. Yulu Bike Rental Demand Analysis

**Objective:** Identify which operational and environmental factors (working day, season, weather) significantly affect bike rental demand for Yulu, India's micro-mobility platform, to support fleet and resource planning.

**Approach:**
- Analyzed 10,886 hourly rental records across 12 features
- Applied a battery of inferential statistical tests suited to each question:
  - **Independent t-tests** to compare rental counts between working and non-working days
  - **One-way ANOVA & Kruskal-Wallis tests** to compare rental demand across seasons
  - **Chi-square test of independence** to test the relationship between season and weather
  - **Two-way ANOVA** to assess the interaction effect of weather and season on rental counts
  - **Shapiro-Wilk and Levene's tests** to validate normality and variance assumptions underlying the analysis

**Key Findings:**
- Season and weather are statistically dependent on each other (χ² p < 0.001)
- Rental demand differs significantly across all four seasons (ANOVA p < 0.001), with Summer and Fall showing the highest average demand
- Weather conditions significantly affect rental counts, with clear demand drop-off in poor weather (heavy rain/snow)
- No statistically significant difference in total rentals between working days and non-working days

**Business Impact:** Provided a statistically validated demand model isolating which factors (season, weather) genuinely drive rental volume, enabling more precise fleet allocation and seasonal capacity planning.

**Tech Stack:** Python, pandas, NumPy, SciPy, statsmodels, Matplotlib, Seaborn

---

## 3. Forest Degradation Monitoring Dashboard

**Objective:** Build an interactive, deployable dashboard to visualize global forest cover change (2000–2020) by country, paired with generative AI features to support environmental awareness campaigns.

**Approach:**
- Processed global forest cover data to calculate forest loss and percentage loss by country
- Built an interactive **Streamlit web application** featuring:
  - A dynamic Plotly bar chart ranking countries by forest loss percentage
  - A country-level lookup tool displaying forest area trends
  - An integrated **text-generation model** (free GPT-2 from Hugging Face, run locally) to generate environmental awareness slogans on demand, with no paid API
- Deployed the app for live access using ngrok tunneling

**Key Findings:**
- Egypt, Côte d'Ivoire, and Nicaragua show the steepest percentage declines in forest cover between 2000 and 2020
- Global aggregate forest cover shows a measurable downward trend over the two-decade period

**Business/Technical Impact:** Demonstrated the ability to move beyond static analysis into a deployed, interactive product — combining data visualization, web app development, and applied generative AI in a single workflow.

**Tech Stack:** Python, pandas, Plotly, Streamlit, Hugging Face Transformers, ngrok

---

## Skills Demonstrated Across This Portfolio

- **Statistical Inference:** Hypothesis testing, confidence intervals, ANOVA, chi-square tests, normality and variance testing
- **Exploratory Data Analysis:** Large-scale data profiling and visualization (10K–550K+ records)
- **Application Development:** Building and deploying interactive data applications with Streamlit
- **Applied AI:** Integrating generative AI models into functional tools
- **Business Translation:** Converting statistical results into clear, actionable recommendations for non-technical stakeholders

---

## How to Run

Each project notebook is self-contained and designed to run in Google Colab.

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels streamlit plotly transformers
```

1. Open the relevant `.ipynb` file in Google Colab.
2. Upload the corresponding dataset (`walmart_data.csv`, `yulu.csv`, or `forest_degrad.csv`). The datasets are not stored in this repository.
3. Run all cells sequentially.

For the Forest Degradation Dashboard, the notebook writes the Streamlit app to `app.py` (using `%%writefile`) and serves it through ngrok. To run the app locally instead, run the notebook cell that creates `app.py`, then:
```bash
streamlit run app.py
```
The ngrok step needs your own ngrok auth token. The notebook reads it from the `NGROK_AUTHTOKEN` environment variable or asks for it when the cell runs, so no token is stored in the notebook. The optional AI poster uses a free Hugging Face token from the `HF_TOKEN` environment variable.

---

## Repository Structure

```
.
├── WALMART_CASE_STUDY.ipynb         # Walmart customer purchase behavior analysis
├── YULU_Business_Case_Study.ipynb   # Yulu bike rental demand analysis
├── forest_degradation.ipynb         # Forest degradation dashboard (generates app.py)
└── README.md
```

---

## Contact

**Akshay Patel**
AI Engineer — Agentic Systems & Enterprise Data
[akshaypatelka@gmail.com]
