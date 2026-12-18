# Hi, I'm Manjunath 👋

I'm a data analyst who likes working on a project from start to finish: finding and joining the data,
cleaning it, working out the KPIs, building the dashboard, and training a model when the question
needs one. Most of my work so far has been with healthcare and business data.

- 🎓 I graduated from St. Clair College (Data Analytics for Business) in April 2026
- 🔍 I'm looking for entry-level **Data Analyst, BI or Machine Learning** roles in Canada
- 🌐 Portfolio: [muthinenimanjunath.github.io/portfolio](https://muthinenimanjunath.github.io/portfolio/)
- 📫 [LinkedIn](https://www.linkedin.com/in/manjunath-muthineni/) · [muthinenimanjunath@gmail.com](mailto:muthinenimanjunath@gmail.com)

## Projects

**[U.S. Hospital Financial Performance (2011–2022)](https://github.com/muthinenimanjunath/hospital-provider-cost-analysis)** · capstone, team of 5
I led the team and owned the data integration: merging 12 years of CMS cost reports with Census,
BLS and USDA data into 75,870 hospital-years. With that dataset, the team built Power BI dashboards,
models for profit margin and charity care (with a leakage-aware split), K-Means hospital segments,
and a Flask app.
*Python · pandas · Power BI · scikit-learn · Flask*

**[SepsiSense: ICU Sepsis Risk Prediction](https://github.com/muthinenimanjunath/sepsis_prediction)** · team of 4
We built a 94,444-stay dataset from MIMIC-IV with SQL on BigQuery, ran 10 hypothesis tests,
compared 7 classifiers (best ROC-AUC 0.79) and tuned for recall, because a missed sepsis case is worse
than a false alarm. My part was the correlation analysis, the Random Forest and Gradient Boosting
models, and three of the hypothesis tests.
*SQL · BigQuery · SciPy · scikit-learn · CatBoost · Flask*

**[Online Retail Data Pipeline & Web App](https://github.com/muthinenimanjunath/online-retail-data-pipeline)** · group project
We cleaned about 540,000 e-commerce transactions with pandas, loaded them into SQLite and built a
Flask app to browse and search them.
*pandas · SQLite · Flask*

**[Job Application Pipeline](https://github.com/muthinenimanjunath/job-apply-bot)** · personal project, solo
A Python tool I built for my own job search. It pulls new postings from the public job-board APIs of
6 platforms (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Workday), scores each one 0–100
against my CV with a breakdown I can explain, and tracks every application in SQLite. A stats report
shows the application funnel and the skills employers ask for that I don't list yet, and everything
exports to CSV for Power BI. It fills application forms with Playwright for me to review, and stops at
any CAPTCHA. 33 tests run on every push with GitHub Actions.
*Python · REST APIs · SQLite · Playwright · pytest · GitHub Actions*

## Tools I use

- **Analysis:** Python (pandas, NumPy, SciPy), SQL (BigQuery, SQLite), Jupyter
- **Visualization & BI:** Power BI, matplotlib, seaborn
- **Machine learning:** scikit-learn, XGBoost, LightGBM, CatBoost
- **Automation:** REST APIs, Playwright, pytest, GitHub Actions
- **Delivery:** Flask, Git & GitHub
