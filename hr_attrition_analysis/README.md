# HR Attrition Analysis

**Objective:** Analyze employee attrition and identify factors linked to employees leaving the company.

**Tools:** Python, Pandas, Matplotlib, Seaborn, Jupyter (VS Code)

## Project Structure
hr_attrition_analysis/
├── data/ # original dataset (csv)
├── notebooks/ # hr_attrition_analysis.ipynb (EDA)
├── outputs/ # saved charts and images
└── README.md # project summary


## Key Findings
- Employees who do **OverTime** are significantly more likely to leave.
- **Younger** employees and those with **fewer total working years** have higher attrition.
- **Higher Monthly Income** and **Job Satisfaction** are associated with lower attrition.

## Recommendations
- Reduce sustained overtime; monitor teams with high overtime.
- Target retention programs and better compensation for early-career employees.
- Run employee satisfaction surveys and act on low-satisfaction areas.

## How to run
1. Create & activate virtual env  
2. Install dependencies: `pip install -r requirements.txt`  
3. Open notebook: `notebooks/hr_attrition_analysis.ipynb` and run cells
