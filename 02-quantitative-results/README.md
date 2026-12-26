# Quantitative Survey Results

## Purpose

This folder presents the aggregate quantitative results that support the survey methods and findings reported in the manuscript *An Evidence-Traceability Approach to Deriving Competency Information Requirements for Higher Education–Industry Alignment*. It brings together the respondent profile, questionnaire coverage, whole-instrument internal consistency, and descriptive statistics for the student and alumni survey groups.

## Folder contents

- `sample_summary.csv` — respondent counts, sample proportions, reliability case counts, and the number of cases with missing composite descriptive results.
- `instrument_coverage.csv` — item counts and item-code coverage across competency domains for each questionnaire.
- `instrument_reliability.csv` — whole-instrument Cronbach's alpha coefficients and corresponding analysis case counts.
- `competency_descriptives.csv` — median, first quartile (Q1), third quartile (Q3), and interquartile range (IQR) for each competency domain.
- `source_and_scope.csv` — source-document traceability and the scope of each aggregate extract.
- `DATA_VALIDATION_NOTES.md` — supplementary documentation on the quantitative results and their relationship to the manuscript.

## Survey sample and instrument structure

The quantitative survey involved 392 respondents: 281 students (71.68%) and 111 alumni (28.32%). The student questionnaire contains 23 items covering eight non-academic competency domains. The alumni questionnaire contains 11 items covering five domains.

The instrument-development process reported in the manuscript comprised a pilot study with 78 respondents, an initial pool of 51 items, and a final set of 34 questionnaire items: 23 for students and 11 for alumni. The 78 pilot respondents are included within the overall sample of 392.

## Interpreting the results

1. Competency scores summarize respondents' self-reported ratings on a five-point Likert scale and describe their perceptions of the competency domains addressed by each questionnaire.
2. Student and alumni descriptive results are presented separately to reflect the item counts and competency-domain coverage of their respective questionnaires.
3. `NM` means *not measured*. It identifies a competency domain that is outside the coverage of the alumni questionnaire; it is a coverage notation, not a numerical score.
4. The alumni questionnaire covers five domains. Collaboration, Cross-Cultural Understanding, and Work Ethics and Attitude are not included in that questionnaire.
5. Cronbach's alpha is reported at the whole-instrument level: 0.879 for the 23-item student questionnaire (N = 281) and 0.924 for the 11-item alumni questionnaire (N = 111). These are instrument-level internal-consistency estimates, not domain-specific coefficients.
6. IQR is calculated as Q3 minus Q1. Descriptive values are reported to two decimal places.

## Data organization and case information

In `sample_summary.csv`, `valid_cases_reliability` and `excluded_cases_reliability` refer to the case-processing information for the whole-instrument reliability analysis. The field `missing_in_composite_descriptives` records the number of cases with missing composite descriptive results for each respondent group. A value of zero indicates that no cases were recorded as missing for this summary.

In `instrument_coverage.csv`, the `TOTAL` row summarizes the number of questionnaire items: 23 student items and 11 alumni items. The domain coverage comprises eight student domains and five alumni domains. The `alumni_measurement_status` field is used for domain-level rows; it is therefore left blank in the `TOTAL` row.

## Data privacy and public-release scope

The folder contains aggregate statistics and questionnaire-structure summaries. It does not contain respondent-level records, raw survey responses, personal identifiers, or individual assessment records. The public release is organized to provide access to the quantitative results reported in the manuscript while presenting the findings at an aggregate level.

## Source traceability and reproducibility

The CSV files are curated aggregate extracts transcribed from the identified SPSS statistical outputs and organized with reference to the corresponding tables and descriptions in the current manuscript. `source_and_scope.csv` records the source document, document type, source location, content, and corresponding repository file for each extract.

These files support inspection of the reported aggregate results. They are not respondent-level data and are not intended to serve as a replacement for the original survey dataset. No new statistical analysis is represented as having been performed in preparing this repository folder.

## Copyright and Usage Notice

The materials in this folder are subject to the repository's **All Rights Reserved** policy. Public access is provided for reading, scholarly review, and limited academic citation in accordance with applicable copyright law.

Reproduction, redistribution, reuse, translation, modification, adaptation, or commercial use requires prior written permission from the relevant copyright holder, unless otherwise permitted by applicable law.

Third-party materials remain subject to their respective rights and licensing conditions.

See the repository's root `README.md` for the complete usage restrictions.
