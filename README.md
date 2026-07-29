# 🚖 Uber Ride Booking Analytics Dashboard

> An interactive Business Intelligence solution built in **Microsoft Power BI** to monitor booking performance, revenue trends, ride cancellations, customer experience, and operational efficiency through data-driven dashboards.

---

## Business Problem

Ride-booking platforms generate thousands of booking records every day, but raw transactional data alone provides little business value. Decision-makers need a consolidated view of operational performance to understand demand patterns, monitor revenue, investigate ride cancellations, and improve customer satisfaction.

This project converts raw ride booking data into an interactive analytics solution that enables stakeholders to identify trends, monitor KPIs, and support operational decision-making.

---

## Solution Overview

The solution follows a complete Business Intelligence workflow:

- Cleaned and transformed raw Excel data using **Power Query**
- Built a dimensional data model using a **Star Schema**
- Created business KPIs with **DAX**
- Designed interactive dashboards for executive reporting
- Enabled dynamic filtering through slicers and cross-highlighting

The dashboards are intended for operational managers and business stakeholders who require quick access to booking performance and service metrics.

---

## Technology Stack

| Category | Technology |
|-----------|------------|
| Business Intelligence | Microsoft Power BI Desktop |
| Data Preparation | Power Query |
| Analytics | DAX |
| Data Source | Microsoft Excel |
| Data Modeling | Star Schema |

---

## Project Architecture

```text
Uber Dataset
      │
      ▼
Power Query
(Data Cleaning & Transformation)
      │
      ▼
Star Schema Data Model
(Calendar + Uber_Rides)
      │
      ▼
DAX Measures
(KPIs & Business Metrics)
      │
      ▼
Interactive Power BI Dashboards
      │
      ▼
Business Insights
```

---

## Dashboard Overview

### 📊 Executive Dashboard

Provides a high-level overview of business performance through key operational KPIs.

**Highlights**

- Total Bookings
- Total Revenue
- Completion Rate
- Cancellation Rate
- Monthly Booking Trend
- Booking Status Distribution

---

### 💰 Revenue Analysis

Focuses on financial performance across different ride categories.

**Highlights**

- Revenue by Vehicle Type
- Revenue by Payment Method
- Monthly Revenue Trend
- Average Booking Value
- Average Ride Distance

---

### ❌ Cancellation Analysis

Analyses failed bookings to identify operational bottlenecks.

**Highlights**

- Customer Cancellation Reasons
- Driver Cancellation Reasons
- Ride Outcome Distribution
- Cancellation by Vehicle Type
- Booking Status Analysis

---

### ⭐ Customer Experience

Measures service quality using customer and driver feedback.

**Highlights**

- Customer Ratings
- Driver Ratings
- Rating Distribution
- Fare vs Customer Rating
- Vehicle-wise Customer Satisfaction

---

### 📍 Time & Location Analysis

Explores booking demand across different time periods and locations.

**Highlights**

- Booking Trends
- Peak Booking Hours
- Pickup Locations
- Drop Locations
- Revenue by Route

---

## Key Features

- End-to-end data transformation using Power Query
- Star Schema data model for efficient reporting
- Calendar dimension for time-based analysis
- DAX measures for KPI calculation
- Interactive slicers and cross-filtering
- Multi-page dashboard navigation
- Business-focused visualizations for operational analysis

---

## Key Business Insights

The dashboard enables stakeholders to:

- Monitor booking volume and operational performance
- Compare revenue across vehicle categories
- Evaluate ride completion and cancellation rates
- Identify major cancellation reasons
- Analyse customer and driver ratings
- Track booking demand by time and location
- Understand payment method preferences

---

## Repository Structure

```text
Uber-Ride-Analytics-PowerBI/
│
├── reports/
│   └── uber_rides.pbix
│
├── data/
│   └── uber.xlsx
│
├── screenshots/
│   └── cancellation_analysis.png
│   └── customer & driver experience.png
│   └── executive_overview.png
│   └── home_page.png
│   └── revenue_analysis.png
│   └── time and location analysis.png
│    
├── README.md
│
└── LICENSE
```

---

## How to Open the Project

1. Clone or download this repository.
2. Open `reports/uber_rides.pbix` using **Microsoft Power BI Desktop**.
3. If prompted, reconnect the Excel dataset from the `Dataset` folder.
4. Refresh the data model to load the latest data.

---

## Dataset Information

The dataset contains ride-level booking information, including:

- Booking Status
- Booking Date
- Vehicle Type
- Pickup Location
- Drop Location
- Ride Distance
- Booking Value
- Payment Method
- Customer Rating
- Driver Rating
- Cancellation Reasons

Missing values were analysed during data preparation and retained where they represented valid business scenarios, such as cancelled rides without payment details.

---

## Author

**Roshan Jadhao**

If you found this project useful, consider giving the repository a ⭐.
