# DDSA-data-science-projects
Data science projects: PCCI patient readmission and Texas schools analysis

\!\[PCCI dashboard\]\
(pcci_dashboard.png\)

\[View the interactive dashboard on Tableau Public\]\(https://public.tableau.com/views/PCCIVisualAnalytics-March2026_17737963584500/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link\)

\!\[TX schools dashboard\]\
(tx_schools_dashboard.png\)

\[View the interactive dashboard on Tableau Public\]\(https://public.tableau.com/views/TXHighSchoolsVisualAnalytics-March2026/Dashboard1?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link\)

**Texas High Schools Analysis**

**Tech Stack & Tools:**

Data Manipulation & Missingness: pandas, missingno

Exploratory Profiling & Feature Associations: ydata-profiling (interactive HTML report), dython

Machine Learning & Cross-Validation: PyCaret (pycaret.regression), Huber Regressor (huber), 10-fold cross-validation

Data Visualisation & BI: Tableau (dashboards and comparative charts)

Environment: Google Colab

**Key Insights & Methodology:**

Tableau Visual Exploration: Built interactive dashboards to examine how school resources and student socioeconomic context relate to Standard Score, specifically highlighting % Free/Reduced Lunch vs. Standard Score and Student-Teacher Ratio vs. Standard Score.

Data Cleaning & Missingness (pandas & missingno): Checked column types and completeness, cleaned the dataset, and plotted missing value proportions with missingno before modelling.   

Feature & Association Analysis (dython): Evaluated relationships across numeric, categorical, and boolean features with Standard Score as the target variable.  

Interactive Profiling (ydata-profiling): Generated a detailed profiling report exported as an interactive HTML file covering distributions, correlations, and data quality alerts (such as class imbalance in indicators like Is Magnet and Is Virtual, skewness, and correlations).   

Regression Modelling (PyCaret on Google Colab): Configured a PyCaret regression pipeline with Standard Score (y) as the target, compared candidate regressors, performed 10-fold cross-validation using Huber Regressor (huber), selected as the best fit for the dataset and target, and generated standard score predictions across Texas schools.
