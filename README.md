# 📊 Data Analyst Portfolio — Pooja Srivastava

Aspiring Data Analyst with skills in Python, SQL, and visualization.  
This repo contains end-to-end analyses with clear insights and business recommendations.


# Netflix Data Analysis (Portfolio Project)

## 🔍 Projects

### 1) Netflix Data Analysis (Python)
**Goal:** Understand content mix, top countries, and growth trends  
**Notebook:** [`netflix-analysis/notebooks/netflix_eda.ipynb`](netflix-analysis/notebooks/netflix_eda.ipynb)

**Highlights**
- Movies dominate the catalog; mature ratings are most frequent.
- US and India contribute the most titles.
- Strong growth after 2016 aligned with global expansion.



## Objective
Analyze Netflix catalog to understand content mix, top producing countries, and trends.

## Tools
Python, Pandas, NumPy, Matplotlib, Jupyter (in VS Code)

## Project Structure
```
netflix-analysis/
  data/               # put netflix_titles.csv here
  notebooks/
    netflix_eda.ipynb # run this notebook
  outputs/            # save charts/exports
  requirements.txt
  .gitignore
  README.md
```
## How to Run (VS Code)
1. Open folder in VS Code.
2. Create virtual env: `python -m venv .venv` then activate it (Windows: `.venv\Scripts\Activate`, macOS/Linux: `source .venv/bin/activate`).
3. Install deps: `pip install -r requirements.txt`
4. Open `notebooks/netflix_eda.ipynb` and run cells.
5. Put `netflix_titles.csv` into `data/`.

## Talking Points (Interview)
- What business questions you answered (content mix, country focus, release trends).
- How you cleaned data (nulls, date parsing, splitting multi-country fields).
- Clear, actionable insights and potential recommendations.