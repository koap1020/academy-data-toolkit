# Academy Data Toolkit

An Excel toolkit that safeguards data integrity and standardizes repetitive admin work
for mock exams of 150–200 students — bringing score-entry errors to zero and cutting
repetitive work by 80%+.

Built while working as an administrative assistant at an English academy,
using AI (Gemini) as a build partner for the formula logic.

## Problem
With 150–200 students per mock exam, score handling carried real risks:
- **Data-entry errors:** the grading program keyed on parents' phone numbers, so twins or
  same-name students could have their scores swapped.
- **Slow analysis:** manually tallying the "Top 10 most-missed questions" was slow and error-prone.
- **Repetitive work:** raw data had to be reformatted by hand for presentation slides each time.

## What it does (3 tools in one)
![Data validation — mismatches auto-flagged in yellow](screenshot-validation.png
1. **Data-integrity double-check** — cross-checks two score sets (A/B vs C/D columns) and
   auto-flags any mismatch, catching errors from duplicate identifiers like twins.
2. **Wrong-answer ranking analyzer** — paste the grading data and instantly get the Top 10
   most-missed questions, giving teachers a data basis for lesson planning.
3. **Pass-list formatter** — converts list-format data into a presentation-ready layout in one paste.

## Result
- Score-entry errors and same-name mix-ups: **0 incidents**.
- Repetitive analysis/formatting work: **80%+ faster**.
- Created a standard anyone on the team could run accurately, regardless of skill level.

## Tech
Microsoft Excel (advanced functions, conditional formatting, cross-validation logic) · Gemini (prompt engineering)

## Note
The actual toolkit file is not shared here because it handled real student data.
This repo documents the design and results; any screenshots use masked/dummy data only.
