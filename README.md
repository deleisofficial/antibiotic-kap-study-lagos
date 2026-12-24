# Antibiotic Use and Antimicrobial Resistance in Urban Lagos

A survey analysis of antibiotic knowledge, attitudes and practice (KAP) among 350 adults in Isolo LCDA, Lagos.

[Case study page](https://deleisofficial.github.io/antibiotic-study.html)

## Question

This study aimed to assess the knowledge, attitudes and practices of antibiotic use among adult residents of Isolo Local Council Development Area, Lagos State, Nigeria. Which sociodemographic factors shape knowledge and attitudes, and why does inappropriate practice persist?

## Data

| Item | Detail |
| --- | --- |
| Design | Cross-sectional online questionnaire |
| Collected | 5 to 28 November 2025 |
| Population | Adult residents of Isolo LCDA, Lagos State |
| Sample | N = 350 |
| Variables | 9 sociodemographic factors, knowledge, attitude, practice |
| Privacy | Only aggregate results are shared. No individual responses are in this repo |

## Tools

IBM SPSS Statistics (v27), Microsoft Excel (data export, cleaning and scoring), Python (verification, charts and logistic regression).

SPSS output excerpt: ![SPSS crosstabs output](images/spss-crosstabs-output.png)

## Method

- **Scoring** (written scoring guide, one point per correct or desirable answer): knowledge out of 23 (good if 13 or more), attitude out of 10 (positive if 6 or more), practice out of 8 (good if 5 or more).
- **Descriptive analysis:** frequencies and row percentages for all variables.
- **Multiple response analysis** for "tick all that apply" questions, so respondent totals are not inflated.
- **Chi-square tests of independence** for 9 factors against knowledge, attitude and practice (27 tests, p < 0.05), with Cramér's V for effect size.
- **Logistic regression** for adjusted effects on practice, knowledge and attitude.

## Results

Overall: 54.3% had good knowledge, 29.1% a positive attitude and 24.0% good practice.

| Outcome | Factor | χ² | p | Cramér's V | Result |
| --- | --- | --- | --- | --- | --- |
| Knowledge | Age group | 17.079 | 0.001 | 0.22 | Good knowledge rose from 34.8% (18 to 25) to 83.3% (60+) |
| Knowledge | Monthly income | 19.397 | 0.001 | 0.24 | 75.0% of the lowest income group (under ₦20,000) had poor knowledge |
| Knowledge | Education | 8.979 | 0.030 | 0.16 | Smaller association |
| Attitude | Education | 27.382 | < 0.001 | 0.28 | 46.0% of the tertiary group had a positive attitude, against 15.5% of the secondary group |
| Practice | All 9 factors | n/a | > 0.05 | n/a | No significant association (smallest p = 0.16) |

### Knowing and doing

![Good practice by knowledge and attitude](images/antibiotic-practice-gap.png)

| Group | Good practice |
| --- | --- |
| Poor knowledge | 16.9% |
| Good knowledge | 30.0% (χ² = 8.203, p = 0.004, V = 0.15) |
| Negative attitude | 18.5% |
| Positive attitude | 37.3% (χ² = 13.866, p < 0.001, V = 0.20) |

After adjusting for age, education and sex, a positive attitude stayed associated with good practice (odds ratio 2.2, 95% CI 1.2 to 4.0, p = 0.009). Knowledge did not (odds ratio 1.6, 95% CI 0.9 to 2.8, p = 0.14). The model explained little (pseudo R² = 0.06). Even so, 70% of people with good knowledge still had poor practice.

### Reasons for taking antibiotics without a prescription

Percentages are of the 340 respondents who answered the question.

| Reason | n | % |
| --- | --- | --- |
| Difficult to access healthcare facilities | 175 | 51.5 |
| Expensive to see a doctor | 99 | 29.1 |
| The doctor would most likely prescribe one | 92 | 27.1 |
| Antibiotics make me feel better faster | 84 | 24.7 |
| I believe antibiotics can cure any illness | 74 | 21.8 |

### Charts

![Knowledge by age and income](images/antibiotic-knowledge.png)

![Attitude by education](images/antibiotic-attitude.png)

![Reasons for taking antibiotics without a prescription](images/antibiotic-barriers.png)

## Recommendations

1. Reduce cost barriers to primary care and improve access to affordable diagnostics.
2. Target education at young adults and low-income groups, and address beliefs and attitudes, not only facts.
3. Clearer antibiotic labelling, community pharmacy engagement, and discouraging symptom-only use.

## Limitations

- Cross-sectional design, so no causal claims. Access and cost are likely barriers, but the survey cannot show they cause misuse.
- Self-reported answers.
- One community. The sample is 56% female, 61% Yoruba and 65% married, so it is not necessarily representative.
- 4 of 27 tests were significant at 0.05. Three remain significant after a Bonferroni correction (p < 0.0019). Education with knowledge does not.
- Some categories are small (the 60+ group has n = 18, and ethnicity has several groups of 1 to 30), so those estimates are imprecise.


## Author

Ayodele Chimunda · [LinkedIn](https://www.linkedin.com/in/ayodele-chimunda/) · [Portfolio](https://deleisofficial.github.io)
