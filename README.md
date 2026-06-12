# 📞 Call Center Analysis

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)

-----

## 📌 Project Overview

A full-scale business intelligence project analyzing **5,000 call center records** across multiple attributes including agent performance, call topics, resolution status, satisfaction ratings, and call timing. Data was modeled using a **Star Schema in Power BI** with a central fact table and 5 dimension tables, producing a 3-page interactive dashboard — uncovering critical insights around agent performance, SLA compliance, call resolution, and customer satisfaction.

|Metric                       |Value    |
|-----------------------------|---------|
|Total Calls                  |5,000    |
|Answered Calls               |4,054    |
|Abandoned Calls              |946      |
|Answer Rate                  |81.08%   |
|Resolution Rate              |72.9%    |
|Average Satisfaction         |3.40 / 5 |
|Average Speed of Answer (ASA)|67.52 sec|
|SLA 20 sec                   |9.23%    |
|AHT (Average Handle Time)    |3.75 min |
|Total Agents                 |8        |
|Calls per Agent              |625      |

-----

## 🗂️ Repository Structure

```
Call-Center-Analysis/
│
├── HR_PROJECT.pbix              # Power BI dashboard file
│
├── Modeling .JPG                # Star schema diagram
├── Overview .JPG                # Overview page screenshot
├── Agents .JPG                  # Agents page screenshot
├── Performance .JPG             # Performance page screenshot
│
└── README.md
```

-----

## 🏗️ Data Model — Star Schema

![Call Center Schema](Modeling%20.JPG)

The Power BI data model follows a **Star Schema** design with one central fact table surrounded by 5 dimension tables and a dedicated measures table.

|Table               |Type     |Key Fields                                                                                                                                                             |
|--------------------|---------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|`Fact_Call_Center`  |Fact     |Agent_key, Answered_calls_key, AvgTalkDuration, Call_Id, Date_key, Hour, Minute, Resolved_key, Satisfaction_rating, Second, Speed_of_answer_in_seconds, Time, Topic_key|
|`Dim_agent`         |Dimension|Agent, Agent_key                                                                                                                                                       |
|`Dim_date`          |Dimension|Date, Date_key, Day of Week, Month, Quarter, Year                                                                                                                      |
|`Dim_answered_calls`|Dimension|Answered (Y/N), Answered_calls_key                                                                                                                                     |
|`Dim_resolved_calls`|Dimension|Resolved, Resolved_key                                                                                                                                                 |
|`Dim_topic`         |Dimension|Topic, Topic_key                                                                                                                                                       |
|`_Measures`         |Measures |Abandoned calls, Abandonment Rate, Agents, Answered calls                                                                                                              |

### Data Flow Steps

1. **Ingestion** — Loaded the source dataset (5,000 rows) into Power BI
1. **Modeling** — Structured data into a Star Schema: 1 fact table + 5 dimension tables + 1 measures table
1. **Transformation** — Extracted time dimensions (Hour, Minute, Second), created date hierarchy (Year → Quarter → Month → Day)
1. **DAX Measures** — Built all KPIs: Answered Calls, Abandoned Calls, Abandonment Rate, Resolution Rate, ASA, AHT, SLA %, Avg Satisfaction
1. **Dashboard** — Delivered a 3-page interactive report with slicers for Agent, Topic, Weekday, Hour, Resolved, and Satisfaction Rating

-----

## 📊 Power BI Dashboard

The dashboard spans **3 pages** — Overview, Agents, and Performance — each with dedicated slicers relevant to the page topic.

-----

### Page 1 — Overview

![Overview Page](Overview%20.JPG)

**KPIs:** Total Calls (5.000K) · Answered Calls (4.054K) · Abandoned Calls (946) · Resolution Rate (72.9%) · Average Satisfaction (3.40)

**Visuals:**

