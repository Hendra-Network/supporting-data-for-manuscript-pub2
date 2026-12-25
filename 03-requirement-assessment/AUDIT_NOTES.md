# Audit Notes — Multi-stakeholder Assessment of R1–R6

## Scope and source basis

This package contains curated aggregate outputs for three complementary assessment layers applied to six proposed information requirements (R1–R6): expert content validation, practitioner assessment, and prospective-user review. The cross-check used the latest manuscript file, *Draft eng 3 20_1206_(2027) IJIES_Format.docx* (23 December 2026), together with the consolidated assessment materials and the aggregate outputs prepared for this repository.

## Cross-check summary

- **Expert content validation:** Seven experts assessed six requirements, producing 42 requirement-level ratings. All six I-CVI values are 1.000, and the scale-level S-CVI/Ave is 1.000.
- **Practitioner assessment:** Nine practitioners assessed six requirements using four criteria, producing 54 requirement-level records and 216 criterion scores. All 24 requirement–criterion means reproduce the manuscript's Table 5 to two decimal places.
- **Practitioner comment coding:** The eight descriptive code frequencies reproduce the aggregate practitioner report and the manuscript narrative. The total is 114 coded occurrences across 54 comments.
- **Prospective-user review:** Four students and four alumni assessed six requirements using four criteria. This produces 48 requirement-level records and 192 criterion scores. Student and alumni results are retained as separate groups.
- **Prospective-user overall summaries:** The eight group-by-criterion means reproduce the manuscript's Table 6 using conventional half-up rounding to two decimal places, including the alumni feasibility mean of 3.125, reported as 3.13.
- **Prospective-user requirement summaries:** The 48 group × requirement × criterion cells reproduce the manuscript's Table 7.
- **Prospective-user comment coding:** The eight descriptive code frequencies reproduce the aggregate user-review report and the manuscript narrative. The total is 138 coded occurrences across 48 comments.
- **Assessment coverage:** The aggregate coverage comprises 24 participants: seven experts, nine practitioners, four students, and four alumni. Across the three layers, there are 144 requirement-level score records and 144 open-ended comment records.

## Assessment units and interpretation

The participant counts and repeated rating-record counts represent different units:

| Assessment layer | Participants | Requirement-level rating records | Criterion scores |
|---|---:|---:|---:|
| Expert content validation | 7 | 42 | 42 |
| Practitioner assessment | 9 | 54 | 216 |
| Student review | 4 | 24 | 96 |
| Alumni review | 4 | 24 | 96 |
| **Total** | **24** | **144** | **450** |

Practitioner overall criterion summaries use 54 repeated requirement-level rating records (six requirements × nine practitioners); each requirement–criterion cell is based on nine practitioner ratings. Prospective-user overall summaries use 24 repeated requirement-level rating records per group and criterion (six requirements × four participants); each requirement–criterion cell is based on four ratings. These record counts describe repeated assessments of the six requirements by the same participants within each assessment layer.

Student and alumni prospective-user results are reported separately. The combined row in `assessment_coverage.csv` provides participant and record counts for reference; it is not a pooled analytical group or a combined score.

## Expert content validity

Expert content validity uses the relevance criterion only. Scores 3–4 are classified as relevant and scores 1–2 as not relevant. I-CVI is calculated as the proportion of experts assigning a relevant score to each requirement. S-CVI/Ave is the average of the six I-CVI values. The CSV includes the scale-level S-CVI/Ave value as a repeated summary column for convenient reference.

All six requirements have I-CVI = 1.000, and S-CVI/Ave = 1.000. R4 received two ratings of 3 and five ratings of 4; each of the other five requirements received seven ratings of 4. These values document content relevance under the rating procedure used in this study.

## Comment coding

Practitioner and prospective-user comments were summarized using keyword-assisted, descriptive, multi-label coding. The practitioner dataset contains 54 comments and 114 coded occurrences. The prospective-user dataset contains 48 comments and 138 coded occurrences. Because coding is multi-label, one comment may contribute to multiple descriptive codes; coded-occurrence totals therefore represent coded content rather than counts of unique comments or participants.

Expert comments were reviewed requirement by requirement for conceptual and technical considerations. They are not included in the practitioner and prospective-user code-frequency summaries.

## Assessment and refinement sequence

All three assessment groups evaluated the same pre-refinement version of R1–R6 during March–April 2026. The research team subsequently synthesized the expert, practitioner, and prospective-user inputs to refine the wording, information attributes, and use boundaries of the proposed requirements. The assessment tables in this package document the common version evaluated by the three groups, while the refined wording represents the subsequent synthesis of those assessment inputs.

## Relationship to the manuscript and other repository folders

Folder 01 documents the research instruments and competency definitions. Folder 02 contains aggregate quantitative survey results from students and alumni. Folder 03 documents the stakeholder assessment of R1–R6. Together, the folders support the manuscript's evidence-traceability sequence:

`Evidence → Interpretation → Information Need → Proposed Information Requirement`

The three folders represent distinct but connected stages. Competency survey results are not interchangeable with requirement-assessment ratings, and the three assessment layers in this folder are interpreted according to their respective criteria and participant groups.

The assessments concern proposed information requirements at the conceptual and document level. They provide a basis for subsequent information and process modelling, system design, and evaluation.

## Data governance and public-release scope

The repository package is structured for public sharing at the aggregate level. It includes summary statistics, assessment coverage, and descriptive code frequencies. Participant-level assessment records, assessor identifiers, original assessment forms, source workbooks, and verbatim open-ended comments remain outside this public aggregate package and are retained separately under the research team's data-handling arrangements.

## Rounding and reproducibility

Means, sample standard deviations, and medians are stored at full precision in the CSV files. Round to two decimal places when reproducing manuscript tables. Standard deviations are sample standard deviations, calculated with denominator N−1.

The CSV files are curated aggregate outputs cross-checked against the consolidated assessment materials and the latest manuscript. They are intended to support inspection and reuse of the reported aggregate results.
