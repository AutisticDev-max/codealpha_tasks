 HR Analytics Dashboard

This Power BI dashboard provides a comprehensive view of 
Human Resources metrics**, including workforce composition, recruitment, employee performance, satisfaction, and predictive hiring forecasts.  
It is designed to help HR teams and managers make data-driven decisions.



 Contents

 `Human Resource dashboard.pbix` — Interactive Power BI file  
`/screenshots` — Dashboard images for reference  
 README.md — Documentation of visuals, metrics, and usage  



 Page 1 — HR Overview & Recruitment

Purpose: Quickly show HR metrics, workforce trends, and recruitment insights at a glance.

Visual 1 — KPI Cards (Top Row, 4 cards)

Total Employees:Count of Employee ID → shows total workforce  
Active Employees:Count of Employee ID where Termination Date is blank → shows current active workforce  
Terminated Employees: Count of Employee ID where Termination Date is not blank → shows workforce churn  
Turnover Rate (%):DAX measure → workforce churn percentage  

Visual 2 — Turnover Trend (Line Chart)

X-axis:Termination Date (Month/Year)  
Y-axis:Count of Employee ID  
Purpose:Track employee departures over time to identify spikes or patterns.

Visual 3 — Active vs Terminated (Donut Chart)

Legend:Current Employment Status  
Values:Count of Employee ID  
Purpose:Visualize workforce composition (e.g., green = Active, red = Terminated).  

Visual 4 — Recruitment Source (Bar Chart)

X-axis: Recruitment Source  
Y-axis: Count of Employee ID  
Purpose:Identify which hiring channels bring in the most employees.

Visual 5 — Hiring Trend (Line Chart)

X-axis:Date of Hire (Month/Year)  
Y-axis:Count of Employee ID  
Purpose:Show hiring activity and trends over time.  

Page Layout Summary:
Top: KPI cards  
Middle: Turnover Trend (Line Chart)  
Side/Middle: Active vs Terminated (Donut)  
Bottom: Recruitment Source (Bar) + Hiring Trend (Line)  

 Page 2 — Performance, Satisfaction & Forecast

Purpose: Analyze employee satisfaction, performance, and forecast hiring needs.

Visual 6 — Key Influencer

Analyze: Employee Satisfaction  
Explain By: Department, Performance Score, Gender, Race/Ethnicity, Engagement Survey, Special Projects Count, Absences, Days Late, Job Title, Manager Name  
Placement:Top-center or largest visual on the page for interaction  
Purpose: Identify key factors influencing employee satisfaction  

Visual 7 — Performance by Department (Bar Chart)

Axis:Department Name  
Values: Average Performance Score  
Placement:Right or below Key Influencer visual  

Visual 8 — Employee Satisfaction Histogram (Optional)

Field:Employee Satisfaction  
Placement:Beside or below Key Influencer visual  
Purpose: See distribution of satisfaction scores in detail  

Visual 9 — Hiring Forecast (Line Chart + Forecast)

Axis:Date of Hire  
Values:Count of Employee ID  
Forecast:Use Analytics pane → Forecast → 6 months  
Placement: Bottom or side, depending on layout  
Purpose: Predict future hiring needs  


Tools & Techniques

Power BI Desktop — Interactive dashboards  
DAX — Measures, KPIs, and forecasting  
Data Modeling — Relationships for accurate calculations  
Power Query — Data cleaning and transformation  
GitHub — Version control and documentation  

Purpose

Track workforce composition, turnover, and recruitment metrics  
Analyze employee performance and satisfaction  
Identify key influencers on satisfaction  
Predict future hiring needs with forecasting  
Enable HR teams to make data-driven decisions  

Screenshots

Screenshots of the dashboard pages are available in `/screenshots`:  
- `page1.png` — HR Overview & Recruitment  
- `page2.png` — Performance, Satisfaction & Forecast  