- 📈 Line Chart: Total Calls by Year, Quarter and Month — Jan 2021 (~1,770) → Feb 2021 (~1,616) → Mar 2021 (~1,612) — showing a declining trend across Q1 2021
- 🟦 Treemap: Satisfaction Distribution — Rating 3 (1.22K) · Rating 4 (1.18K) · Rating 5 (0.84K) · Rating 2 (0.42K) · Rating 1 (0.40K)
- 📊 Stacked Bar: Total Calls by Topic and Answered (Y/N) — Streaming leads · Technical Support · Payment Related · Admin Support · Contract Related — all showing ~80% answered rate
- 🍩 Donut: Total Calls by Answered (Y/N) — Answered 81.08% (4.054K) · Not Answered 18.92% (946)

**Slicers:** Agent / Topic / Month / Answered (Y/N)

-----

### Page 2 — Agents

![Agents Page](Agents%20.JPG)

**KPIs:** Total Calls (5.000K) · Agents (8) · Average Satisfaction (3.40) · Calls per Agent (625)

**Visuals:**

- 📋 Table: Agent Performance Summary — Answered Rate, Resolution Rate, Average Speed of Answer (ASA) per agent:

|Agent    |Answered Rate|Resolution Rate|ASA (sec)|
|---------|-------------|---------------|---------|
|Dan      |82.6%        |74.4%          |67.28    |
|Stewart  |82.0%        |72.9%          |66.18    |
|Jim      |80.5%        |72.8%          |66.34    |
|Joe      |61.6%        |73.5%          |70.99    |
|Martha   |80.6%        |72.3%          |69.49    |
|Greg     |60.4%        |72.9%          |68.44    |
|Diane    |79.1%        |71.4%          |66.27    |
|Becky    |61.9%        |73.2%          |65.33    |
|**Total**|**81.1%**    |**72.9%**      |**67.52**|

- 📊 Bar Chart: AHT (min) by Agent — Dan (3.9) · Jim (3.8) · Greg (3.8) · Stewart (3.8) · Joe (3.7)
- 📊 Bar Chart: Average Satisfaction by Agent — Martha leads (3.47) · Dan (3.45) · Diane (3.41) · Greg & Stewart (3.40) · Jim (3.39) · Becky (3.37) · Joe (3.33)
- 📊 Stacked Bar: Total Calls by Agent and Answered (Y/N) — Jim leads in total calls · all agents show consistent ~80% answer rate

**Slicers:** Agent / Topic / Resolved / Satisfaction Rating

-----

### Page 3 — Performance

![Performance Page](Performance%20.JPG)

**KPIs:** Total Calls (5.000K) · Average Speed of Answer (67.52 sec) · SLA 20 sec (9.23%) · AHT (3.75 min)

**Visuals:**

- 📈 Area Chart: Total Calls by Hour — Peak hours at Hour 11 (594) and Hour 13 (590) · steady volume from Hour 9–17 · sharp drop at Hour 18 (14 calls)
- 📊 Bar Chart: Total Calls by Weekday Name — Monday leads · relatively consistent across all 7 days · Tuesday slightly lowest
- 📊 Bar Chart: SLA by Topic — Payment Related (10.15%) · Streaming (9.92%) · Contract Related (9.89%) · Admin Support (8.18%) · Technical Support (7.95%)
- 🍩 Donut: Total Calls by Resolved — Resolved Y 72.92% (3.646K) · Resolved N 27.08% (1.354K)

**Slicers:** Topic / Agent / Weekday Name / Hour

-----

## 📈 Key Findings & Strategic Analysis

### 1. Answer Rate — Solid but Improvable

**81.08%** of calls are answered — meaning nearly **1 in 5 calls is abandoned** (946 calls). Abandoned calls represent lost customer interactions and potential revenue.

**Action:** Investigate peak abandonment hours; introduce callback options during high-volume periods; set an 85%+ answer rate target.

-----

### 2. Resolution Rate — 27% of Issues Go Unresolved

Only **72.9%** of calls are resolved — leaving **1,354 calls** unresolved. This directly impacts customer satisfaction and drives repeat calls, increasing operational costs.

