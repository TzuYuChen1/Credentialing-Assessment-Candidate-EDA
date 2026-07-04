# Credentialing Assessment Candidate EDA — Enrollment & Credential Rate Analysis

**An exploratory data analysis project identifying candidate profiles and resource disparities to improve credential outcomes**

📍 University of Minnesota · Carlson School of Management · MSBA Program · MSBA 6411 Exploratory Data Analytics

---

## My Individual Contribution

While this is a collaborative team project, my primary contributions span two areas: data pipeline engineering and strategic analysis.

* **Data Type Standardization & Date Parsing:** Built the final cleaning step in the preprocessing pipeline — unifying null representations, parsing date columns to `datetime64`, enforcing ID column types to prevent scientific notation truncation, and applying regex-based zip code standardization to ensure downstream joins and geographic analysis were reliable.
* **Cluster-Based Strategic Recommendations:** Analyzed the behavioral and performance profiles of the two non-credentialed clusters (Solid Performers and Developing Learners) and developed targeted intervention strategies for each — including a Math-focused resource plan for Cluster 3 and a digital access and online proctoring strategy for Cluster 4, informed by regional disparity findings.

---

## Executive Summary


This project analyzes a large-scale assessment dataset provided by a national educational credentialing organization to understand why a significant share of candidates who begin the program never earn a credential. Using candidate demographics, exam performance, prep resource usage, and regional testing center data, the team built a full data processing pipeline and conducted multi-angle exploratory analysis — including clustering, disparity analysis, and logistic regression — to surface actionable insights for improving credential rates.

The analysis reveals that 59% of enrolled candidates do not complete the assessment, with a sharp drop-off between full exam participation (61.4%) and credential attainment (41.5%). Key findings include that Math is the primary barrier, that testing center density is the only resource variable that significantly predicts credential completion, and that two distinct non-credentialed clusters — Solid Performers and Developing Learners — require fundamentally different interventions.

**Key deliverables:**

- End-to-end data cleaning pipeline covering missing value handling, outlier detection, table joining, categorical encoding, and type standardization
- Exploratory analysis across candidate journey funnels, subject performance, and prep resource usage
- Clustering analysis (agglomerative bottom-up, k=4) identifying four distinct candidate profiles
- Regional disparity analysis with logistic regression modeling enrollment and credential rates
- Strategic recommendations targeting the two non-credentialed clusters

---

## Repository Structure

```text
.
├── notebooks/
│   ├── 01_missing_value_analysis.ipynb             # Missing value analysis & imputation strategy
│   ├── 02_outlier_detection.ipynb                  # IQR-based outlier detection (k=3)
│   ├── 003_candidate_test_join.ipynb                # Join logic between candidate & test tables
│   ├── 04_categorical_encoding.ipynb               # Categorical encoding (qual → quant)
│   ├── 05_data_type_parsing.ipynb                  # Data type fixing & date parsing
│   ├── 06_exploratory_analysis.ipynb               # Candidate journey funnel & prep resource analysis
│   ├── 07_clustering.ipynb                         # Agglomerative bottom-up clustering, k=4 (final model)
│   ├── 08_regional_disparity_analysis.ipynb        # Regional disparity analysis & logistic regression
│   ├── 09_post_hoc_disparity_analysis.ipynb        # Post-hoc disparity analysis by demographics
│   ├── 10_combined_pipeline.ipynb                  # Final notebook combining all steps for submission
│   └── experiments/
│       ├── clustering_kprototypes_cathy.Rmd        # k-prototypes clustering experiment (R)
│       └── clustering_kmedoids_amogha.rmd          # k-medoids clustering experiment (R)
│
├── sql/
│   └── sample_data_script.sql                      # SQL script for data extraction & sampling
│
├── data/
│   └── README.md                                   # Data description & access note
│
└── README.md
```

---

## Data

The dataset was provided by a national educational credentialing organization under a data confidentiality agreement. Raw data is not publicly available and is not included in this repository.

| Table | Description |
|---|---|
| `candidate_table` | Candidate demographics, enrollment status, prep resource usage, income, education background |
| `test_data_table` | Exam attempt records — subject, score, center, date, pass/fail flags |

---

## Data Processing Pipeline

The cleaning pipeline runs across five sequential notebooks, each producing outputs consumed by the next step.

### Step 1 — Missing Value Analysis & Strategy (`01_missing_value_analysis.ipynb`)
**Contributor: Shivanshu Dagur**

Profiles missing values across both tables and applies table-specific imputation rules:

- **Candidate table:** fills categorical fields (`GENDER`, `ETHNICITY`, `PREP_CENTER`) with `"UNKNOWN"`; fills `STUDIED_FOR_ASSESSMENT` with mode; creates a `CREDENTIAL_DATE_MISSING` indicator column
- **Test table:** fills center/location categoricals with `"UNKNOWN"`; fills status flags (`FIRST_COMPLETE`, `FIRST_PASSED`, `MAKE_COMPLETE`, `MAKE_PASSED`) with `0`; adds `*_MISSING` indicator columns for `RESULT_ID`, `SCORE`, and `EXAM_START`

