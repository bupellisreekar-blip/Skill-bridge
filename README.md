# Dream Job, Missing Skills

A local, offline HTML/CSS/JavaScript prototype for student skill-gap analysis.

## Run
1. Extract the ZIP.
2. Open `index.html` in a modern web browser.
3. Paste your resume text (or upload a `.txt` resume).
4. Select a sample job or paste a job description.
5. Set the number of weeks and click **Analyze my skill gap**.
6. Click **Save as PDF / Print** and choose **Save as PDF** in your browser.

## What it does
- Extracts skills from job descriptions using a fixed list of keywords and aliases.
- Compares those skills with text in a resume.
- Displays matched and missing skills and resume snippets as evidence.
- Distributes missing skills across the selected number of weeks.

## Limitations
- No live job search or API integration. Sample job descriptions are illustrative.
- No PDF/DOCX extraction: copy text from those formats into the text box.
- No AI inference: aliases/keywords can produce false positives and false negatives.
- A keyword match is not proof of proficiency; partial skill assessment is not implemented.
- The learning plan is a simple scheduling suggestion, not an assessment of learning difficulty.
- No data is sent to a server.
