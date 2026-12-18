# Aggregated quantitative survey outputs

This folder contains disclosure-minimized aggregate results supporting Tables 1 and 2 of the IJIES manuscript.

## Contents
- `sample_summary.csv`: respondent counts, sample shares, and case-processing counts.
- `instrument_coverage.csv`: item counts and item-code coverage by competency domain.
- `instrument_reliability.csv`: whole-instrument Cronbach's alpha.
- `competency_descriptives.csv`: median, Q1, Q3, and IQR for student and alumni instruments.
- `source_and_scope.csv`: source-document and page traceability.

## Interpretation and methods
1. The quantitative sample comprises 392 respondents: 281 students and 111 alumni. The 78 pilot participants are included in this total, not additional.
2. The student questionnaire contains 23 items across eight domains; the alumni questionnaire contains 11 items across five domains.
3. `NM` means *not measured*. It is not zero and does not mean alumni lack the competency.
4. All competency scores are self-reported ratings on a five-point Likert scale, not objective measures of workplace performance.
5. The instruments differ in item count and domain coverage. Their scores are reported separately and should not be treated as directly comparable without measurement-equivalence evidence.
6. Cronbach's alpha is an overall instrument-level coefficient, not a domain-specific reliability estimate or evidence of unidimensionality.
7. IQR = Q3 minus Q1. Values are rounded to two decimal places.

## Privacy and release boundary
Only aggregate statistics and instrument structure are included. No respondent-level records, raw responses, identifiers, interview data, or individual assessment records are included.

Do not publish the original `.sav` datasets or full SPSS output PDFs in this public folder without a separate privacy review. The PDFs contain local computer paths and extensive output beyond the aggregate values needed here. The aggregate CSVs are the intended public-release materials.

Questionnaire item wording should be published separately only after confirming copyright, adaptation, and permission conditions.

## Reproducibility limitation
These files are curated aggregate extracts from existing SPSS output pages. They are not a replacement for the `.sav` datasets and do not enable respondent-level reanalysis. No new statistical analysis was run; values were transcribed from SPSS output and cross-checked against the manuscript.
