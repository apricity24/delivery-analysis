# Delivery Analysis | SQL, Python & Power BI

An end-to-end data analytics project investigating food delivery delays, identifying operational patterns, and translating findings into actionable business recommendations.

## Business Problem

A food delivery platform operating in Noida and Greater Noida is experiencing increasing late-delivery complaints.

The objective is to identify when and where delays occur, understand their relationship with operational factors, and recommend improvements to delivery performance.

## Dataset

A simulated food delivery dataset designed to represent real-world order operations.

| Description | Details |
|---|---:|
| Original orders | 1,525 |
| After duplicate removal | 1,500 |
| Final cleaned orders | 1,487 |
| Original columns | 13 |
| Final columns | 17 |
| Data period | September–October 2026 |

The dataset includes order timestamps, restaurant type, delivery area, distance, weather, rider rating, preparation time, promised delivery time, actual delivery time, order value, and customer rating.

**Late delivery definition:** An order is classified as late when actual delivery time exceeds the promised time by more than 5 minutes.

*Note: This is simulated practice data, not actual company or customer data.*

## Tools & Technologies

- **SQL:** PostgreSQL
- **Programming:** Python, Pandas, NumPy
- **Visualization:** Matplotlib, Seaborn, Power BI
- **Data Preparation:** Microsoft Excel, Power Query
- **Development:** PyCharm, Git, GitHub

## Data Cleaning & Preparation

- Removed 25 duplicate records.
- Standardized inconsistent values across weather, area, and restaurant categories.
- Replaced missing categorical values with `Unknown`.
- Preserved missing numerical values instead of making assumptions.
- Removed 13 records with impossible delivery times.
- Handled invalid distance, rider rating, and order value entries.
- Created derived analytical fields including delivery delay, delivery status, late flag, and order hour.

**Final dataset: 1,487 orders and 17 columns.**

## Key Business Insights

### 1. Overall Delivery Performance
- 517 out of 1,487 orders were late.
- Overall late-delivery rate: **34.8%**.

### 2. Rush-Hour Impact
- Rush hours account for approximately 53% of all orders but 90% of late orders.
- Rush-hour late-delivery rate: **59.2%**.
- Normal-hour late-delivery rate: **7.4%**.

Rush hours are defined as 1 PM–2:59 PM and 8 PM–10:59 PM.

### 3. Weather Impact

| Weather | Late-delivery rate |
|---|---:|
| Rain | 56.2% |
| Fog | 42.5% |
| Clear | 25.7% |

Rain combined with rush-hour demand recorded an 85.0% late-delivery rate.

### 4. Location-Based Performance

| Delivery Area | Late-delivery rate |
|---|---:|
| Gaur City | 49.4% |
| Sector 62 | 49.2% |

These locations emerge as potential operational hotspots requiring further investigation.

### 5. Distance vs Delivery Delay
- Correlation between delivery distance and delay: approximately **-0.04**.
- Distance showed almost no linear association with delivery delay in this dataset.

### 6. Promised vs Actual Delivery Time

| Order period | Average promised time | Average delivery time |
|---|---:|---:|
| Rush hours | 36.2 min | 43.0 min |
| Normal hours | 36.3 min | 35.5 min |

The findings highlight a substantial gap between promised and actual delivery times during peak demand.

## Business Recommendations

1. **Dynamic Delivery Estimates:** Evaluate adjusting promised delivery windows during peak hours. A 7-minute adjustment changes the number of orders classified as late from 517 to 91 in this dataset. Actual delivery times remain unchanged, so this is an ETA-classification scenario, not an improvement in delivery speed. It requires customer-impact testing.
2. **Weather-Aware Planning:** Incorporate adverse weather conditions into delivery-time estimates and operational planning.
3. **Location-Based Optimization:** Investigate rider availability and operational capacity in Gaur City and Sector 62.
4. **Rider Performance Support:** Investigate rider-level performance patterns and identify opportunities for operational support.
5. **KPI Monitoring:** Track late-delivery percentage, average delay, and rush-hour late-delivery percentage through regular reporting.

## Project Structure

```text
delivery-analysis/
│
├── data/
│   ├── raw/
│   └── clean/
│
├── excel/
│   └── late_delivery_inspect.xlsx
│
├── sql/
│   ├── 01_create_table.sql
│   └── 02_analysis_queries.sql
│
├── python/
│   ├── 01_analysis.py
│   └── 02_charts.py
│
├── charts/
│   ├── 01_late_by_hour.png
│   ├── 02_late_by_area.png
│   ├── 03_weather_vs_rush.png
│   ├── 04_distance_vs_delay.png
│   └── 05_promised_vs_actual.png
│
├── dashboards/
│   └── dashboard.png
│
├── README.md
├── requirements.txt
└── .gitignore
```

## Data Visualizations

### 1. Late Deliveries by Hour
![Late deliveries by hour](charts/01_late_by_hour.png)

### 2. Late Deliveries by Area
![Late deliveries by area](charts/02_late_by_area.png)

### 3. Weather vs Rush-Hour Impact
![Weather versus rush-hour impact](charts/03_weather_vs_rush.png)

### 4. Distance vs Delivery Delay
![Distance versus delivery delay](charts/04_distance_vs_delay.png)

### 5. Promised vs Actual Delivery Time
![Promised versus actual delivery time](charts/05_promised_vs_actual.png)

## Power BI Dashboard

![Power BI delivery analytics dashboard](dashboards/dashboard.png)

The repository includes a dashboard image preview. The editable Power BI report file is not currently included.

## Limitations

- The dataset is simulated and intended for portfolio and analytical practice.
- The analysis identifies patterns and associations, not proven causes of delivery delays.
- Additional information on traffic, restaurant preparation, rider availability, and dispatch operations would be needed for root-cause analysis.
- Recommendations should be validated against real operational data before implementation.

## How to Run

1. Clone the repository.
2. Install the required Python dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

3. Run the data analysis script:

   ```bash
   python python/01_analysis.py
   ```

4. Generate all five visualizations:

   ```bash
   python python/02_charts.py
   ```

   The generated charts are saved in the `charts/` directory.

5. Create the PostgreSQL table using `sql/01_create_table.sql` and import the cleaned dataset.
6. Execute the analytical queries in `sql/02_analysis_queries.sql`.
7. View the Power BI dashboard preview in `dashboards/`.

## Author

**Shreeta Mishra**

[LinkedIn](https://www.linkedin.com/in/shreetamishra/)
