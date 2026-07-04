# Project Summary

## Context

This project, associated with Texas A&M University-Corpus Christi, reviewed scholarly work on educational data mining and applied association rule mining to a simplified higher education dataset. The applied problem was student workload management: graduate students may underestimate course time commitments, which can contribute to burnout, poor performance, and a weaker academic experience.

## Portfolio Framing

The public version highlights the data engineering and analytics value:

- Transforming course/student attributes into an analysis-ready binary matrix
- Producing clean, shareable data artifacts from a raw workbook
- Evaluating association rules through support, confidence, and lift
- Translating rule outputs into advising and course-planning recommendations
- Treating collaborative filtering as a future recommendation-system extension

## Data

The cleaned sample contains 26 anonymized student-level records with grade indicators and three explanatory attributes:

- Studied more than 3 hours per week
- Campus resident
- Full-time job of 35+ hours per week

The public dataset is intentionally narrow. It is enough to demonstrate the association-rule workflow without publishing raw classroom files, generated model internals, or unnecessary personal metadata.

## Interpretation

The most useful finding was that students who studied more than 3 hours per week and lived on campus were associated with a higher likelihood of earning an A. A related reverse-direction rule had the highest lift in the extracted result set. Both should be treated as interpretable patterns, not causal claims.

In a production education analytics setting, this pattern could feed:

- Course workload planning
- Early advising triggers
- Personalized study recommendations
- Course recommendation systems
- Student support dashboards

## Tooling Note

The original classroom analysis used spreadsheet tooling. The portfolio version does not emphasize that tooling because the enduring value is the data mining method, the feature design, and the stakeholder interpretation.