**Action:** Identify the most common unresolved topics; build agent knowledge bases for recurring issues; introduce escalation paths for complex unresolved cases.

-----

### 3. SLA Performance — Critical Gap

Only **9.23%** of calls are answered within the 20-second SLA target — meaning **90.77% of answered calls breach the SLA**. The Average Speed of Answer is **67.52 seconds**, more than 3× the target.

**Action:** Reduce ASA through better call routing, IVR optimization, and increasing staffing during peak hours (10:00–13:00).

-----

### 4. Agent Performance — Dan & Stewart Lead

|Top Performers|Answered Rate|Resolution Rate|Satisfaction                   |
|--------------|-------------|---------------|-------------------------------|
|Dan           |82.6%        |74.4%          |3.45                           |
|Stewart       |82.0%        |72.9%          |3.40                           |
|Martha        |80.6%        |72.3%          |**3.47** (highest satisfaction)|

|Needs Improvement|Answered Rate|Resolution Rate|Satisfaction |
|-----------------|-------------|---------------|-------------|
|Joe              |61.6%        |73.5%          |3.33 (lowest)|
|Greg             |60.4%        |72.9%          |3.40         |
|Becky            |61.9%        |73.2%          |3.37         |

Joe, Greg, and Becky answer significantly fewer calls (~60%) compared to top performers (~82%). Despite this, their resolution rates are comparable — suggesting the issue is call availability/routing, not skill.

**Action:** Review call routing logic; investigate why bottom-3 agents have ~20% lower answer rates; pair them with top performers for shadowing sessions.

-----

### 5. Peak Hours — Staffing Mismatch

Call volume peaks between **Hours 10–13** (547–594 calls/hour) and drops sharply after Hour 17. If staffing doesn’t match this curve, SLA breaches will concentrate in peak windows.

**Action:** Implement dynamic scheduling aligned to the hourly call curve; ensure maximum agent availability between 10:00–14:00.

-----

### 6. Topic Analysis — Payment & Streaming Are Highest Volume

Streaming and Technical Support generate the highest call volumes, while Payment Related calls have the highest SLA breach rate (10.15%). This suggests Payment queries are more time-sensitive but getting slower responses.

**Action:** Create a dedicated Payment Support queue with priority routing; build self-service payment FAQs to deflect simple queries.

-----

### 7. Satisfaction — Room for Improvement

Average satisfaction is **3.40 / 5** — meaning the majority of customers are neutral to moderately satisfied. Rating 1 and 2 together represent **~820 calls (16.4%)** of highly dissatisfied customers.

**Action:** Follow up on all Rating 1–2 calls with a callback within 24 hours; identify common themes in low-satisfaction calls through call tagging.

-----

### 8. Call Volume Trend — Declining Month-over-Month

Calls dropped from **1,770 in January** to **1,612 in March 2021** — a decline of ~9% in 3 months. This could indicate seasonality, improved self-service, or reduced customer engagement.

**Action:** Investigate whether the decline correlates with a specific topic reduction or agent availability changes; monitor Q2 2021 to determine if the trend continues.

-----

## 🎯 Strategic Recommendations Roadmap

### Tier 1 — Immediate Action (Next 30 Days)

|Action                             |Detail                                                                                                 |Estimated Impact                      |
|-----------------------------------|-------------------------------------------------------------------------------------------------------|--------------------------------------|
|SLA Emergency Review               |Average ASA is 67.52 sec vs 20 sec target — audit call routing, IVR flow, and peak staffing immediately|Reduce ASA from 67 sec toward 30 sec  |
|Callback Option for Abandoned Calls|Introduce automated callback for the 946 abandoned calls per period                                    |Recover 50%+ of abandoned interactions|
|Payment Support Priority Queue     |Route Payment Related calls (highest SLA breach) to a dedicated fast-response team                     |Reduce Payment SLA breach from 10.15% |

### Tier 2 — Short Term (60–90 Days)

