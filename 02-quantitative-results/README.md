# Quantitative Survey Results

## Purpose

This folder provides aggregate quantitative results supporting the survey-related methods and findings reported in the manuscript *An Evidence-Traceability Approach to Deriving Competency Information Requirements for Higher Education–Industry Alignment*. It contains respondent summaries, instrument coverage, internal-consistency estimates, and descriptive statistics for the student and alumni survey groups.

## Folder contents

- `sample_summary.csv` — respondent counts, sample shares, and case-processing information.
- `instrument_coverage.csv` — item counts and item-code coverage across competency domains for each questionnaire.
- `instrument_reliability.csv` — whole-instrument Cronbach's alpha and case counts for each respondent group.
- `competency_descriptives.csv` — median, first quartile (Q1), third quartile (Q3), and interquartile range (IQR) for each competency domain.
- `source_and_scope.csv` — source-document traceability and the scope of each aggregate extract.
- `DATA_VALIDATION_NOTES.md` — notes on alignment with the manuscript and interpretation of the quantitative results.

## Survey sample and instrument structure

The quantitative dataset comprises 392 respondents: 281 students (71.68%) and 111 alumni (28.32%). The student questionnaire contains 23 items across eight competency domains, while the alumni questionnaire contains 11 items across five domains.

The instrument-development sequence reported in the manuscript comprises a pilot study with 78 respondents, an initial pool of 51 items, and a final set of 34 items: 23 student items and 11 alumni items. The 78 pilot respondents are included within the overall sample of 392 and are not an additional group.

## Interpretation of the results

1. All competency scores are respondents' self-reported ratings on a five-point Likert scale. They are not objective assessments of competency performance or workplace readiness.
2. Student and alumni results are presented separately because the questionnaires differ in item count and competency-domain coverage. The results should not be interpreted as directly comparable measurements without evidence of measurement equivalence.
3. `NM` means *not measured*. It indicates that a competency domain was not included in the alumni questionnaire; it does not represent a score of zero or the absence of that competency among alumni.
4. The alumni questionnaire measures five domains. Collaboration, Cross-Cultural Understanding, and Work Ethics and Attitude are not measured in that questionnaire.
5. Cronbach's alpha is reported at the whole-instrument level: 0.879 for the 23-item student questionnaire (N = 281) and 0.924 for the 11-item alumni questionnaire (N = 111). These coefficients are not domain-specific reliability estimates and do not establish unidimensionality.
6. IQR is calculated as Q3 minus Q1. Descriptive values are reported to two decimal places.

## Data privacy and public-release scope

The folder contains aggregate statistics and instrument-structure summaries. It does not include respondent-level records, raw survey responses, personal identifiers, or individual assessment records.

The original SPSS output files and respondent-level `.sav` datasets are not included in this public folder. The aggregate CSV files provide the quantitative information needed to inspect the results reported in the manuscript while maintaining a minimized public-data release.

## Reproducibility and source traceability

The CSV files are curated aggregate extracts transcribed from the identified SPSS output and checked against the corresponding quantitative tables in the latest manuscript. They support inspection of the reported aggregate results but do not replace the original respondent-level dataset or enable independent respondent-level reanalysis.

No new statistical analysis is represented as having been performed in preparing this repository folder. Source documents and page locations are recorded in `source_and_scope.csv`.
