# 📊 Social Media Engagement Dashboard

## Project Overview

The **Social Media Engagement Dashboard** is an interactive Power BI project created to analyze social media performance across different platforms, content types, categories, sentiments, posting days, and time slots.

This dashboard helps identify the best-performing platforms, content formats, posting times, and overall engagement trends.

---

## Dashboard Preview

![Social Media Engagement Dashboard](Dashboard_Preview.png)

---

## Project Objectives

The main objectives of this project are to:

- Track overall social media performance.
- Compare engagement across different platforms.
- Identify the best-performing content types.
- Analyze monthly engagement trends.
- Understand audience sentiment.
- Find the best day and time to publish content.
- Allow users to filter the dashboard dynamically.

---

## Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Posts | 5,000 |
| Total Views | 554.84M |
| Total Engagement | 47.33M |
| Average Engagement Rate | 11.96% |
| Total Shares | 4.18M |

---

## Dashboard Features

### 1. Engagement by Platform

This chart compares total engagement across different social media platforms.

| Platform | Engagement |
|---|---:|
| TikTok | 23.42M |
| Instagram | 7.50M |
| YouTube | 6.68M |
| Facebook | 5.16M |
| Twitter | 3.81M |
| LinkedIn | 0.76M |

TikTok generated the highest engagement among all platforms.

### 2. Monthly Engagement Trend

The line chart shows monthly engagement performance across 2024 and 2025.

It helps identify:

- Engagement growth and decline
- High-performing months
- Seasonal engagement patterns
- Changes in audience activity over time

### 3. Top Content Types by Engagement

| Content Type | Engagement |
|---|---:|
| Video | 10.52M |
| Stitch | 7.90M |
| Duet | 7.78M |
| Story | 3.18M |
| Live | 2.95M |

Video content generated the highest overall engagement.

### 4. Engagement by Sentiment

| Sentiment | Engagement | Percentage |
|---|---:|---:|
| Positive | 24.43M | 51.61% |
| Neutral | 16.12M | 34.06% |
| Negative | 6.78M | 14.33% |

Positive sentiment contributed more than half of the total engagement.

### 5. Best Day to Post

| Day | Engagement |
|---|---:|
| Monday | 6.66M |
| Tuesday | 6.93M |
| Wednesday | 7.49M |
| Thursday | 6.97M |
| Friday | 6.53M |
| Saturday | 6.43M |
| Sunday | 6.32M |

Wednesday was the best-performing day with **7.49M engagement**.

### 6. Day and Time-Slot Heatmap

The heatmap compares engagement rates across different days and time slots.

It helps identify:

- The most effective posting time
- High-engagement day and time combinations
- Low-performing publishing periods
- Audience activity patterns

---

## Dashboard Filters

The dashboard includes the following interactive filters:

- Date
- Platform
- Content Type
- Category
- Sentiment

These filters allow users to analyze specific sections of the dataset.

---

## Key Insights

- TikTok was the strongest platform with **23.42M engagement**.
- Video was the best-performing content type with **10.52M engagement**.
- Wednesday generated the highest day-wise engagement.
- Positive sentiment represented **51.61%** of total engagement.
- LinkedIn recorded the lowest platform engagement.
- The monthly trend showed noticeable engagement fluctuations across 2024 and 2025.
- The time-slot heatmap helps identify the most effective publishing schedule.

---

## Tools and Technologies Used

- Power BI
- Power Query
- DAX
- Microsoft Excel
- CSV Dataset
- Data Cleaning
- Data Modelling
- Data Visualization

---

## Project Workflow

1. Collected the social media engagement dataset.
2. Imported the dataset into Power BI.
3. Checked for missing values and data-quality issues.
4. Corrected data types using Power Query.
5. Created a date table for time-based analysis.
6. Built relationships between the required tables.
7. Created DAX measures for KPIs.
8. Designed charts and interactive filters.
9. Applied dashboard formatting and visual improvements.
10. Reviewed the final dashboard and extracted business insights.

---

## Repository Structure

```text
Social-Media-Engagement-Dashboard/
│
├── README.md
├── Dashboard_Preview.png
├── Social_Media_Engagement_Dashboard.pbix
└── social_media_engagement_dataset.csv
