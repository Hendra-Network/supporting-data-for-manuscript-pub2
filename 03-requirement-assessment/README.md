# Multi-stakeholder Assessment Results for R1–R6

This directory provides aggregate research outputs documenting the assessment of six proposed information requirements (R1–R6) for higher education–industry alignment. The assessment brings together three complementary perspectives: expert content validation, practitioner assessment, and prospective-user review.

The package supports the manuscript *An Evidence-Traceability Approach to Deriving Competency Information Requirements for Higher Education–Industry Alignment*. Its assessment results relate to the common pre-refinement version of R1–R6. Feedback from the three assessment groups was subsequently synthesized to refine the wording and information attributes of the proposed requirements.

## Contents

### Expert content validation
- `expert_content_validity.csv` — relevance-rating distribution, I-CVI for each requirement, and the scale-level S-CVI/Ave.

### Practitioner assessment
- `practitioner_requirement_assessment.csv` — descriptive results by requirement and criterion.
- `practitioner_overall_by_criterion.csv` — overall descriptive summaries across repeated requirement-level rating records.
- `practitioner_comment_theme_frequencies.csv` — descriptive multi-label code frequencies for practitioner comments.
- `practitioner_requirement_assessment_EN.csv` — English-language counterpart of the requirement-level results.
- `practitioner_overall_by_criterion_EN.csv` — English-language counterpart of the overall criterion summaries.
- `practitioner_comment_theme_frequencies_EN.csv` — English-language counterpart of the practitioner comment-code frequencies.

### Prospective-user review
- `user_requirement_assessment.csv` — descriptive results by student/alumni group, requirement, and criterion.
- `user_overall_by_group_criterion.csv` — overall summaries for students and alumni, reported separately.
- `user_comment_theme_frequencies.csv` — multi-label code frequencies for student and alumni comments.
- `user_requirement_assessment_EN.csv` — English-language counterpart of the requirement-level results.
- `user_overall_by_group_criterion_EN.csv` — English-language counterpart of the group-level criterion summaries.
- `user_comment_theme_frequencies_EN.csv` — English-language counterpart of the user comment-code frequencies.

### Documentation and coverage
- `assessment_coverage.csv` — participant counts, rating records, criterion scores, and comment counts by assessment layer.
- `data_dictionary.csv` — file descriptions and units of analysis for all CSV files, including English-language counterparts.
- `AUDIT_NOTES.md` — source cross-check, analytical scope, data interpretation, and data-governance notes.

## Assessment design and interpretation

1. **Expert content validation.** Seven experts assessed the relevance of each requirement using a four-point scale. Scores 3–4 were classified as relevant and scores 1–2 as not relevant. I-CVI is reported for each requirement. S-CVI/Ave is a scale-level statistic; the value is repeated across the six requirement rows for convenient reference.
2. **Practitioner assessment.** Nine practitioners assessed R1–R6 using four criteria: relevance, clarity, completeness, and feasibility. Each requirement–criterion cell contains nine ratings. Overall criterion summaries contain 54 repeated requirement-level rating records (six requirements × nine practitioners).
3. **Prospective-user review.** Eight prospective users participated: four students and four alumni. Each group assessed R1–R6 using the same four criteria. Each requirement–criterion cell contains four ratings. Group-level criterion summaries contain 24 repeated requirement-level rating records per group (six requirements × four participants). Student and alumni results are presented separately.
4. **Comment coding.** Practitioner and prospective-user comments were summarized through keyword-assisted, descriptive, multi-label coding. A comment may contribute to more than one code. Coded occurrences therefore describe the distribution of coded content rather than unique participants or mutually exclusive response categories.
5. **Assessment and refinement sequence.** All three groups assessed the same pre-refinement version of R1–R6 during March–April 2026. Their feedback was synthesized to refine the wording, information attributes, and use boundaries of the proposed requirements. The assessment tables document the initial common version; the subsequent refinements are the research team's synthesis of the assessment inputs.
6. **Scope of evidence.** These outputs document the assessment of proposed information requirements at the conceptual and document level. They provide inputs for subsequent information and process modelling, design, and evaluation.

## Relationship to the supporting research materials

The assessment results complement the research instruments in Folder 01 and the aggregate survey results in Folder 02. The survey instruments and results describe competency-related evidence, while this folder documents stakeholder assessment of the six information requirements derived through the evidence-to-information traceability process. These are distinct analytical layers and should be interpreted together without treating them as interchangeable measurements.

The traceability sequence used in the study is:

`Evidence → Interpretation → Information Need → Proposed Information Requirement`

## Data governance

This public package contains aggregate summaries and descriptive code frequencies. It does not include participant-level assessment records, assessor identifiers, original assessment forms, or verbatim open-ended comments. The underlying source materials are retained separately by the research team and managed according to the applicable institutional permissions and research data-handling arrangements.

## Data format

CSV files use UTF-8 encoding, comma delimiters, and decimal points. Numeric statistics retain full precision; round to two decimal places when reproducing manuscript tables. Standard deviations are sample standard deviations (denominator N−1).

## Copyright and Usage Notice

The materials in this folder are subject to the repository's **All Rights Reserved** policy. Public access is provided for reading, scholarly review, and limited academic citation in accordance with applicable copyright law.

Reproduction, redistribution, reuse, translation, modification, adaptation, or commercial use requires prior written permission from the relevant copyright holder, unless otherwise permitted by applicable law.

Third-party materials remain subject to their respective rights and licensing conditions.

See the repository's root `README.md` for the complete usage restrictions.
