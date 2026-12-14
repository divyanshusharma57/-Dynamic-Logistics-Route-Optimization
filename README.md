
# 🚚 Dynamic Logistics & Smart Route Optimization Analysis

### 📊 Turning logistics data into operational insights with Python

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557C?style=for-the-badge)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Charts-4C72B0?style=for-the-badge)](https://seaborn.pydata.org/)

**A Python data analytics project exploring traffic conditions, route
performance, delivery outcomes, and logistics operating costs.**
:::📌 Project Overview
Dynamic logistics operations are affected by changing traffic
conditions, route distances, disruptions, fuel consumption, and delivery
requirements. These factors can influence travel time, operational cost,
and whether a delivery reaches its time window.

This project uses Python to explore a logistics dataset and identify
patterns in operational performance. It combines data inspection,
grouping, descriptive statistics, correlation analysis, and
visualizations to make the data easier to understand.
Project focus: Understand which traffic and operational factors
are associated with higher logistics costs and missed delivery time
windows.

🎯 Project Objectives
- Understand the structure and quality of the logistics dataset.
- Compare traffic scenarios using average travel time, vehicle speed,
  and operational cost.
- Analyze cost and travel-time patterns across customer types.
- Identify districts and traffic scenarios with higher missed
  time-window rates.
- Explore relationships between operating cost and factors such as
  distance, fuel consumption, and disruption severity.
- Present findings through clear charts and statistical summaries.
🗂️ Dataset at a Glance
The analysis was developed using a logistics dataset with 100,000
records and 22 columns.

The Python script reads a CSV file named:

Dynamic_Logistics_Dataset.csv
Important fields used in the analysis
  Column                              Description
  scenario_id                       Identifier for a logistics scenario

  step_id                           Operational step identifier

  current_node_id                   Current route node

  next_node_id                      Next route node

  next_node_district                District of the next node

  traffic_scenario_type             Traffic or disruption scenario

  next_node_type                    Customer category

  package_demand_kg                 Package demand in kilograms

  step_operational_cost_cny         Operational cost in CNY

  dynamic_travel_time_min           Dynamic travel time in minutes

  dynamic_speed_kmh                 Dynamic vehicle speed in km/h

  base_distance_km                  Base route distance in kilometres

  disruption_severity_score         Disruption severity measure

  fuel_consumption_rate_lph         Fuel consumption rate in litres per
hour

  service_duration_min              Service duration in minutes
routing_outcome_target            Recorded routing outcome category
The table highlights the fields referenced in the analysis; it is not
intended to reproduce all 22 dataset columns.
🧰 Technology Stack
  Tool / Library   How it is used
  Python       Main programming language
Pandas       Data loading, inspection, grouping, and analysis
NumPy        Numerical operations
Matplotlib   Plot creation and formatting
Seaborn      Statistical data visualization
🔍 Analysis Performed
The script contains a sequence of exploratory analyses and
visualizations, including:
1. 📦 Dataset Exploration
- Dataset dimensions and preview
- Data types and descriptive statistics
- Unique district count and category distributions
- Traffic scenario, customer type, and routing outcome counts
2. 🚦 Traffic Scenario Analysis
- Number of records by traffic scenario
- Average operational cost by traffic scenario
- Average vehicle speed by traffic scenario
- Average travel time by traffic scenario
- Disruption severity across traffic scenarios
- Average fuel consumption by traffic scenario
3. 👥 Customer Type Analysis
- Package demand distribution by customer type
- Average operational cost by customer type
- Total operational cost contribution by customer type
- Average travel time by customer type
- Routing outcome distribution by customer type
4. 💰 Operational Cost Analysis
- Package demand versus operational cost
- Route distance versus operational cost
- Fuel consumption versus operational cost
- Disruption severity versus operational cost
- Service duration versus operational cost
- Correlation heatmap of operational cost factors
- Average operational cost across districts
5. ⏱️ Delivery Performance Analysis
- Missed time-window rate by district
- Missed time-window rate by traffic scenario
- Average travel time by traffic scenario
- Factors associated with missed time-window violations
📊 Key Findings
The following are selected results from the analysis of the dataset:
  Metric / Comparison                                             Finding
  Total dataset records                                           100,000

  Average operational cost                                      44.25 CNY

  Average dynamic travel time                               20.78 minutes

  Average cost in normal                                        32.58 CNY
elevated-flow conditions       

  Average cost during expressway                                72.29 CNY
accident disruption            

  Average travel time in normal                             13.41 minutes
elevated-flow conditions       
Average travel time during                                33.55 minutes
expressway accident disruption
🔗 Correlation with Operational Cost
Selected correlation values calculated in the analysis:

  Factor                    Correlation with operational cost
  Dynamic travel time                                   0.966
Base distance                                         0.813
Disruption severity                                   0.520
Fuel consumption rate                                 0.457
Service duration                                      0.004
Package demand                                        0.003

Interpretation: In this dataset, dynamic travel time and base
distance have the strongest positive associations with operational cost
among the listed variables. Correlation shows association; it does not
establish that one factor causes another.
📈 Visualizations
The Python analysis creates charts such as:
- Count plots for traffic scenarios, customer types, and routing
  outcomes
- Bar and horizontal bar charts for cost, speed, travel time, and
  district comparisons
- Box plots for disruption severity
- Violin plots for package demand distribution
- Pie chart for customer-type cost contribution
- Heatmaps for travel time and correlation analysis
- Scatter plots for relationships between operational factors
📁 Repository Structure
Dynamic-Logistics-Route-Optimization/
│
├── Dynamic Logistics & Smart Route Optimization Analysis.py
├── Dynamic_Logistics_Dataset.csv
├── requirements.txt
├── README.md
│
├── Project_Images/
│   └── charts-and-dashboard-screenshots
│
└── SQL/
    └── sql-analysis-queries
The folders shown above are a suggested structure. Add them as those
project components are created. Do not upload the dataset unless its
licence and sharing terms allow redistribution.
⚙️ Installation & Setup
Step 1: Install Python
Install Python 3 from the official website:

https://www.python.org/downloads/
Step 2: Clone the repository
git clone https://github.com/YOUR-USERNAME/Dynamic-Logistics-Route-Optimization.git
Replace YOUR-USERNAME with your GitHub username.
Step 3: Open the project folder
cd Dynamic-Logistics-Route-Optimization
Step 4: Install dependencies
pip install -r requirements.txt
Step 5: Add the dataset
Place Dynamic_Logistics_Dataset.csv in the same folder as the Python
script.

The script currently expects this local file name. If you store the
dataset elsewhere, update the CSV path in the script.
Step 6: Run the analysis
python "Dynamic Logistics & Smart Route Optimization Analysis.py"
📦 Requirements
The project uses these Python libraries:
pandas
numpy
matplotlib
seaborn
They are listed in [requirements.txt](requirements.txt).
⚠️ Notes & Limitations
- The CSV dataset is required to run the analysis but may need to be
  downloaded separately.
- Check the dataset's Kaggle licence and terms before sharing or
  redistributing it.
- Results describe the supplied dataset and may not represent every
  real-world logistics network.
- Correlation results should be interpreted as associations, not proof
  of causation.
- The script uses a local CSV filename; the dataset must be placed in
  the expected location or the path must be changed.
🚀 Future Improvements
Planned extensions for this project:
- SQL: Store the dataset in MySQL and perform structured queries.
- Excel: Build an interactive dashboard with KPIs, charts, and
  slicers.
- Power BI: Develop an interactive business intelligence
  dashboard.
- Python: Improve the analysis with reusable functions and
  additional statistical methods.
- Documentation: Add screenshots of important charts and dashboard
  pages.
  ## 📊 Excel Dashboard Preview

![Logistics Dashboard](Logistics_Dashboard.png)
👨‍💻 Author
Divyanshu Sharma

Data Analytics Project | Dynamic Logistics & Smart Route Optimization
::: {align="center"}
### ⭐ If you find this project useful, consider giving the repository a star!

**Thanks for visiting this project!**
:::
