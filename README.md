# Lesson 20: Survey Design

**Goal:** design a short study-habits survey, reject bad responses and summarise the valid ones. A reviewer can check this with the Tests sheet.

## What I built
- Five clear questions, each shown beside a weak version to avoid
- Drop-downs and number limits on the response sheet
- A Status column that flags bad rows
- A summary that counts valid rows only

The 41 responses are **made up** for testing. No real survey was carried out.

## How to read it
Open `survey.xlsx`: Questionnaire, Responses, Summary, then Tests.

## Testing
7 bad inputs (no consent, wrong year, impossible hours, text for a number, unknown method, blank rating, repeated ID) and 2 boundary inputs all gave the expected status. These rows were typed in by script, bypassing the drop-down rules.

## Results (practice data)
34 of 41 rows were valid. Average study hours: 2.53. Average satisfaction: 3.38 out of 5. These numbers say nothing about real students.

## What I learned
- Ask one thing per question and avoid leading words.
- Give answer options or units so replies can be compared.
- Ask for consent and collect only what is needed.
- Check the data before summarising it.

## Screenshots
See the `screenshots` folder (images of the sheets, rendered with LibreOffice).
