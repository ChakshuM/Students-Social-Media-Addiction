# Students’ Social Media Addiction: A Power BI Analytical Report

## Overview

This project investigates the **impact of social media usage on student well-being**, focusing on sleep patterns, academic levels, and mental health.
Using **Power BI**, the analysis integrates survey data to visualize how platforms like Instagram, TikTok, and Facebook influence students' lifestyle and academic performance.

The report combines **data modeling**, **AI visualization**, and **custom R visuals** to uncover behavioral insights and correlations between social media engagement and student wellness.

---

## Table of Contents

1. [Overview](#overview)
2. [Tech Stack Used](#tech-stack-used)
3. [Project Objectives](#project-objectives)
4. [Data Modeling & Design](#data-modeling--design)
5. [Dashboard Structure](#dashboard-structure)
6. [Key Insights](#key-insights)
7. [Conclusion](#conclusion)

---

## Tech Stack Used

| Technology                                                                                                                       | Description                                              |
| -------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge\&logo=powerbi\&logoColor=black)                   | BI platform for report design and interactive dashboards |
| ![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge\&logo=microsoftpowerpoint\&logoColor=white) | Data transformation and ETL process                      |
| ![R Language](https://img.shields.io/badge/R-276DC3?style=for-the-badge\&logo=r\&logoColor=white)                                | Custom visual generation through R Visuals               |
| ![AI Visuals](https://img.shields.io/badge/AI%20Visuals-Decomposition%20Tree-blue?style=for-the-badge)                           | Used for advanced pattern and hierarchy analysis         |
| ![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge\&logo=microsoftexcel\&logoColor=white)                    | Dataset organization and data cleaning                   |
| ![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge\&logo=github\&logoColor=white)                          | Project version control and documentation                |

---

## Project Objectives

The primary goal of this project was to **analyze and visualize the relationship between social media usage and student well-being** using interactive Power BI dashboards.

**Key analytical questions:**

1. Which social media platforms are most used by students?
2. How does social media use affect **sleep duration** and **mental health**?
3. Do academic levels or gender influence social media behavior?
4. What is the overall distribution of social media impact across demographic groups?

---

## Data Modeling & Design

A **Star Schema Model** was implemented in Power BI to enable efficient querying and scalable data analysis.

### Model Components:

* **Fact Table:** Contains student-level social media usage, screen time, and mental health scores.
* **Dimension Tables:** Include demographic data (age, gender, academic level, platform).

**Calculated Columns & Measures:**

* *Average Sleep Hours*
* *Total Users per Platform*
* *Percentage of Students by Gender*
* *Mental Health Score (1–10 scale)*

This structure supported interactive visuals and optimized performance across multiple pages.

---

## Dashboard Structure

The report consists of **four pages**, each fulfilling a unique analytical purpose:

1. **Summary Page**

   * Central navigation hub with clickable buttons to access other pages.
   * KPIs for total students, gender distribution, and platform usage.
   * Snapshot of key metrics and patterns.

2. **Data Analysis Page**

   * Contains bar charts, pie charts, and heatmaps to explore behavioral patterns.
   * Displays relationships between **social media usage** and **academic performance**.

3. **AI Visual Page (Decomposition Tree)**

   * Uses **Power BI’s AI visual** to break down factors influencing performance and well-being.
   * Helps identify which demographics contribute most to affected performance levels.

4. **R Visual Page**

   * Custom R-based visualization for advanced statistical insights.
   * Displays **mental health score distribution by academic level** using density plots.

---

## Key Insights

* **Instagram** and **TikTok** emerged as the most used social media platforms.
* **Teenagers** reported shorter sleep durations (median ~6 hours) compared to adults (~7 hours).
* **Mental health scores** varied by academic level, with graduates showing higher resilience than high school students.
* Around **64% of students** indicated that social media usage negatively impacted academic performance.
* **Gender distribution** among social media users was nearly balanced (Female: 50.07%, Male: 49.93%).

---

## Screenshots

### Summary Dashboard
![Summary](https://github.com/user-attachments/assets/42b1d756-889a-4242-8378-d398f56d58bf)

### R Visual Page
![R Visuals](https://github.com/user-attachments/assets/b726ae49-0e24-4936-98d5-7b7f6a50957a)

### Decomposition Tree
![Decomposition Tree](https://github.com/user-attachments/assets/2478a7f9-5b2a-4771-b034-f54c541e6d79)

### Drill Through
![Drill Through](https://github.com/user-attachments/assets/7dc9026c-f758-49ad-b17f-126ea3cb656c)

### Data Analysis
![Data Analysis](https://github.com/user-attachments/assets/d027c652-b089-4e83-bb0b-0222f9e75795)

---

## Conclusion

This project demonstrates how **Power BI** can be used to explore the intersection of technology, behavior, and well-being among students.
By combining **data modeling**, **AI visuals**, and **R analytics**, it provides a complete view of how social media usage impacts **academic performance**, **mental health**, and **daily routines**.

The report not only showcases analytical and visualization skills but also emphasizes how data-driven insights can guide interventions to promote **healthier digital habits** for students.
