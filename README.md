# Memory Performance Under Different Audio Conditions

A reproducible statistical analysis investigating how different background audio conditions influence short-term memory performance using a Randomized Complete Block Design (RCBD) and Analysis of Variance (ANOVA) in R.

## Overview
This project investigates whether background audio influences short-term memory performance using a controlled experimental design.

Unlike many academic analytics projects that rely on publicly available datasets, this study involved designing the experiment, recruiting participants, collecting the data, cleaning the dataset, performing statistical analysis, validating model assumptions, and interpreting the results using a fully reproducible workflow in R.

The analysis uses a Randomized Complete Block Design (RCBD), ANOVA, Bonferroni-adjusted pairwise comparisons, and model diagnostics to evaluate whether memory performance differs under three listening conditions:

- No Music
- Soft Music (with a volume level at 50 %)
- Rock Music (with a volume level at 100 %)

---

## Results Preview

The figure below summarizes the distribution of memory misses across the three experimental audio conditions. Individual participant observations are overlaid to illustrate within-group variability.
![Memory Misses by Audio Condition](images/boxplot-misses.png)

---

## Why This Project?
Most analytics portfolios focus on analyzing existing datasets.

This project demonstrates a broader analytical skill set by covering the complete experimental workflow:
- Designing a controlled experiment
- Collecting primary data
- Cleaning and transforming raw data
- Performing statistical modelling
- Validating model assumptions
- Interpreting results
- Communicating findings

This mirrors many real-world analytics projects where data must first be generated, validated, and prepared before meaningful analysis can begin.

---

## Research Question

> Does background music significantly influence short-term memory performance during a standardized memory-matching task?

---

## Experimental Design
The experiment was conducted using a **Randomized Complete Block Design (RCBD)**.

- 30 participants
- Three audio conditions
  - No Music
  - Soft Music (with a volume level at 50 %)
  - Rock Music (with a volume level at 100 %)
- Every participant completed all three conditions
- Participants served as blocks to account for differences in baseline memory ability
- Treatment order was randomized to reduce learning effects

**Primary Response Variable**:
- Number of misses

**Secondary Response Variable**:
- Number of moves

---

## Analytical Workflow

The analysis followed a fully reproducible workflow in **R** using R Markdown, allowing the entire project—from raw data import to final statistical interpretation—to be reproduced with a single document.

### 1. Data Collection
- Recruited 30 participants
- Conducted a controlled memory-matching experiment under three audio conditions
- Randomized treatment order to minimize learning effects
- Recorded the number of misses (primary response) and moves (secondary response)

### 2. Data Preparation
- Imported the raw dataset from Excel
- Cleaned and standardized variable names
- Removed incomplete observations
- Converted the dataset from wide to long format
- Created analysis-ready factors for participants and treatments

### 3. Exploratory Data Analysis
- Verified data integrity
- Examined treatment distributions using summary statistics
- Visualized participant performance using boxplots with individual observations
- Checked for missing values and potential outliers

### 4. Statistical Analysis
- Fit a Randomized Complete Block Design (RCBD) ANOVA model
- Accounted for participant-to-participant variability through blocking
- Conducted Bonferroni-adjusted pairwise comparisons using estimated marginal means
- Evaluated model assumptions through diagnostic plots and the Shapiro-Wilk normality test

### 5. Interpretation
- Interpreted statistical significance
- Discussed practical implications of the findings
- Documented limitations and opportunities for future work

---

## Technologies Used

| Category | Tools |
|----------|-------|
| Programming | R, RStudio |
| Data Manipulation | tidyverse, dplyr, tidyr |
| Statistical Analysis | ANOVA, RCBD, Estimated Marginal Means, Bonferroni Adjustment |
| Data Visualization | ggplot2 |
| Reporting | R Markdown |
| Version Control | Git, GitHub |

---

## Key Findings
The statistical analysis identified several notable findings regarding the relationship between background audio and short-term memory performance.

- A **Randomized Complete Block Design (RCBD) ANOVA** found a statistically significant effect of background audio on memory performance (**F(2, 58) = 4.536, p = 0.0148**).