Outputs: `candidate_cleaned.xlsx`, `test_cleaned.xlsx`

### Step 2 — Outlier Detection & Distribution Checks (`02_outlier_detection.ipynb`)
**Contributor: Ankit Cao**

Applies IQR-based outlier detection to all numeric columns in both cleaned tables.

**Threshold selection:** k=1.5 removed 10.28% of test records (too aggressive); k=3.0 was selected as the final threshold.

| Table | Rows Before | Rows Removed | % Removed |
|---|---|---|---|
| Candidate | 5,000 | 51 | 1.02% |
| Test | 27,830 | 2,135 | 7.67% |

Produces histograms and boxplots for each numeric variable post-removal for distribution validation.

Outputs: `2.candidate_outliers removed_k=3.csv`, `2.test_ outliers removed_k=3.csv`, distribution summary CSVs

### Step 3 — Candidate–Test Join (`03_candidate_test_join.ipynb`)
**Contributor: Amogha Yalgi**

Joins the cleaned candidate and test tables into a single analysis-ready dataset. Handles one-to-many relationships (one candidate, multiple exam attempts) and removes records where no matching candidate exists.

Output: `3_candidate_test_attempts.csv`

### Step 4 — Categorical Encoding (`04_categorical_encoding.ipynb`)
**Contributor: Davey Johnson**

Transforms all categorical variables to numeric codes using predefined mappings. Removes `CIVICS` subject rows (focusing analysis on the four core subjects: Math, Science, Reasoning, Social Studies) and drops PII columns (`C_ADDRESS`, `DATE_OF_BIRTH`).

Key encodings include `GENDER` (1–4), `ETHNICITY` (1–3), `ENROLLMENT_STATUS` (1–5), `HIGHEST_GRADE_COMPLETED` (1–9), `LAST_YEAR_INCOME` (1–8), and `EXAM_SUBJECT` (1–4). All `"UNKNOWN"` values encode to `0`.

Output: `4_test_candidate_cleaned_qual_2_quant.xlsx`

### Step 5 — Data Type Fixing & Date Parsing (`05_data_type_parsing.ipynb`)
**Contributor: Tzu-Yu Chen**

Standardizes formats and corrects data types across the merged dataset.

- **Null unification:** consolidates text-based null indicators (`"NULL"`, `"No street address available"`, `"NA"`) into standard `NaN`
- **Date parsing:** converts `ACCOUNT_SETUP_COMPLETE_DATE` and `CREDENTIAL_DATE` to `datetime64[ns]`
- **ID type fixing:** forces `CANDIDATE_ID`, `RESULT_ID`, and `TEST_CENTER_ID` to string format to prevent scientific notation truncation
- **Zip code cleaning:** regex-based standardization — strips non-numeric characters, discards entries ≤ 2 digits, zero-pads 3–4 digit entries (e.g., `"530"` → `"00530"`), truncates to 5-digit standard format

Output: `5_test_candidate_cleaned_final.csv`

---

## Exploratory Analysis

### Candidate Journey Funnel (`06_exploratory_analysis.ipynb`)
**Contributor: Amogha Yalgi**

Tracks how candidates progress from enrollment to credential across the full sample (3,697 candidates after preprocessing).

| Stage | Count | Rate |
|---|---|---|
| Enrolled | 3,697 | 100% |
| Attempted ≥ 1 exam | 3,624 | 98% |
| Attempted all 4 exams | 2,270 | 61.4% |
| Earned credential | 1,534 | 41.5% |

The ~20-point gap between full participation and credential attainment is the central problem the analysis seeks to explain.

**Subject difficulty:** Math is the hardest subject (avg 149.3, closest to the 145 pass threshold); Science leads (avg 154). All subjects sit within a narrow 5-point band above the pass line.

**Prep resource usage:** Online video is the only resource showing a clear positive signal — users score 3.5 points higher and have a 9.7 percentage point higher pass rate. Prep center and adult education class users score lower, likely due to selection bias (struggling candidates seek structured support).

### Clustering Analysis (`07_clustering.ipynb`)
**Contributor: Ankit Cao — Final model selected**

Agglomerative bottom-up hierarchical clustering on candidate-level aggregated data, k=4.

| Cluster | Name | Size | Credential Rate | Key Profile |
|---|---|---|---|---|
| C1 | High Achievers — No Prep Center | 415 | High | High-performing, credentialed; low support resource usage; few retakes |
| C2 | Strong Performers — Online Heavy | 1,118 | High | High-performing, credentialed; high official prep platform and prep center usage |
| C3 | Solid Performers — Prep Supported | 1,667 | **0%** | Near-passing avg score (146); 100% official prep platform usage; Math avg 144 (below threshold) |
| C4 | Developing Learners — No official prep platform | 497 | **0%** | Lowest engagement; 0% official prep platform usage; disproportionately concentrated in Northeast |

