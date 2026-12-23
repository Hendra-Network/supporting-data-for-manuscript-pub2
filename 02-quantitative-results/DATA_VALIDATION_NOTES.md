# Quantitative Data Documentation and Interpretation

## Purpose

This document describes the quantitative data resources provided in this folder and explains how they support the survey methods and findings reported in the manuscript *An Evidence-Traceability Approach to Deriving Competency Information Requirements for Higher Education–Industry Alignment*. The accompanying CSV files present an organized record of the respondent profile, questionnaire coverage, internal consistency, and descriptive competency results. Together, they enable readers to examine the quantitative evidence underlying the manuscript's empirical discussion.

## Respondent Profile and Instrument Structure

The quantitative survey comprises 392 respondents: 281 students (71.68%) and 111 alumni (28.32%). The two respondent groups are documented separately to reflect the structure and coverage of their respective questionnaires.

The student questionnaire contains 23 items covering eight non-academic competency domains, while the alumni questionnaire contains 11 items covering five domains. The instrument-development process reported in the manuscript involved a pilot study with 78 respondents, an initial pool of 51 items, and a final set of 34 questionnaire items: 23 for students and 11 for alumni. The pilot respondents are included within the overall survey sample of 392.

## Instrument Coverage

The student and alumni questionnaires provide complementary perspectives on the competency domains included in the study. The student instrument covers Critical Thinking, Communication, Collaboration, Creativity, Digital Literacy, Career Self-Reliance, Cross-Cultural Understanding, and Work Ethics and Attitude. The alumni instrument covers five domains, as documented in `instrument_coverage.csv`.

The coverage table records the number of items assigned to each domain in each questionnaire. This item-level overview helps readers understand the scope of the survey measures and the basis on which the student and alumni descriptive profiles are presented.

The notation `NM` (*not measured*) identifies a competency domain that is outside the coverage of the alumni questionnaire. It is a documentation label for instrument coverage and is not a numerical score.

## Internal Consistency

The internal consistency of each questionnaire is summarized using Cronbach's alpha at the whole-instrument level. The student questionnaire has an alpha coefficient of 0.879 (23 items; N = 281), and the alumni questionnaire has an alpha coefficient of 0.924 (11 items; N = 111).

These coefficients describe the internal consistency of the respective questionnaire as administered to each respondent group. Reporting the estimates separately preserves the distinction between the two instruments and makes their respective item counts and analysis cases transparent. The results are presented at the instrument level, consistent with the analysis reported in the manuscript.

## Competency Descriptive Statistics

`competency_descriptives.csv` presents the median, first quartile (Q1), third quartile (Q3), and interquartile range (IQR) for each measured competency domain. Results are organized separately for students and alumni, following the coverage of each questionnaire.

The median and quartile statistics provide a concise description of the distribution of respondents' self-reported ratings on the five-point Likert scale. IQR is calculated as Q3 minus Q1. The reported values support the manuscript's description of variation across competency domains and respondent groups.

The survey findings represent respondents' self-reported perceptions of the competencies addressed by the questionnaire. They provide empirical insight into how students and alumni assessed the domains included in their respective instruments.

## Data Organization and Source Traceability

The CSV files in this folder have complementary documentation roles:

| File | Description |
|---|---|
| `sample_summary.csv` | Summarizes respondent counts, sample proportions, and questionnaire-specific case information. |
| `instrument_coverage.csv` | Documents item counts and competency-domain coverage for the student and alumni questionnaires. |
| `instrument_reliability.csv` | Reports whole-instrument Cronbach's alpha coefficients and their corresponding analysis cases. |
| `competency_descriptives.csv` | Provides median, Q1, Q3, and IQR for the measured competency domains. |
| `source_and_scope.csv` | Records the source materials and scope associated with the aggregate data extracts. |

The aggregate extracts are organized with reference to the quantitative SPSS outputs and the corresponding tables and descriptions in the latest manuscript, `Draft eng 3 20_1206_(2027) IJIES_Format.docx`. The source and scope information provides readers with a guide to the origin and intended use of each data resource.

## Relationship to the Manuscript

Folder 02 supports the manuscript's quantitative results by providing a transparent and accessible presentation of the survey sample, instrument structure, internal consistency, and competency descriptive statistics. These results form one component of the broader empirical evidence integrated in the study.

The quantitative findings are interpreted alongside the qualitative interview evidence and contextual references, with each source retaining its distinct contribution. The survey data describe patterns in respondents' self-reported competency ratings, while the other evidence sources contribute additional perspectives for identifying and interpreting competency-related information needs.

## Public Data Release

This folder provides aggregate quantitative results and instrument-structure summaries for research transparency and reference. The files are designed to help readers understand the quantitative evidence reported in the manuscript and trace the relationship between the survey instruments, respondent groups, and descriptive findings.

The public release focuses on aggregate outputs and supporting documentation. This organization makes the reported quantitative results accessible while keeping the repository aligned with the scope of the manuscript and the research data documentation.
