# cleaning_log

# Data Cleaning Log

**Project:** Smartphone Use During Lectures Among Undergraduate Information Systems Students at AAU
**Course:** Research Methods, Group 08 (Section 02)
**Data source:** Google Forms questionnaire (v2), exported to `Responses_sheet_draft_1`

**Date of cleaning:** dec 12, 2026
**Cleaned by:** Yishak Tamirat

Row numbers below refer to the rows in the draft response sheet (row 1 is the header). They will change if the sheet is sorted or rows are deleted.

## 1. Summary

| Step | Responses |
| --- | --- |
| Total rows in the exported sheet | 81 |
| Removed: participants who answered “No, I do not agree” at the consent question | 9 |
| Valid consenting responses | 72 |
| Removed: rows with contradictory answers (see section 3) | 6 |
| **Final dataset used for analysis** | **66** |

All 72 consenting respondents answered “Yes” to owning a smartphone, so nobody was removed for that reason. No duplicate submissions were found: no two rows had the same timestamp or identical answers.

## 2. Participants who did not consent (9 responses)

Nine students answered “No, I do not agree” on the consent question. Their answers were removed from the sheet and not used in any analysis. Their rows appear as empty rows in the draft sheet: 11, 18, 20, 35, 40, 53, 55, 56 and 65.

## 3. Rows removed for contradictory answers (6 responses)

A row was removed only when two of its answers cannot both be true.

| Row | Contradiction |
| --- | --- |
| 67 | Q5 “Never” but Q6 16-30 minutes; grids show games and browsing “Always”; Q9 has “Playing games” ticked together with “None”. |
| 58 | Q8 lecture use “Never” but Q9 ticks “Taking notes” together with “None - lecture-related”; main reason “lecture related” while non-lecture use is “Always”. |
| 42 | Q9 says “None” for lecture-related use but Q8 says lecture use “Always” and the grid shows “Often” for lecture materials. |
| 8 | Main reason “Non lecture reasons” but Q8 says lecture use “Always” and non-lecture use “Rarely”. |
| 68 | Q5 “Rarely” and Q8 lecture use “Sometimes”, but Q7 “0 times”, main reason “I do not use it”, and every grid item “Never”. |
| 72 | Q5 “Sometimes” but Q7 “0 times”, main reason “I do not use it”, and everything else “Never”. |

## 4. Corrections made (rows kept)

| Row | Problem | Correction |
| --- | --- | --- |
| 52, 54 | “None” ticked together with other options in the non-lecture question (Q9). | “None” removed; the other ticked options were kept. |
| 62, 68 | Stray trailing comma at the end of the Q9 answer. | Comma removed. (Row 68 was later removed, see section 3.) |

Label standardization, so that Excel counts identical answers together:

| Original text | Standardized to |
| --- | --- |
| Yes, i agree | Yes, I agree |
| Leacture related reasons | Lecture-related reasons |
| Non lecture reasons | Non-lecture reasons |
| i do not use it | I do not use it |
| more than 45 minutes (double space) | More than 45 minutes |

Long column headers were shortened to Q1, Q2, and so on.

## 5. Inconsistencies kept (flagged, not removed)

These rows were kept because the conflict is small or can be explained by how students read the questions.

- Q9 says “None” for lecture-related use but the Q10 grid shows at least “Rarely” for some lecture activity**:** rows 13, 14, 19, 25, 26, 77, 80. In rows 13 and 14, taking photos is “Often”.
- Q9 says “None” for non-lecture use but the Q10 grid shows “Rarely” for some activity**:** rows 17, 29, 62.
- Row 61**:** Q5 “Never” but Q7 “1-3 times”. The student may pick up the phone without using it during the lecture.
- Row 57**:** 31-45 minutes of use in 1-3 checks. Possible, so not treated as a contradiction.

Handling in the analysis: Q9 is used to describe which purposes students use their phones for; Q10 is used to describe how often. The report will mention this under limitations.

## 6. Other notes for the report

- The questionnaire was adjusted during data collection: a “None” option was added to the two purposes questions in Q9, and “Other” was changed to a typed option. Earlier responses were kept.
- All respondents were 2nd-4th year students. There were no 1st-year or 5th-year respondents.
- The data contain no names, ID numbers or email addresses.
- The sample size (66 after cleaning) is below the 100 planned in the proposal.

## 7. Files

| File | Folder | Description |
| --- | --- | --- |
| `responses_raw.csv` | `/data/` | Export as downloaded, not edited. |
| `responses_clean.csv` | `/data/` | Cleaned dataset used for analysis (66 responses). |
| `cleaning_log.md` | `/data/` | This file. |