|Action                      |Detail                                                                                      |Estimated Impact                          |
|----------------------------|--------------------------------------------------------------------------------------------|------------------------------------------|
|Agent Performance Coaching  |Pair Joe, Greg, and Becky (60% answer rate) with Dan and Stewart (82%); review routing logic|Improve bottom-3 answer rate to 75%+      |
|Resolution Rate Improvement |Build topic-specific knowledge bases; introduce escalation paths for unresolved calls       |Improve resolution rate from 72.9% to 80%+|
|Peak Hour Staffing Alignment|Reschedule agent shifts to maximize coverage between 10:00–14:00                            |Reduce peak SLA breaches by 30%           |

### Tier 3 — Medium Term (6 Months)

|Action                             |Detail                                                                       |Estimated Impact                           |
|-----------------------------------|-----------------------------------------------------------------------------|-------------------------------------------|
|Self-Service IVR Expansion         |Deflect simple Payment and Contract queries to IVR/FAQ; reduce inbound volume|Reduce call volume by 10–15%               |
|Satisfaction Recovery Program      |Callback all Rating 1–2 customers within 24 hours; track re-satisfaction rate|Improve avg satisfaction from 3.40 to 3.70+|
|Real-Time Dashboard for Supervisors|Live SLA and queue monitoring for supervisors to intervene dynamically       |Continuous SLA compliance improvement      |

-----

## 💰 Financial Impact Summary

|Metric                      |Value               |
|----------------------------|--------------------|
|Total Calls                 |5,000               |
|Abandoned Calls             |946 (18.92%)        |
|Unresolved Calls            |1,354 (27.08%)      |
|SLA Compliance              |9.23% (target: 80%+)|
|Low Satisfaction Calls (1–2)|~820 calls (16.4%)  |

**Impact of Improvements:**

|Scenario                                 |Calls Recovered            |Estimated Value                |
|-----------------------------------------|---------------------------|-------------------------------|
|Reduce abandonment from 18.92% to 10%    |~446 calls recovered       |Higher first-contact resolution|
|Improve resolution rate from 72.9% to 85%|~601 additional resolutions|Reduced repeat call volume     |
|Improve SLA from 9.23% to 50%            |Structural improvement     |Significant satisfaction uplift|

-----

## 🛠️ Tech Stack

|Tool                |Role                                                                                                                    |
|--------------------|------------------------------------------------------------------------------------------------------------------------|
|**Power BI Desktop**|Data modeling, DAX measures, 3-page interactive dashboard                                                               |
|**Power Query**     |Data cleaning, time extraction (Hour, Minute, Second), date hierarchy                                                   |
|**DAX**             |All KPI measures — Answered Calls, Abandoned Calls, Abandonment Rate, Resolution Rate, ASA, AHT, SLA %, Avg Satisfaction|
|**Star Schema**     |Data model — 1 fact table, 5 dimension tables, 1 measures table                                                         |
|**Excel / CSV**     |Source data format — 5,000 call records                                                                                 |

-----

## 🚀 How to Reproduce

### Prerequisites

- Power BI Desktop (free)
- The source call center dataset (CSV)

### Steps

1. **Load the data** — Open Power BI Desktop → `Get Data → Text/CSV` → load the call center dataset
1. **Build the Star Schema** — In Power Query, split into 5 dimension tables (Agent, Date, Answered Calls, Resolved Calls, Topic) and 1 fact table, then establish relationships in Model view
1. **Create DAX Measures** — Build all KPIs in the `_Measures` table: Answered Calls, Abandoned Calls, Abandonment Rate, Resolution Rate, ASA, AHT, SLA %, Avg Satisfaction
1. **Build the Dashboard** — Reproduce the 3 report pages with slicers for Agent, Topic, Weekday, Hour, Resolved, and Satisfaction Rating
1. **Open the pre-built file** — Alternatively, open the `.pbix` file directly and refresh the data source path if prompted

-----

## 👤 Author

Built as a personal business intelligence project, demonstrating end-to-end data modeling, DAX development, and executive-level dashboard design for a call center operations dataset.

-----

## 📄 License

This project is licensed under the MIT License.