### Regional Disparity Analysis (`08_regional_disparity_analysis.ipynb`)
**Contributor: Ankit Cao**

Logistic regression modeling enrollment and credential rates at the state level, controlling for gender, income, education, ethnicity, testing reason, and language.

**Model 1 — Enrollment:** No resource variables are statistically significant.

**Model 2 — Credential:** Testing center density is the only significant predictor (coef. +1.98, p=0.002). Prep coverage and prep center density are not significant.

| Region | Credential Rate | Center Density |
|---|---|---|
| West | 40.9% | 0.26 |
| Northeast | 32.0% | 0.22 |
| South | 31.8% | 0.41 |
| Midwest | 30.1% | 0.30 |

### Post-Hoc Disparity Analysis (`09_post_hoc_disparity_analysis.ipynb`)
**Contributor: Davey Johnson**

Replicates the agglomerative clustering pipeline and extends it with a post-hoc demographic disparity analysis. Examines how gender, race, ethnicity, and income are distributed within and across clusters — identifying which demographic groups are overrepresented in the two non-credentialed clusters relative to their overall sample share.

---

## Recommendations

**Contributor: Tzu-Yu Chen**

Recommendations focus on the two clusters with 0% credential rates: Solid Performers (C3) and Developing Learners (C4).

### Solid Performers (Cluster 3) — Breaking the Last-Mile Barrier

Solid Performers have 100% official prep platform usage, 42.8% prep center support, and an average score of 146 — above the passing threshold overall. Their barrier is Math, where they average 144, just below the 145 cutoff.

**01 — Math-Only Sniper Plan**
Launch intensive online math resources (e.g., math bootcamps) targeted specifically at C3 candidates who have already passed all other subjects. These candidates are already active prep resource users, so digital delivery is appropriate.

**02 — Mirror C2's Persistence**
C3's average test retake rate is 0.86, compared to C2's 1.36. Implement automated retake alerts or retake vouchers to encourage candidates to attempt again after a first failure, replicating the persistence behavior of the high-credential C2 cluster.

**03 — official prep platform Depth Analysis**
C3's high official prep platform usage is not translating to subject success. Analyzing post-report behavior and prep content engagement could help identify where the preparation experience breaks down and optimize content accordingly.

### Developing Learners (Cluster 4) — Bridging the Structural Resource Gap

Developing Learners show the lowest engagement with any support tool (0% official prep platform usage, 13.5% online video usage) and are disproportionately concentrated in the Northeast (36.6% of C4), where testing center density is the lowest of any region (0.22).

**01 — Targeted Digital Outreach**
Auto-connect C4 candidates to online video resources — the one resource with a demonstrated positive impact on scores and pass rates. Current C4 online video usage is only 13.5%, representing significant headroom for improvement.

**02 — Prioritize Online Proctoring**
Rather than waiting for physical testing center expansion in the Northeast, prioritize online proctoring to immediately address the geographic access gap that disproportionately affects this cluster.

---

## Tools & Technologies

| Layer | Technology |
|---|---|
| Data processing | Python · Pandas · NumPy · Regex |
| Statistical modeling | statsmodels (logistic regression) |
| Clustering | scikit-learn (agglomerative clustering) · R (k-prototypes, k-medoids) |
| Visualization | Matplotlib · Seaborn |
| Database | SQL (sampling & extraction) |

---

## Clustering Experiments

Three alternative clustering approaches were explored before selecting the final model.

**k-prototypes (Tzu-Yu Chen)** — explored as an alternative for handling mixed-type data. The agglomerative hierarchical approach was ultimately selected for its stronger cluster interpretability in the context of this project.

**k-medoids (Amogha Yalgi)** — explored as a more robust alternative to k-means for non-Euclidean distances. The agglomerative hierarchical approach was ultimately selected for its stronger cluster interpretability.



---

## Team

**Group 3 — MSBA Live Case**

| Member | Contributions |
|---|---|
| Shivanshu Dagur | Missing value analysis & imputation strategy · Business problem framing |
| Amogha Yalgi | Candidate–test join logic · Candidate journey funnel & prep resource EDA |
| Davey Johnson | Categorical encoding & standardization · Post-hoc disparity analysis · Clustering interpretation |
| Ankit Cao | Outlier detection · Agglomerative clustering (final model) · Regional disparity & logistic regression |
| Tzu-Yu Chen | Data type fixing & date parsing · Final recommendations |

---

## Data Confidentiality Note

This project was conducted under a data confidentiality agreement with the client organization. All data files included in this repository are anonymized sample subsets. No personally identifiable information is included. The client organization is not named in this repository in accordance with the agreement.

---

## Usage and License Note

This repository is shared for academic and portfolio purposes. Please contact the author before reusing or redistributing the code.
