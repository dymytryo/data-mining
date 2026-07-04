# Higher Education Association Rules

Portfolio project applying association rule mining and collaborative filtering concepts to higher education engagement data.

Original academic project associated with Texas A&M University-Corpus Christi.

## Project Focus

Graduate students often balance coursework, work, and family responsibilities. This project explored whether simple engagement and lifestyle signals could help forecast academic outcomes and support better course planning, workload management, and student advising.

The portfolio version focuses on the applied data mining work:

- Converting student/course attributes into a binary analytical dataset
- Evaluating association rules with support, confidence, and lift
- Interpreting patterns for workload planning and student success
- Framing the results as inputs to course recommendation and advising systems

## Method

The analysis used an anonymized, simplified research dataset derived from a higher education course project. The dataset includes binary indicators for grade outcomes, weekly study time, campus residency, and full-time employment.

Association rules were used because they are easy to explain to non-technical stakeholders and produce interpretable if/then patterns. Collaborative filtering was considered as the broader recommendation-system pattern for future course and study-resource recommendations.

```mermaid
flowchart LR
    A[Research dataset] --> B[Binary feature matrix]
    B --> C[Association rule mining]
    C --> D[Support, confidence, lift]
    D --> E[Student workload insight]
    E --> F[Course planning and advising use cases]
```

## Key Result

The most actionable portfolio-level rule was:

> Students who studied more than 3 hours per week and lived on campus were more strongly associated with earning an A.

The corresponding rule had:

- Support: 5 transactions
- Confidence: 100%
- Lift ratio: 2.167

The related highest-lift rule in the extracted result set was the reverse pattern: students earning an A and living on campus were strongly associated with studying more than 3 hours per week.

This does not prove causation. It shows how interpretable data mining can surface useful patterns for academic advising, course workload planning, and early student-support interventions.

## Project Contents

- [data/student_engagement_binary_sample.csv](data/student_engagement_binary_sample.csv) - cleaned binary sample used for rule mining
- [data/association_rule_results.csv](data/association_rule_results.csv) - extracted association rule outputs
- [diagrams/analysis_workflow.mmd](diagrams/analysis_workflow.mmd) - Mermaid workflow diagram
- [docs/project-summary.md](docs/project-summary.md) - concise project context and portfolio notes

## Skills Demonstrated

- Educational data mining
- Association rule mining
- Collaborative filtering and recommender-system framing
- Feature encoding for analytical modeling
- Interpretable analytics with support, confidence, and lift
- Privacy-conscious portfolio curation
- Translating technical results into stakeholder-facing recommendations

## Publishing Note

The original Word and Excel files are intentionally excluded from the public portfolio because they include course-report formatting, generated model tabs, Office metadata, and names that are not needed for a public portfolio. This project keeps only the cleaned, derived artifacts needed to explain the work professionally.
