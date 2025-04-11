![Screenshot 2025-04-11 194016](https://github.com/user-attachments/assets/1f9431d0-aae5-4345-a155-439558ffe6a4)🔋 Power BI Project: Electric Car Analysis Dashboard
🎯 Project Objective:
To create a data-driven dashboard using Power BI that analyzes and visualizes trends, usage, and performance of electric vehicles (EVs). This project helps stakeholders understand the growth, challenges, and potential opportunities in the electric vehicle industry through interactive and insightful visuals.

📂 Data Source:
Dataset: Electric_Car_Data.csv (or similar)

Source: Kaggle / Government Open Data Portals / EV Manufacturer APIs

Key Attributes:

Car Make & Model

Battery Capacity (kWh)

Range (km or miles)

Efficiency (km/kWh or Wh/km)

Price

Charging Time

Type of Charging (AC/DC)

Country of Origin

Sales Volume (year-wise)

🛠 Tools & Technologies Used:
Power BI Desktop – for building the dashboard and performing DAX calculations.

Power Query Editor – for data cleaning and transformation.

DAX (Data Analysis Expressions) – for creating measures and KPIs.

Excel/CSV – data storage format.

Custom visuals – for KPI cards, slicers, donut charts, and maps.

🧹 Data Cleaning & Transformation:
Handled missing values in fields like Range, Charging Time, and Battery Capacity.

Converted battery capacities and ranges to uniform units (e.g., kWh, km).

Created calculated columns like:

Price per km

Range per kWh

Grouped vehicles into categories like:

Budget, Mid-range, and Premium

Short-range, Moderate, Long-range

📊 Dashboard Visuals and Insights:
🔹 1. Overview KPIs:
Total number of EV models

Average range (km)

Average price

Max and min charging time

🔹 2. Price vs. Range Scatter Plot:
X-axis: Price (in ₹ or $)

Y-axis: Range (km)

Bubbles represent car models

Tooltips show battery capacity, efficiency, and charging type

🔹 3. Range Distribution by Car Make:
Bar chart showing how major manufacturers compare in average range

🔹 4. Battery Efficiency Donut Chart:
Categorized into:

Excellent (≥7 km/kWh)

Good (5-7 km/kWh)

Average (3-5 km/kWh)

Poor (<3 km/kWh)

🔹 5. Interactive Filters (Slicers):
Car Make

Year

Price Range

Battery Type

Country

🔹 6. Charging Time Heatmap:
Shows distribution of EVs based on fast/slow charging capabilities

🔹 7. Global Availability Map:
Highlights countries where top EVs are sold

Sales volume shown via color gradient or data labels

🔍 Key Insights Derived:
Premium EVs typically offer better range but are not always efficient.

Fast-charging vehicles are mostly in the mid to high-end segment.

Chinese and European brands dominate in battery efficiency.

Price doesn't always correlate linearly with performance.

💡 Value Delivered:
Helps consumers choose EVs based on real value metrics like cost/km.

Assists manufacturers in benchmarking against competitors.

Allows policymakers to analyze market trends and promote EV adoption through subsidies.

🏁 Future Scope:
Integrate real-time charging station data via APIs!           photo:[Screenshot 2025-04-11 194016](https://github.com/user-attachments/assets/b73827ab-affb-4d66-8dff-e2832d2cbb0a)


Add user sentiment analysis from reviews

Predictive analysis for future EV sales trends

Compare EV vs. ICE (Internal Combustion Engine) vehicles
