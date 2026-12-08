EU Safety Gate Alerts and Marketplace Risk

Final project for Data Analysis with Python and SQL (Fall 2026). Team: Yu-Ling (Winnie) Chien, Maria Villaveces Latorre, Hithalli Chawla

Audience and question：

Audience: the Trust & Safety team of an online marketplace that sells to EU consumers.

Question: where should the team focus its EU product-safety screening? We analyse all 22,028 alerts on the EU's Safety Gate system (Jan 2020 to Nov 2026) and ask which categories, regulators and origins most often end in an online-marketplace takedown, whether takedowns are rising, and whether alerts can be ranked for review.

Main findings：
10.2% of alerts end in a marketplace removal; toys, electrical appliances and jewellery produce 59% of all removals.
The share ending in a removal rose from 5.8% (2024) to 20.1% (2026). Eleven national authorities produce 94% of removals.
Online-shopping rates do not explain regulator activity (correlation 0.04).
A logistic regression (ROC AUC 0.91) finds 75% of takedowns by reviewing the top 20% of alerts, against about 20% by random review.
Files

File	Contents：
Safety_Gate_Final_Project.ipynb	Main notebook: data download, quality checks, SQLite database, EDA, features, two models, conclusions
Final_SQL_Queries.ipynb	The 10 SQL queries only, each with What / How / Why comments and output
Final_Presentation_slides.pdf	Slides used in class

How to run：
Python 3 with pandas, numpy, matplotlib, seaborn, scikit-learn, requests. No API keys needed.
Run Safety_Gate_Final_Project.ipynb top to bottom. It downloads the data (83 monthly requests, cached in data/raw_xml/) and builds safety_gate_final.db.
Run Final_SQL_Queries.ipynb in the same folder as safety_gate_final.db.

Data sources：
Safety Gate alerts: European Commission, https://ec.europa.eu/safety-gate-alerts/ (main dataset)
Population on 1 January by country (tps00001) and individuals who bought online in the last 3 months (isoc_ec_ib20): Eurostat API, https://ec.europa.eu/eurostat/api/dissemination/statistics/1.0/data/

Limit: alerts show regulator activity, not every unsafe listing, and the new alert system started together with the GPSR (13 December 2024), so the two effects cannot be separated.
