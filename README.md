# Health-Operations: Procedure-Delay-Analytics
# Link Dashboard: https://public.tableau.com/app/profile/sandra.igboabuchukwu/viz/Procedure_Delay_Insight_dashboard/Dashboard2?publish=yes
# 1. Project Overview

This project analyses hospital surgical delay data to identify the most common causes, timing patterns, and personnel affected. 
The goal is to provide operational insights that improve scheduling efficiency, reduce patient waiting times, and optimise hospital resource allocation.

# Problem Statement

Hospitals frequently face surgical delays, which negatively impact patients, families, and staff. These delays cascade into longer waiting times, resource underutilization, and stressed medical teams.

Leadership needed to answer:

What are the primary drivers of surgical delays?

When do delays occur most frequently?

Which surgeons and anaesthetists are most affected?

# Business Impact

Delays are not just numbers; they impact human lives. 
A patient fasting overnight is forced to wait for hours because a previous surgery ran late. 
Families grow anxious, and doctors face mounting stress as backlogs increase. 
By identifying delay drivers and time patterns, the hospital can cut operational inefficiencies, reduce delays by up to 30%, and improve patient trust and satisfaction.

# 2. Objectives

Analyse causes of surgical delays (previous case, surgeon-related, anaesthetist-related, emergencies).

Identify high-delay personnel (surgeons and anaesthetists).

Detect peak delay times by day and hour.

Provide recommendations to optimise scheduling and staff readiness.

# 3. Data Sources

The dataset contained records of surgical procedures, including:

Surgeon & Anaesthetist Assignments

Procedure Start Times

Delay Reasons (previous case delayed, surgeon-related, anaesthetist-related, emergencies, patient arrival)

Day of Week & Hour of Day

Tools Used: Tableau (dashboard creation & visualisation), Excel (data preprocessing).

# 4. Data Cleaning and Preparation

Standardised names of surgeons/anaesthetists.

Removed duplicate procedure records.

Structured data by delay reasons, time of day, and personnel.

Created calculated fields in Tableau to group delays by category and frequency.

# 5. Methodology

Descriptive Analysis: Count and categorise delays by reason.

Trend Analysis: Identify peak hours and high-delay days.

Personnel Analysis: Rank surgeons and anaesthetists by delay frequency.

Visualisation: Build interactive Tableau dashboards to explore patterns.

# 6. Key Findings
6.1 Top Delay Contributors

Previous Case Delays

Surgeon-related delays

Anaesthetist-related delays

Emergencies

# 6.2 Most Affected Personnel

Surgeons: Dr. Ekwe, Dr. Adedapo, Dr. Ogbu, Dr. Ogedegbe

Anaesthetists: Dr. Ugheoke, Dr. Solanke, Dr. George

# 6.3 When Do Delays Peak?

Time: 8 AM – 10 AM (critical start-of-day hours)

Days: Mid-week (Tuesdays & Wednesdays) had the highest delays; weekends had fewer.

# 7. Insights and Recommendations

Optimise Scheduling: Stagger high-volume procedures across days to reduce bottlenecks.

Morning Readiness Checks: Ensure all staff are prepped before 8–10 AM “danger or peak hours.”

Accountability Tracking: Monitor recurring staff-linked delays and develop improvement plans.

Emergency Buffers: Allocate time slots for emergencies to avoid cascading effects.

# 8. Conclusion

The Surgical Delay Dashboard provided leadership with clear visibility into where, when, and why delays happen.
By implementing optimized scheduling, staff accountability, and emergency buffers, hospitals could reduce delays 
by 30% and significantly improve operational efficiency and patient care delivery.
