# 🚖 Uber Ride Analytics Dashboard | Power BI

<p align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0176D3?style=for-the-badge)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=for-the-badge)
![Excel](https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github)

</p>

---

## 📌 Project Overview

This project presents an **end-to-end Business Intelligence solution** developed using **Power BI** to analyze Uber ride booking data. The dashboard transforms raw booking records into actionable business insights using **Power Query, DAX, Data Modeling, and Interactive Visualizations**.

The report helps stakeholders monitor key business metrics, identify operational bottlenecks, analyze customer behavior, evaluate revenue performance, and make data-driven decisions.

---

# 🎯 Business Problem

Ride-booking companies generate millions of booking records every day. Without proper analysis, it is difficult to identify revenue trends, cancellation patterns, peak demand periods, customer satisfaction levels, and operational inefficiencies.

This dashboard helps answer questions such as:

- Which vehicle generates the highest revenue?
- Why are rides getting cancelled?
- Which time slots experience peak demand?
- Which payment methods are preferred?
- How satisfied are customers?
- Which locations generate the highest number of bookings?

---

# 🛠 Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Data Modeling (Star Schema)

---

# 📊 Dashboard Pages

## 🏠 Home

Navigation page providing quick access to all dashboards.

---

## 📈 Executive Dashboard

- Total Bookings
- Total Revenue
- Completion Rate
- Cancellation Rate
- Monthly Revenue Trend
- Booking Status Distribution

---

## 💰 Revenue Analysis

- Revenue by Vehicle Type
- Revenue by Payment Method
- Average Booking Value
- Average Ride Distance
- Monthly Revenue Trend

---

## ❌ Cancellation Analysis

- Customer Cancellation Reasons
- Driver Cancellation Reasons
- Ride Outcome Distribution
- Cancellation by Vehicle Type
- No Driver Found Analysis

---

## ⭐ Customer Experience

- Customer Ratings
- Driver Ratings
- Rating Distribution
- Fare vs Customer Rating
- Vehicle-wise Customer Satisfaction

---

## 📍 Time & Location Analysis

- Peak Booking Hours
- Monthly Booking Trend
- Top Pickup Locations
- Top Drop Locations
- Revenue by Route

---

# 📸 Dashboard Preview

## 🏠 Home Page

![Home](Screenshots/Home_Page.png)

---

## 📈 Executive Dashboard

![Executive Dashboard](Screenshots/Executive_Dashboard.png)

---

## 💰 Revenue Analysis

![Revenue Analysis](Screenshots/Revenue_Analysis.png)

---

## ❌ Cancellation Analysis

![Cancellation Analysis](Screenshots/Cancellation_Analysis.png)

---

## ⭐ Customer Experience

![Customer Experience](Screenshots/Customer_Experience.png)

---

## 📍 Time & Location Analysis

![Time & Location](Screenshots/Time_Location_Analysis.png)

---

# 📈 Key Business Insights

- 🚗 SUVs generated the highest overall revenue.
- 🌆 Evening hours recorded the highest ride demand.
- ❌ Customer cancellations were primarily caused by longer waiting times.
- 💳 UPI emerged as the most preferred payment method.
- ⭐ Premium vehicle categories achieved higher customer ratings.
- 📍 A small number of pickup locations contributed to a significant portion of total bookings.

---

# 📂 Project Structure

```
Uber-Ride-Analytics-PowerBI
│
├── Dashboard
│   └── Uber_Ride_Analytics.pbix
│
├── Dataset
│   └── Uber_Rides.xlsx
│
├── Screenshots
│   ├── Home_Page.png
│   ├── Executive_Dashboard.png
│   ├── Revenue_Analysis.png
│   ├── Cancellation_Analysis.png
│   ├── Customer_Experience.png
│   └── Time_Location_Analysis.png
│
├── README.md
│
└── LICENSE
```

---

# 📊 Data Model

This project follows a **Star Schema** data model.

### Fact Table

- Uber_Rides

### Dimension Tables

- Calendar

The model enables efficient filtering, time intelligence, and optimized report performance.

---

# 📌 DAX Measures

Some of the key DAX measures created include:

- Total Bookings
- Completed Bookings
- Cancelled Bookings
- Total Revenue
- Completion Rate
- Cancellation Rate
- Average Booking Value
- Average Ride Distance
- Average Customer Rating
- Average Driver Rating

---

# 📚 Skills Demonstrated

- Data Cleaning
- Data Transformation
- Power Query
- Data Modeling
- DAX
- KPI Design
- Interactive Dashboards
- Business Intelligence
- Data Visualization
- Data Storytelling

---

# 🚀 Future Improvements

- Power BI Service Deployment
- Row-Level Security (RLS)
- Dynamic Tooltips
- Drill-through Pages
- Mobile Layout Optimization
- Forecasting
- Real-time Dashboard Integration

---

# 👨‍💻 Author

**Roshan Jadhao**

If you found this project helpful, feel free to ⭐ the repository.

---