- **Participant variability** was also highly significant (**F(29, 58) = 4.536, p < 0.001**), demonstrating substantial differences in baseline memory ability between individuals and supporting the use of a blocked experimental design.

- **Bonferroni-adjusted pairwise comparisons** showed that participants made significantly more memory errors while listening to **Rock Music** compared with **No Music** (**p = 0.0117**).

- No statistically significant differences were observed between the **No Music** and **Soft Music** conditions or between the **Soft Music** and **Rock Music** conditions after adjusting for multiple comparisons.

- Model diagnostics, including residual plots and the **Shapiro-Wilk normality test** (**p = 0.0744**), indicated that the assumptions of the ANOVA were reasonably satisfied.

---

## What This Project Demonstrates

This project demonstrates practical experience with:

- Designing and executing a controlled statistical experiment
- Collecting and validating primary research data
- Building reproducible analytical workflows using R and R Markdown
- Cleaning and transforming raw datasets into analysis-ready formats
- Applying Randomized Complete Block Design (RCBD) methodology
- Performing ANOVA and multiple comparison procedures
- Evaluating statistical assumptions through model diagnostics
- Communicating technical findings through data visualization and written reporting

---

## How to Reproduce
This project was developed using **R (Version 4.x)** and **Rstudio (Version 2026.06.0+242)**.

### Clone the Repository
```bash
git clone https://github.com/boraanik/memory-performance-audio-analysis.git
```

Open the project

Run

renv::restore()

Open memory_performance_audio_analysis.Rmd

Knit
### Install Required Packages
The project uses the following R packages:
- tidyverse
- readxl
- janitor
- here
- emmeans
- broom
- knitr
- kableExtra
- gt

### Project Workflow Directory

1. Open the project in **RStudio**.
2. Ensure the raw Excel file located in the 'data/raw/'.
3. Open 'memory_performance_audio_analysis.rmd' located in the project root.
4. knit the document to reproduce the complete analysis, including:
   - Data import
   - Data cleaning
   - Exploratory Data Analysis (EDA)
   - RCBD ANOVA
   - Bonferroni-adjusted pairwise comparisons
   - Model diagnostics
   - Final statistical interpretation
All tables and figures are generated directly from the raw data during execution.

---

## Real-World Applications

Although this experiment focuses on memory performance under different audio conditions, the analytical workflow is directly transferable to many real-world applications.

Examples include:

- Evaluating workplace productivity under different environmental conditions.
- Assessing user experience during product or software usability testing.
- Measuring the effectiveness of educational interventions and study environments.
- Comparing operational process improvements while accounting for participant or operator variability.
- Designing and analyzing controlled A/B experiments in business analytics.

The statistical techniques demonstrated in this project—experimental design, blocking, ANOVA, post-hoc comparisons, and model diagnostics—are widely used across business analytics, operations research, healthcare, manufacturing, and behavioral science.

---

## Future Improvements

Several opportunities exist to extend this analysis:

- Increase the participant sample size to improve statistical power.
- Evaluate additional genres of background audio, such as classical, jazz, or instrumental music.
- Measure task completion time alongside memory performance to provide a broader assessment of cognitive efficiency.
- Investigate interactions between participant characteristics (e.g., age group or music preference) and treatment effects.
- Compare repeated-measures ANOVA and mixed-effects models to evaluate alternative analytical approaches for repeated observations.

---

## Skills Demonstrated

- Experimental Design
- Randomized Complete Block Design (RCBD)
- Analysis of Variance (ANOVA)
- Multiple Comparison Procedures
- Bonferroni Adjustment
- Exploratory Data Analysis (EDA)
- Data Cleaning & Transformation
- Statistical Modeling
- Data Visualization
- R Programming
- Reproducible Research
- Git & GitHub

## Acknowledgements

This project was originally inspired by an experimental design assignment completed as part of a university statistics course. The repository has since been rebuilt to improve reproducibility, documentation, statistical methodology, and project organization for portfolio purposes.