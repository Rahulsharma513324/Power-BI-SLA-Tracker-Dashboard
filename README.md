
![Dashboard Preview](SLA%20Dashboard-Preview.png)

# Data Governance SLA Tracker Dashboard



## Project Overview
This Power BI dashboard was developed to monitor and analyze operational efficiency within a Data Governance team. It tracks a monthly workload of 80 tickets, providing a comprehensive view of team throughput, individual performance, and Service Level Agreement (SLA) health.

## Key Features
- **Operational Health Analytics:** Monitors total volume (80), closed requests (60), and pending backlog (20) to ensure steady workflow.
- **SLA & Rejection Monitoring:** Tracks a 75% closure rate and an 8.75% rejection rate to maintain process quality standards.
- **Analyst Performance Matrix:** An interactive table using conditional formatting to highlight top performers based on volume and quality (led by Rahul Sharma with a 4.50/5.00 rating).
- **Volume Trend Analysis:** Clustered column charts visualize weekly inflow vs. outflow, identifying Week 3 as the peak period with 20 incoming tickets.
- **Categorical Breakdowns:** Donut charts and Treemaps analyze workload distribution by Request Type (e.g., Country Changes, Name Changes) and Status.

## Tools Used
- **Power BI:** Data modeling, DAX calculations, and interactive UI/UX visualization.
- **DAX Logic:** Implementation of `USERELATIONSHIP` to manage dual-date tracking for Received vs. Closed dates.
- **Power Query:** ETL processes for cleaning and transforming raw operational logs.
