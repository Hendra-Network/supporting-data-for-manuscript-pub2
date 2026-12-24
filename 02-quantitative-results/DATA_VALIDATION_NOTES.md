# Quantitative Data Documentation and Interpretation

## Purpose

This document describes the quantitative resources provided in this folder and explains how they support the survey methods and findings reported in the manuscript *An Evidence-Traceability Approach to Deriving Competency Information Requirements for Higher Education–Industry Alignment*. The CSV files organize the respondent profile, questionnaire coverage, internal consistency, and descriptive competency results for public inspection.

## Respondent profile and instrument structure

The quantitative survey involved 392 respondents: 281 students (71.68%) and 111 alumni (28.32%). The two respondent groups are documented separately to reflect the structure and coverage of their respective questionnaires.

The student questionnaire contains 23 items covering eight non-academic competency domains, while the alumni questionnaire contains 11 items covering five domains. The instrument-development process reported in the manuscript involved a pilot study with 78 respondents, an initial pool of 51 items, and a final set of 34 questionnaire items: 23 for students and 11 for alumni. The pilot respondents are included within the overall survey sample of 392.

## Instrument coverage

The student and alumni questionnaires provide complementary perspectives on the competency domains included in the study. The student instrument covers Critical Thinking, Communication, Collaboration, Creativity, Digital Literacy, Career Self-Reliance, Cross-Cultural Understanding, and Work Ethics and Attitude. The alumni instrument covers five domains, as documented in `instrument_coverage.csv`.

The coverage table records the number of items and item codes assigned to each domain in each questionnaire. Its `TOTAL` row summarizes the questionnaire item counts (23 student items and 11 alumni items). Across the instruments, the student questionnaire covers eight domains and the alumni questionnaire covers five domains. The domain-level `alumni_measurement_status` field is left blank in the `TOTAL` row because it is not a domain-level status.

The notation `NM` (*not measured*) identifies a competency domain that is outside the coverage of the alumni questionnaire. It is a documentation label for instrument coverage and is not a numerical score.

## Internal consistency

The internal consistency of each questionnaire is summarized using Cronbach's alpha at the whole-instrument level. The student questionnaire has an alpha coefficient of 0.879 (23 items; N = 281), and the alumni questionnaire has an alpha coefficient of 0.924 (11 items; N = 111).

These coefficients describe the internal consistency of each questionnaire as administered to its respondent group. The estimates are reported separately and at the instrument level, consistent with the analysis documented for the study.

## Competency descriptive statistics

`competency_descriptives.csv` presents the median, first quartile (Q1), third quartile (Q3), and interquartile range (IQR) for each competency domain. Results are organized separately for students and alumni according to the coverage of each questionnaire.

The median and quartile statistics summarize the distribution of respondents' self-reported ratings on the five-point Likert scale. IQR is calculated as Q3 minus Q1. These descriptive results provide an overview of the response patterns across the competency domains included in each instrument.

## Respondent case information

In `sample_summary.csv`, `valid_cases_reliability` and `excluded_cases_reliability` report the case-processing counts for the whole-instrument reliability analysis. The field `missing_in_composite_descriptives` records the number of cases with missing composite descriptive results for each respondent group. The reported value of zero indicates that no cases were recorded as missing for this summary.

## Data organization and source traceability

The CSV files have complementary documentation roles:

| File | Description |
|---|---|
| `sample_summary.csv` | Summarizes respondent counts, sample proportions, reliability case counts, and missing composite descriptive cases. |
| `instrument_coverage.csv` | Documents item counts and competency-domain coverage for the student and alumni questionnaires. |
| `instrument_reliability.csv` | Reports whole-instrument Cronbach's alpha coefficients and their corresponding analysis cases. |
| `competency_descriptives.csv` | Provides median, Q1, Q3, and IQR for the measured competency domains. |
| `source_and_scope.csv` | Records the source materials, locations, and scope associated with the aggregate data extracts. |

The aggregate extracts are organized with reference to the quantitative SPSS outputs and the corresponding tables and descriptions in the current manuscript, `Draft eng 3 20_1206_(2027) IJIES_Format.docx`. The source and scope information guides readers to the origin and intended coverage of each data resource.

## Relationship to the manuscript

Folder 02 supports the manuscript's quantitative results by presenting the survey sample, instrument structure, internal consistency, and competency descriptive statistics. These results form one component of the broader empirical evidence integrated in the study.

The quantitative findings are interpreted alongside qualitative interview evidence and contextual references, with each source retaining its distinct contribution. The survey data describe patterns in respondents' self-reported competency ratings, while the other evidence sources contribute additional perspectives for identifying and interpreting competency-related information needs.

## Public data release

This folder provides aggregate quantitative results and instrument-structure summaries for research transparency and reference. The files are organized to help readers examine the quantitative evidence reported in the manuscript and trace the relationship between the survey instruments, respondent groups, and descriptive findings.
