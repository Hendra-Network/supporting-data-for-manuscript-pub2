# Audit Notes — Multi-stakeholder Assessment of R1–R6

## Scope and source basis
This package contains curated aggregate outputs for the expert content validation, practitioner assessment, and prospective-user review of the six proposed information requirements (R1–R6). It was prepared from the consolidated 24-assessor audit workbook and the corresponding expert, practitioner, and user-review workbooks. The latest IJIES manuscript draft dated 18 December 2026 was used for the cross-check.

## Cross-check results
- **PASS — Expert ratings: 7 experts × 6 requirements:** 42 requirement-level ratings; 7 unique expert codes in consolidated audit.
- **PASS — Expert CVI:** All six I-CVI values and S-CVI/Ave equal 1.000.
- **PASS — Practitioner data completeness:** 54 requirement-level records; 9 practitioners; 216 criterion scores.
- **PASS — Practitioner Table 5 means:** All 24 practitioner requirement–criterion means match the current manuscript Table 5 to two decimals.
- **PASS — Practitioner comment theme frequencies:** All eight theme frequencies match the practitioner report and manuscript narrative.
- **PASS — User data completeness:** 48 requirement-level records; 8 prospective users; 192 criterion scores.
- **PASS — User Table 6 aggregate summaries:** All eight group-by-criterion means match current manuscript Table 6 using conventional half-up rounding to two decimals (including alumni feasibility: 3.125 → 3.13).
- **PASS — User Table 7 requirement means:** 48 group × requirement × criterion cells; values reproduce Table 7.
- **PASS — User comment theme frequencies:** All eight user theme frequencies match the current manuscript narrative.
- **PASS — Consolidated source audit completeness:** 144 score records and 144 comment records are complete in the consolidated audit workbook.

## Important data-management and methodological findings
- The consolidated audit workbook contains 24 assessment forms: 7 experts, 9 practitioners, 4 students, and 4 alumni. It contains 144 requirement-level score records and 144 open-ended comment records.
- The separate expert workbook's `Data 7 Ahli` sheet contains 42 requirement-level rows, but its `Kode ahli` field is sequential at the row level (42 distinct values), not seven stable assessor identifiers. Do not publish or interpret those row labels as 42 experts. Expert CVI in this package was recalculated from the consolidated audit workbook, which identifies seven unique expert forms across the three expert categories.
- Expert CVI uses relevance only. Scores 3–4 are classified as relevant and scores 1–2 as not relevant. The seven-expert source yields R1–R6 I-CVI = 1.000 and S-CVI/Ave = 1.000; R4 has two ratings of 3 and five ratings of 4, while the other five requirements each have seven ratings of 4.
- The practitioner workbook's 54 rating records match all four score columns in the consolidated audit workbook. Its 54 comments also match the consolidated audit comments in content; one comment differs only in the separator used to join two text portions.
- The user-review workbook matches the consolidated audit workbook for all 48 rating records across all four criteria and all 48 open-ended comments.
- Practitioner and user comments were coded descriptively with a keyword-assisted, multi-label approach. Coded-occurrence totals are 114 for practitioners and 138 for users. These are not numbers of unique comments or participants and can exceed the number of comments.
- Practitioner overall criterion summaries use N=54 repeated rating records (six requirements × nine practitioners); each requirement–criterion cell uses N=9. User overall summaries use N=24 repeated rating records per group and criterion (six requirements × four participants); each requirement–criterion cell uses N=4. These repeated records must not be described as independent participants.
- Student and alumni user-review results are kept separate. Do not pool their means into one user score.
- The assessments were conducted on the same pre-revision version of R1–R6 in March–April 2026. The refined wording produced after integrating feedback was not re-assessed. Do not claim that the final revised wording was independently revalidated.
- Expert comments were reviewed requirement by requirement for conceptual and technical considerations; they were not subjected to the same frequency coding as practitioner and user comments.
- These assessments concern proposed information requirements, not an implemented system. They do not establish prototype usability, implementation feasibility in practice, user acceptance of a deployed system, or system effectiveness.

## Privacy and publication boundary
- This package intentionally excludes respondent-level records, assessor codes, source filenames, raw open-ended comments, and original assessment forms.
- Do not publish the consolidated audit workbook, the raw practitioner workbook, the raw user-review workbook, or original forms as-is. They contain row-level assessment data, assessor codes, source-document references, and/or verbatim comments.
- The aggregate CSV files in this package are intended for public release, subject to the researcher's final institutional/consent and ethics review.

## Rounding and reproducibility
- Means, standard deviations, and medians are stored at full precision in CSV. Round to two decimals when reproducing manuscript tables.
- Standard deviations are sample SDs (denominator N−1).
- This package contains curated aggregates recalculated from the source workbooks. It does not include raw participant data or claim to provide a fully executable analysis script.