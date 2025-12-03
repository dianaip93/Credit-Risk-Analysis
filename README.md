# Credit Risk Analysis

This project examines a credit risk dataset to understand the factors that most influence loan default rates. The goal was to answer the problem statement: How can we reduce loan defaults by 8% over the next year by identifying the borrower demographics, financial behaviors, and loan characteristics most predictive of default risk? The analysis focused on uncovering patterns that distinguish low-risk from high-risk applicants, enabling loan departments to strengthen approval policies, reduce losses, and improve portfolio stability.


### Data Cleaning
The dataset was reviewed to assess data quality and ensure readiness for analysis. A separate working copy was created to preserve the integrity of the raw data. Missing interest rate values were filled using the median rate corresponding to each loan grade. Age values were capped at 60 to remove outliers, and employment length was restricted to a maximum of 123 months to maintain realistic ranges. Missing employment length values were standardized, and categorical fields were properly formatted. These steps established a clean and reliable foundation for downstream exploration.
Exploratory Analysis
Exploratory analysis included reviewing descriptive statistics, correlation patterns, and variable distributions to understand how each feature aligned with default outcomes. Because defaults were not evenly distributed across the dataset, normalized values were used to study the relative influence of each variable. This approach helped identify which demographic, financial, and loan-level factors were most predictive of default risk.


### Data Visualization
A series of Tableau dashboards was developed to present key findings across borrower demographics, financial indicators, and loan characteristics. The visualizations highlight default patterns by income, home ownership, age, loan intent, loan grade, and debt-to-income levels. An interactive scenario tool allows users to adjust variables and observe how default rates change, supporting more informed screening and approval decisions.
https://public.tableau.com/app/profile/diana.perez.perez/viz/CreditRiskAnalysis_17605473700060/D1-BorrowerRiskProfile


### Executive Presentation
A separate executive-focused dashboard summarizes the core findings and presents the recommended strategies for improving lending decisions. It distills the analysis into a concise narrative designed to guide policy adjustments and support risk-reduction objectives.
https://public.tableau.com/app/profile/diana.perez.perez/viz/ExecutivePresentation-CreditRiskAnalysis/S1-ExecutiveSummary
