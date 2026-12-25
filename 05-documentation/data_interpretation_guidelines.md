# Data Interpretation Guidelines

## Purpose

These guidelines describe interpretation rules for the public CSV files, assessment summaries, and research documentation. They support accurate use of the released materials and keep conclusions aligned with the scope of the available evidence.

## Respondent groups and questionnaire coverage

The survey comprises 392 respondents: 281 students and 111 alumni. The pilot study involved 78 respondents and is included within the overall total.

The student questionnaire contains 23 items and covers eight competency domains. The alumni questionnaire contains 11 items and covers five domains. The eight domains used in the study are:
- Critical Thinking
- Communication
- Collaboration
- Creativity
- Digital Literacy
- Career Self-Reliance
- Cross-Cultural Understanding
- Work Ethics and Attitude

The following domains were outside the coverage of the alumni questionnaire:
- Collaboration
- Cross-Cultural Understanding
- Work Ethics and Attitude

For alumni, these domains are recorded as **NM (not measured)**. NM describes questionnaire coverage; it is not a numerical score and does not indicate that a competency is absent.

## Self-reported questionnaire data

Questionnaire responses represent respondents' self-reported perceptions. They provide information about how respondents assessed the competencies addressed by their respective instruments. They should not be described as objective demonstrations of competency or independently verified workplace performance unless separate evidence supports that interpretation.

## Comparability between students and alumni

The student and alumni questionnaires differ in item count, wording, and competency-domain coverage. Results are therefore presented separately and interpreted in relation to each instrument's scope. A shared response scale does not, by itself, establish measurement equivalence.

When reporting a result, identify the respondent group, instrument, item or domain coverage, and statistical summary used.

## Reliability coefficients

Cronbach's alpha is reported at the whole-instrument level:
- Students: 0.879 across 23 items (N = 281).
- Alumni: 0.924 across 11 items (N = 111).

These coefficients describe internal consistency for the respective complete questionnaires. They are not domain-specific reliability estimates and do not, by themselves, establish unidimensionality.

## Requirement-assessment summaries

The six proposed information requirements, R1–R6, were assessed by three groups using distinct assessment criteria:

| Assessment group | Participants | Assessment criteria |
|---|---:|---|
| Experts | 7 | Relevance |
| Practitioners | 9 | Relevance, clarity, completeness, and feasibility |
| Prospective users | 8 | Relevance, clarity, completeness, and feasibility |

Expert relevance ratings form the basis for the item-level and scale-level content-validity indices (I-CVI and S-CVI/Ave). The four descriptive assessment criteria used by practitioners and prospective users should not be conflated with the expert content-validity calculation.

Where a file is grouped by participant category, preserve the distinction between students and alumni. A field such as `n_valid_ratings` refers to valid rating records for the grouping shown in that row; it should not automatically be interpreted as the number of independent participants.

The assessment results refer to the version of R1–R6 presented to the assessors. Researchers subsequently synthesized the feedback and refined the wording. The refined wording was not assessed in a second round.

## Coded-comment frequency files

Fields such as `coded_occurrences`, `coded_occurrences_total`, `coded_occurrences_students`, and `coded_occurrences_alumni` represent coded occurrences. They do not necessarily represent unique participants.

A comment or participant may contribute to more than one code. Accordingly:
- Interpret coded occurrences as counts of coded material, not respondent counts.
- Do not interpret the share of coded occurrences as respondent prevalence.
- Do not assume that code categories are mutually exclusive.
- Do not expect percentages to sum to 100% unless the coding design and denominator explicitly support that calculation.

## Competency terminology and source identifiers

The current competency labels are **Digital Literacy** and **Career Self-Reliance**. Historical SPSS variable names are retained where needed to preserve traceability to the original analysis files. For example, a historical variable prefix such as `LT` may remain unchanged even though the current competency label is Digital Literacy.

Preserve original source-variable identifiers when reproducing or checking the original analyses. Use the current competency labels in narrative descriptions and public-facing tables.

## Proposed information requirements

R1–R6 are proposed information requirements derived through the interpretation of multiple evidence sources and researcher synthesis. The traceability materials distinguish evidence reported by participants or documents from analytical formulations developed by the researchers.

The assessment results describe the version presented to the assessors. Subsequent refinements reflect synthesis of the feedback and should not be described as a second validated or reassessed version.
