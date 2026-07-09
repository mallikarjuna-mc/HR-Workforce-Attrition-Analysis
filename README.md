# HR Workforce Performance & Attrition Analysis

## Project Overview

This project analyzes workforce data to identify patterns in employee attrition, retention, performance, engagement, satisfaction, attendance, recruitment sources, and employee tenure.

The objective is to identify key workforce patterns and provide actionable insights that can support HR decision-making and employee retention strategies.

## Tools Used

- Microsoft Excel
- Power Query
- PivotTables and PivotCharts
- GETPIVOTDATA
- Slicers and Report Connections
- Excel Charts and Dashboard Design

## Dataset Overview

The dataset contains 311 employee records and 36 columns covering employee demographics, employment status, department, position, salary, performance score, engagement survey results, employee satisfaction, recruitment source, manager information, attendance, absences, hire date, and termination details.

## Business Questions

1. What is the overall employee attrition and retention rate?
2. Which departments have the highest attrition rates?
3. Which job positions contribute most significantly to employee attrition?
4. What are the most common reasons for employee termination?
5. How does employee performance vary across departments?
6. How do employee engagement and satisfaction levels vary across performance groups?
7. Which recruitment sources show stronger employee retention outcomes?
8. Which manager teams show higher attrition rates after considering team size?
9. How do attendance patterns differ across employee performance groups?
10. How have hiring and termination trends changed over time?
11. How does employee tenure differ between retained and terminated employees?.


## Data Cleaning & Preparation

The dataset was cleaned and prepared using Excel and Power Query before analysis.

Key preparation steps included:

- Reviewed and corrected column data types.
- Checked for duplicate employee records.
- Handled null values appropriately, including blank termination dates for active employees.
- Applied text cleaning and consistency checks to categorical fields.
- Validated employee status, department, performance score, and termination-related categories.
- Created calculated fields required for analysis, including employee status grouping, age groups, tenure-related fields, and year-based fields for hiring and termination trend analysis.
- Built PivotTables to calculate attrition, retention, performance distribution, recruitment outcomes, attendance patterns, workforce trends, and tenure distribution.
- Used `GETPIVOTDATA` to connect selected helper tables dynamically with PivotTable results.
- Added slicers and report connections to make the dashboard interactive.

  ## Key Insights

- The overall workforce attrition rate was **33.44%**, with 104 terminated employees and 207 retained employees out of 311 total employees.
- Production showed the highest meaningful department-level attrition rate at **39.71%**, while Software Engineering recorded **36.36%** attrition from a much smaller employee base.
- Production Technician I contributed the highest number of terminations with **52 exits**, while Production Technician II recorded a higher attrition rate of **45.61%**.
- The most frequent termination reason was **Another Position** with 20 exits, followed by **Unhappy** with 14 and **More Money** with 11.
- **78.14%** of employees were rated Fully Meets. Sales recorded the highest PIP share at **12.90%**.
- Employees rated Exceeds had the highest average engagement score of **4.48**, while PIP employees had the lowest at **2.22**. Satisfaction showed a similar downward pattern.
- Employee Referral achieved **83.87% retention**, while Indeed and LinkedIn combined high recruitment volume with retention rates of **75.86%** and **76.32%** respectively.
- Several manager teams recorded attrition rates above the overall company rate, with the teams associated with Amy Dunn and Webster Butler each recording **61.90% attrition**.
- Recent lateness increased sharply among lower performance groups: Exceeds employees averaged **0 late days**, while PIP employees averaged **4.31 days late** in the last 30 days.
- Hiring peaked at **83 employees in 2011**, while terminations peaked at **23 employees in 2015**.
- Terminated employees had an average tenure of **2.93 years**, compared with **5.73 years** for retained employees, showing that attrition was concentrated among shorter-tenure employees.


## Business Recommendations

- Strengthen early-tenure retention through structured onboarding reviews, role-expectation checks, manager feedback sessions, and career discussions during the first two years of employment.
- Investigate the high attrition levels in Production Technician roles by reviewing workload, shift patterns, compensation competitiveness, supervisor support, and career progression opportunities.
- Address major employee exit drivers through stay interviews, compensation benchmarking, internal mobility opportunities, clearer career paths, and work-schedule reviews.
- Conduct deeper team-level reviews for groups with attrition rates significantly above the company average. Use engagement feedback, workload data, exit interviews, and manager-support assessments before drawing conclusions about management effectiveness.
- Prioritize recruitment channels that combine reasonable hiring volume with stronger retention outcomes. Review candidate-role fit, screening quality, and expectation alignment for channels showing weaker retention.
- Use declining engagement and repeated recent lateness as signals for further investigation and supportive interventions such as manager check-ins, role clarification, coaching, and workload reviews.

## Dashboard Preview

![HR Analytics Dashboard](HR_Analytics_Dashboard.png)

## Project Files

- `HR_Workforce_Attrition_Analysis.xlsx` — Complete Excel workbook containing cleaned data, analysis, PivotTables, helper tables, interactive slicers, and the final dashboard.
- `HR_Analytics_Dashboard.png` — Dashboard preview image.
    
