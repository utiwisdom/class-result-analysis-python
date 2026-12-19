# Class Result Analysis (Python)

Turning a school's Excel result sheet into decisions: which subjects need help, which students are at risk, and whether tests predict exam performance.

## Business Problem

A secondary school class teacher gets an Excel template that calculates totals, grades and class positions. It tells you **who** ranked where, but not **where the class is struggling** or **who needs help first**. Without that, remedial time is spread thinly instead of aimed at the weakest subjects and the most at-risk students.

**Who benefits:** subject teachers, the class teacher, and students at risk of failing.
**Success looks like:** higher pass rates in the weakest subjects next term and fewer students failing 3 or more subjects.

## What I Did

- Loaded the `Score Entry` sheet of a school result template (10 students, 1st Test /20, 2nd Test /20, Exam /60, Total /100)
- Cleaned it: skipped the max-score row, dropped empty `Trade Subjects` rows, converted scores to numeric
- Used the school's own `Exam Total` and `Subject Grade` instead of re-inventing a grading scale
- Built student averages, positions, subject averages, pass rates and grade distribution
- Tested whether Continuous Assessment (two tests) predicts the exam score (correlation)
- Compared 1st Test vs 2nd Test progress per subject
- Generated written insights automatically from the data and exported an at-risk list

## Tools Used

Python 3.14, pandas, NumPy, matplotlib, seaborn, openpyxl, Jupyter Notebook (VS Code)

## Key Results or Output

Student average scores (mean of subject totals out of 100), names removed for privacy:

| Rank | Average |
|---|---|
| 1 | 78.2 |
| 2 | 74.9 |
| 3 | 72.9 |
| 4 | 69.8 |
| 5 | 69.1 |
| 6 | 66.6 |
| 7 | 66.2 |
| 8 | 65.7 |
| 9 | 65.1 |
| 10 | 44.2 |

| Metric | Value |
|---|---|
| Students analysed | 10 |
| Mean of student averages | 67.3 |
| Top vs bottom gap | 34.0 points |
| Rank 10 vs rank 9 gap | 20.9 points |

The class is tightly grouped between 65 and 78 except for one student about 21 points below everyone else, so that student needs individual intervention rather than whole-class revision.

Subject-level findings (weakest subject, at-risk students, borderline cases, CA vs exam correlation) are generated in **Section 5** of the notebook when it runs on your data.

### Charts

![Average score by subject](outputs/02_subject_avg.png)
![Score spread by subject](outputs/03_boxplot.png)
![Grade distribution](outputs/04_grades.png)
![Pass rate by subject](outputs/05_passrate.png)
![CA vs exam](outputs/07_ca_vs_exam.png)
![Test progress](outputs/08_test_progress.png)

## Sanity Checks

- Student averages match the workbook's own `Student Summary` sheet to within 0.1 point (for example 78.2, 74.9, 72.9, 69.8, 69.1)
- The max-score row is excluded and empty rows are dropped, with the count displayed
- Missing totals are counted and printed
- Grades come from the school's own grading, not recalculated
- Pass mark is a single variable (`PASS_MARK = 40`, an assumption to confirm against the school's Settings sheet)

## Why This Matters

This turns a report that only ranks students into an action list. It shows a teacher where limited remedial time gives the biggest return: the weakest subjects, students just under the pass mark, and anyone failing multiple subjects. It is built to re-run on any term's data, so progress can be measured term over term. That is the shift from reporting what happened to deciding what should change.

## How to Run

~~~bash
git clone https://github.com/utiwisdom/class-result-analysis-python.git
cd class-result-analysis-python
pip install pandas openpyxl matplotlib seaborn jupyter ipykernel
~~~

1. Put your workbook in `data/` (see `data/README.md` for the expected layout)
2. Open `class_result_analysis.ipynb` in VS Code or Jupyter
3. Select your Python kernel and click **Run All**
4. Charts and CSV/Excel exports are written to `outputs/`

## Project Structure

~~~
class-result-analysis-python/
├── class_result_analysis.ipynb
├── data/
│   └── README.md
├── outputs/
│   └── (charts 02-05, 07, 08)
├── .gitignore
└── README.md
~~~

## Possible Next Steps

- Read the pass mark and grade bands directly from the `Settings` sheet
- Compare results term over term to measure whether interventions worked
- Load results into a SQL database and build a dashboard (Power BI or Streamlit)
- Generate a one-page report per student for parents

## Author

**Wisdom Uti**
ALX Data Engineering Graduate | Data Science Volunteer Mentor
GitHub: [utiwisdom](https://github.com/utiwisdom) | LinkedIn: [uti-wisdom-286602228](https://linkedin.com/in/uti-wisdom-286602228/)
