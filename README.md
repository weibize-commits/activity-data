# Supplementary Data 1

Selected aggregate results from a study of teacher support in wearable AR activities

## Scope

The main evaluation involved 12 children and four teachers across 24 sessions.
Twelve parents each read one teacher-reviewed recap card and answered four
questions. The two pilot participants are excluded. These tables contain group
counts only. They do not allow reconstruction of individual sessions.
The tables are a subset of results from the article and its supplementary tables.

## Files

### [01_matching_tasks.csv](01_matching_tasks.csv) (Table 6, Table S1 and Section 6.3)

One row per measure. The last two columns are the numerator and denominator
in tasks. Choice and placement each use the tasks in which the relevant step
could be scored. Completion measures use all tasks started. The last row
includes only tasks in which both steps could be scored. The rows overlap.

### [02_matched_pairs.csv](02_matched_pairs.csv) (Table 7 and Figure 12b)

Each pair matches the same child, task type and target animal across the two
sessions. Each row after the first applies an additional criterion to the
preceding row. Do not add rows. Completion categories are standard cues only,
informational prompts only, physical support only, or both forms of support.
A pair is counted as different if the categories differ across sessions.

### [03_teacher_review.csv](03_teacher_review.csv) (Table S3 and Section 6.7)

Teachers checked eight draft entries per session. One entry per session
concerned adult help. The three adult-help rows divide those 24 entries into
mutually exclusive categories. Those entries are included in the overall row.

### [04_parent_reading.csv](04_parent_reading.csv) (Table S4)

Correct answers per question and across all four questions. The second question
asked which of two tasks involved help. The denominator in the final row is
responses, not parents. The same parents answered all four questions.
The teacher review and parent reading measures are not a pre/post comparison.

## Format and interpretation

CSV files use UTF-8, a comma delimiter and a header row. Counts are integers.
Rows contain no missing values. For proportions, divide the count of interest
by the corresponding eligible total. Repeated tasks are observations from
the same children. No statistical independence across those tasks is assumed.
