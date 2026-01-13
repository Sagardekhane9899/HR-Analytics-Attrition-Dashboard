# HR-Analytics-Attrition-Dashboard
HR Analytics Attrition Dashboard
This project utilizes Power BI to analyze employee turnover and provide actionable insights for human resources management.

1. Business Problem
The organization is facing a workforce attrition rate of 12.7%. With a total of 922 employees and an average tenure of 7.09 years, the loss of experienced staff—particularly in technical and research roles—poses a risk to operational stability and increases recruitment costs. The goal of this dashboard is to identify the demographic and financial drivers of turnover to help HR implement targeted retention strategies.


2. Methodology

Data Integration: Consolidates HR records into a unified data model.


KPI Development: Established key metrics including Count of Employees, Attrition Rate, Average Age, and Average Salary.



Data Categorization: Grouped employees by age bins (e.g., 26-35, 36-45), salary brackets (e.g., Upto 5k, 5k-10k), and education fields.



Visualization: Developed a high-fidelity dashboard using custom themes and layouts to present attrition trends across departments like Sales and R&D.


3. Key Insights

Primary Age Risk: The 26-35 age group represents the highest attrition volume with 67 employees leaving.



Critical Job Roles: Laboratory Technicians (53) and Research Scientists (41) are the roles most likely to exit the organization.



Financial Correlation: Attrition is most prevalent among staff earning Upto 5k monthly, suggesting that lower-tier salary brackets are more sensitive to turnover.


Educational Background: Employees with backgrounds in Life Sciences (44%) and Medical (36%) fields account for the majority of departures.



Gender Distribution: The dashboard tracks turnover differences between Male and Female staff to ensure equitable retention efforts.


4. DAX Measures Used
While the specific formulas are contained within the .pbix data model, the following measures were calculated to drive the dashboard visuals:


Employee Count: COUNT('EmployeeData'[EmployeeID]).


Attrition Rate: (Total Attrition / Total Employees) * 100 resulting in 12.7%.



Average Age: AVERAGE('EmployeeData'[Age]) resulting in 38.



Average Salary: AVERAGE('EmployeeData'[MonthlyIncome]) resulting in 6K.


Average Years: AVERAGE('EmployeeData'[TotalWorkingYears]) resulting in 7.09.
