# Data Interpretation Guidelines

## Purpose

These guidelines describe important interpretation rules for the public CSV files and research summaries in this repository. They are intended to reduce ambiguity and prevent conclusions that exceed the available evidence.

## Respondent groups and questionnaire coverage

The survey includes 281 active students and 111 alumni (392 respondents in total). The pilot study involved 78 respondents and is included within that total.

The student questionnaire contains 23 items and covers all eight competency domains. The alumni questionnaire contains 11 items and covers five domains.

The following domains were not measured by the alumni questionnaire:
- Collaboration
- Cross-Cultural Understanding
- Work Ethics and Attitude

For alumni, these domains must be treated as **not measured**. They must not be coded or interpreted as zero, as a low score, or as evidence that the competency is absent.

## Self-reported questionnaire data

Questionnaire responses represent respondents' self-reported perceptions. They are not, by themselves, objective demonstrations of competency or independently verified performance evidence.

Avoid describing survey scores as direct measurements of actual workplace performance unless separate evidence supports that interpretation.

## Comparability between students and alumni

The student and alumni questionnaires differ in item count, wording, and competency coverage. Comparisons between groups must therefore be interpreted cautiously. Do not assume measurement equivalence or treat all domain scores as directly comparable merely because the response scale is similar.

Always identify the respondent group, instrument, item coverage, and analysis basis when reporting a result.

## Reliability coefficients

The reported Cronbach's alpha values are for each complete questionnaire:
- Students: 0.879 across 23 items.
- Alumni: 0.924 across 11 items.

These overall coefficients do not establish the reliability of each individual competency domain. They also do not, on their own, establish that an instrument is unidimensional.

## Requirement-assessment summaries

The requirement-assessment datasets summarize ratings of proposed requirements R1–R6 using four criteria:
- Relevance
- Clarity
- Completeness
- Feasibility

Where a file is grouped by participant category, preserve the distinction between students and alumni. A count such as `n_valid_ratings` refers to the valid rating records for the specific grouping shown in that row; it should not automatically be interpreted as the total number of participants in the study.

The R1–R6 assessment reflects the version presented to the assessors. Researcher-synthesized wording refinements made after the assessment were not assessed again. Do not state that the revised wording received a second validation round.

## Coded-comment frequency files

Fields such as `coded_occurrences`, `coded_occurrences_total`, `coded_occurrences_students`, and `coded_occurrences_alumni` represent coded occurrences. They do not necessarily represent unique participants.

A single comment or participant may contribute to more than one code or theme. Consequently:
- Do not interpret coded occurrences as the number of respondents.
- Do not describe the share of coded occurrences as respondent prevalence.
- Do not assume theme categories are mutually exclusive.
- Do not expect theme percentages to sum to 100% unless the coding design explicitly establishes mutually exclusive categories and the denominator supports that calculation.

## Competency terminology and SPSS names

The current English-language documentation uses **Digital Literacy**. Historical SPSS variable names are retained to preserve traceability to the original analysis files. For example, the prefix `LT` remains unchanged even though the current competency label is Digital Literacy.

Do not rename source variable identifiers when reproducing or checking the original analyses.

## Proposed information requirements

R1–R6 are proposed information requirements derived through empirical interpretation and researcher synthesis. They are not evidence that a software system has been implemented or that the requirements have been tested in operational deployment.

A proposed matching or recommendation capability should not be described as having demonstrated placement accuracy, employment outcomes, or decision effectiveness unless a separate evaluation provides that evidence.
