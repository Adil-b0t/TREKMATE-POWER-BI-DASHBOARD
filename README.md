# MahaTrails — Power BI Analytics Dashboard

An interactive Power BI dashboard analyzing trekking bookings across Maharashtra, built on a Python-generated synthetic dataset of ~8,500 records. The dashboard tracks bookings, revenue, customer demographics, and trek performance across districts, seasons, and difficulty levels.

## Dashboard Overview

![Main Dashboard](screenshots/01_main_dashboard.png)

**Key metrics tracked:**
- **661** total bookings analyzed per filter view, **₹3.0M** total revenue, **4.4** average rating
- Booking trend by month (seasonal dip from October peak to February low)
- Revenue by district, group size, and top 5 treks by revenue
- Bookings by season (Winter leads at 3.5K, followed by Monsoon and Summer)
- Bookings by difficulty (Medium, Easy, Hard split)
- Trek type distribution (Fort treks dominate at 5.8K bookings)
- Customer demographics by age group and gender

## Trek Details Table

![Trek Details](screenshots/02_trek_details_table.png)

A drill-down table page listing every trek with district, difficulty, trek type, duration, total bookings, average revenue, and average rating — with conditional formatting (data bars and star ratings) for quick visual scanning.

## Features

- **Data modeling:** Relational data model with defined relationships across bookings, treks, and customer tables
- **DAX measures:** Custom measures for revenue, average rating, and booking counts across multiple dimensions
- **Interactivity:** Slicers for District, Difficulty, Season, and Year; a "Reset Filters" button; and page navigation between the dashboard and detail table
- **Conditional formatting:** Data bars and icon sets on the trek details table for at-a-glance performance comparison
- **Visual variety:** KPI cards, line chart, ribbon chart, donut chart, funnel chart, pie chart, clustered bar/column charts

## Tech Stack

- **Power BI Desktop** — data modeling, DAX, report design
- **Python** — synthetic dataset generation (~8,500 rows)

## Files

| File | Description |
|---|---|
| `MahaTrails_Dashboard.pbix` | Full Power BI project file (open in Power BI Desktop) |
| `screenshots/` | Dashboard preview images |

## Author

**Adil Shaikh** — [GitHub](https://github.com/Adil-b0t)
