# Hotel-Booking-Analysis
An end-to-end hotel booking analysis using Excel and Power BI to investigate cancellation patterns, booking behavior, revenue performance, and operational trends, delivering actionable insights to support better business decisions.
# Hotel Booking Performance & Customer Behavior Analysis

## Project Overview

This project is an analysis of hotel booking data using Excel, Power Query, and Power BI.

I worked with the Hotel Booking Demand dataset, which contains booking information for two types of hotels: City Hotel and Resort Hotel.

My main goal was to understand booking patterns, explore customer behavior, investigate cancellation trends, and identify insights that could help hotels make better business decisions.

Rather than just building charts, I wanted to understand the business questions behind the data and present the findings in an interactive dashboard.

## Tools & Technologies

- **Microsoft Excel:** Initial data exploration and preparation.
- **Power Query:** Data cleaning, transformation, and creating calculated columns.
- **Power BI:** Data analysis, visualization, and interactive dashboard development.

## Data Preparation & Cleaning

The original dataset contained 119,390 records.

During the preparation stage, I:

- Investigated duplicate records and removed exact duplicates.
- Worked on missing values and reviewed how they should be handled.
- Investigated unusual values in columns such as `children`, `babies`, and `adr`.
- Reviewed zero ADR values instead of automatically treating them as errors.
- Checked categorical fields, including market segments and distribution channels.
- Created a `Total Nights` column by combining weekend and weekday stays.
- Created an `Estimated Booking Value` column using ADR multiplied by total nights.

After removing exact duplicate records, the dataset contained **87,396 rows**.

I also kept in mind that not every unusual or missing value is necessarily an error. Some values need to be understood in the context of the business before deciding whether to change or remove them.

## Business Questions

I organized the analysis around five main areas:

### 1. Hotel Performance Overview

- How does booking demand change throughout the year?
- Which market segments generate the most bookings?
- Which distribution channels are most popular?

### 2. Cancellation Insights

- How do cancellation rates differ between City Hotel and Resort Hotel?
- Which customer types have higher cancellation rates?
- How does deposit type relate to cancellations?
- Is there a relationship between lead time and cancellation behavior?
- How do cancellation patterns change over time?

### 3. Revenue & Pricing Performance

- How does the average daily rate (ADR) change throughout the year?
- How does estimated booking value differ between hotels?
- Which months have higher estimated booking values?
- How much estimated booking value is associated with canceled bookings?

### 4. Guest & Customer Insights

- Which customer types make the most bookings?
- Which countries generate the most bookings?
- What percentage of bookings come from returning guests?
- Is there a relationship between special requests and cancellation behavior?

### 5. Hotel Operations & Rooms

- How long do guests typically stay?
- How many booking changes are made?
- How many bookings require parking spaces?
- Are there differences between reserved and assigned room types?
- How long do bookings remain on the waiting list?

## Key Findings

Some of the main findings from my analysis include:

**1. Cancellation Rates**

- City Hotel cancellation rate: **30.04%**
- Resort Hotel cancellation rate: **23.48%**
- Overall cancellation rate: **27.49%**

City Hotel had a higher cancellation rate than Resort Hotel.

**2. Booking Demand**

August was the busiest month in terms of bookings, followed by July. This suggests a seasonal pattern in hotel demand.

**3. Average Daily Rate (ADR)**

August recorded the highest average daily rate at approximately **150.88**, followed by July at **135.54**.

January had one of the lowest monthly averages, at approximately **70.05**.

**4. Deposit Type**

My initial analysis showed that bookings without a deposit were more likely to be canceled. This is an observed relationship in the dataset, not proof that deposit type causes cancellations.

**5. Guest Behavior**

Transient customers represented the largest customer type in the dataset.

These findings helped me explore the relationship between booking demand, pricing, customer behavior, and cancellations.

## Dashboard

I developed a five-page interactive Power BI dashboard to present the analysis.

### Page 1 — Hotel Performance Overview

Focuses on overall booking demand, monthly booking trends, market segments, and distribution channels.

### Page 2 — Cancellation Insights

Explores cancellation rates and patterns across hotels, customer types, deposit types, and booking lead times.

### Page 3 — Revenue & Pricing Performance

Examines average daily rates and estimated booking values across hotels and months.

### Page 4 — Guest & Customer Insights

Looks at customer types, countries, returning guests, and special requests.

### Page 5 — Hotel Operations & Rooms

Explores length of stay, booking changes, parking requirements, room assignments, and waiting-list duration.

## Important Note About Estimated Booking Value

I calculated estimated booking value using:

`ADR × Total Nights`

This is an estimate based on the daily rate and length of stay. It should not be interpreted as actual collected revenue because the dataset does not provide verified payment and refund information.

## What I Learned

This project helped me practice more than just creating visualizations.

I learned to:

- Approach a dataset by asking business questions first.
- Investigate data quality before starting the analysis.
- Make cleaning decisions based on the meaning of the data.
- Use Power Query to prepare data for analysis.
- Build interactive reports in Power BI.
- Choose visualizations based on the question I want to answer.
- Present findings in a way that is easier for business users to understand.

## Dataset

Hotel Booking Demand dataset by [Jesse Mostipak on Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand).

---

This project is part of my journey toward becoming a Data Analyst. I'm continuing to improve my analytical thinking, technical skills, and ability to turn raw data into useful business insights.
