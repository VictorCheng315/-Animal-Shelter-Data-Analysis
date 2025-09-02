# Austin Animal Shelter Data Analysis

This project explores intake and outcome data from the Austin Animal Center to uncover insights that can improve animal welfare and shelter operations. By analyzing multiple datasets, applying statistical hypothesis testing, and visualizing results, the project highlights patterns in animal intakes, outcomes, and lengths of stay.

## Research Questions

How do intake types correlate with outcomes?
Examined adoption, transfer, euthanasia, and return trends across different intake types.

What are the seasonal trends in intakes and outcomes?
Identified peaks (e.g., May–July) and yearly differences, including the COVID-19 impact in 2020–2021.

Is there a significant difference in length of stay by intake type?
Conducted hypothesis testing to compare stay durations across categories.

## Motivation

Understanding intake–outcome relationships helps shelters:

Optimize resource allocation

Reduce overcrowding

Improve timely adoptions or transfers

Plan staffing and resources during seasonal peaks

## Data & Methods

Datasets:

Intakes

Outcomes

Stray Map

Data Processing: Cleaning, merging by unique Animal IDs

Methods:

Data visualization (matplotlib, seaborn)

Statistical hypothesis testing (t-tests, Levene’s, Shapiro-Wilk, Bonferroni correction)

## Key Results

Intake vs. Outcome:

Strays → mostly adopted or transferred

Owner-surrendered → more adoptions but higher euthanasia proportion

Wildlife & euthanasia requests → mostly euthanized

Seasonal Trends:

Clear peaks in summer (May–July)

COVID-19 years (2020–2021) show reduced activity

Length of Stay:

Strays → longer stays

Owner-surrendered, wildlife, euthanasia requests → shorter stays

Public assist & abandoned animals → no significant difference

## Limitations

Large sample sizes may distort p-values.

Findings are specific to Austin Animal Center and may not generalize.

External factors (COVID-19, community policies) influence outcomes.

## Technologies Used

Python (pandas, numpy, matplotlib, seaborn)

scipy.stats for hypothesis testing

doctest for testing functions and plots
