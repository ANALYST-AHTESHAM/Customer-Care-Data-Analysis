# Customer-Care-Data-Analysis
<div align="center">

# 📊 DHSM Contact Center Analytics Dashboard

### End-to-end Power BI dashboard for contact center performance, agent productivity, and customer sentiment analysis

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-2C3E6B?style=for-the-badge&logo=microsoft&logoColor=white)
![Excel](https://img.shields.io/badge/Data%20Modeling-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

</div>

---

## 📌 Overview

**DHSM Contact Center Analytics** is a 3-page interactive Power BI dashboard built on **50,000 customer interactions** across Voice, Chat, WhatsApp, and Email channels for the period **Jan 1 – Jun 29, 2026**.

The dashboard gives leadership, team leads, and QA a single source of truth to track service-level KPIs, spot agent coaching opportunities, and monitor customer sentiment — all filterable by **Date, Queue, Agent, Country, and Media Type**.

> Built to turn raw interaction-level data into decisions: where volume is coming from, who's performing well, and where customer experience is slipping.

---

## 🖥️ Dashboard Preview

### 1️⃣ Executive Summary
KPI overview, call volume by queue/channel/sentiment, and monthly trend tracking.

![Executive Summary] ![(./dashboard_1_executive_summary.png](https://github.com/ANALYST-AHTESHAM/Customer-Care-Data-Analysis/blob/main/DHSM%20PROJECT-1.png))]

### 2️⃣ Agent Performance
Agent-level leaderboards for FCR% and call volume, handle-time and CSAT benchmarking, and a searchable agent detail table.

![Agent Performance]![(./dashboard_1_executive_summary.png](https://github.com/ANALYST-AHTESHAM/Customer-Care-Data-Analysis/blob/main/DHSM%20PROJECT-2.png))]

### 3️⃣ Quality & Sentiment
Sentiment distribution, CSAT by queue, disposition breakdown, and monthly satisfaction trends.

![Quality & Sentiment]![(./dashboard_1_executive_summary.png](https://github.com/ANALYST-AHTESHAM/Customer-Care-Data-Analysis/blob/main/DHSM%20PROJECT-3.png))]

---

## ✨ Key Features

- 🔍 **Cross-filtering slicers** — Date, Queue, Agent, Country, Media Type applied across all 3 report pages
- 📈 **KPI cards** — Total Calls, AHT, CSAT, FCR%, Abandonment%, Sentiment% at a glance
- 🏆 **Top 10 leaderboards** — agents ranked by call volume and by First Contact Resolution
- 💬 **Sentiment analytics** — Positive/Neutral/Negative breakdown by month and by queue
- 🗂️ **Disposition tracking** — Resolved, Escalated, Transferred, Callback, Abandoned, Pending Info
- 📊 **Trend analysis** — monthly CSAT, FCR%, and sentiment movement to catch shifts early
- 🧮 **Custom DAX measures** — AHT, CSAT, FCR%, Sentiment %, Abandonment Rate calculated from raw interaction logs

---

## 🧩 Dataset

| Field | Description |
|---|---|
| `InteractionID` | Unique ID per customer interaction |
| `AgentID / AgentName` | Agent handling the interaction (50 agents) |
| `QueueName` | Service queue (7 queues: Complaints, DDA Zoning, AXS Sales, etc.) |
| `MediaType` | Channel — Voice, Chat, WhatsApp, Email |
| `StartTime / EndTime` | Interaction timestamps used to calculate AHT |
| `CSAT / Sentiment` | Post-interaction satisfaction score and sentiment tag |
| `Disposition` | Interaction outcome (Resolved, Escalated, etc.) |

**Volume:** 50,000 interactions · 50 agents · 7 queues · 4 channels · 6-month period

---

## 🛠️ Tools & Skills Used

| Category | Tools |
|---|---|
| Visualization | Power BI Desktop |
| Data Prep & Modeling | Power Query, Data Modeling, Relationships |
| Calculations | DAX (Measures, Calculated Columns) |
| Analysis Techniques | KPI tracking, trend analysis, sentiment analysis, cohort/leaderboard ranking |

---

## 📈 Key Insights

- 📞 **Voice dominates** the channel mix at 56% of total volume
- ✅ **FCR held steady at 75%** with abandonment as low as 8%
- 😊 **45% positive sentiment** vs. 20% negative — overall healthy customer experience
- ⚠️ **General Inquiry** is the lowest-CSAT queue (1.43 vs. 1.49 average) — flagged for review
- 🏅 Top agents balance **speed and quality** — several high-CSAT agents also run above-average handle times, suggesting thoroughness over speed in their approach

---

## 🚀 How to Use

1. Clone/download this repo
2. Open `DHSM_Project.pbix` in **Power BI Desktop**
3. Use the slicers (Date, Queue, Agent, Country, Media Type) to filter any page
4. Explore all 3 report tabs: **Executive Summary → Agent Performance → Quality & Sentiment**

---

## 📬 Contact

Have feedback or want to collaborate on a similar analytics project? Feel free to connect!

<div align="center">

**⭐ If you found this project useful, consider giving it a star!**

</div>
