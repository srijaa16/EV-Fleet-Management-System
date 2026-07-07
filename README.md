EV Fleet Management System

Project Overview

The EV Fleet Management System is a Python-based data analytics project developed to analyze and monitor the performance of an electric vehicle fleet. The project uses a dataset containing 10,000 trip records of 12 unique electric vehicles from 4 manufacturers to generate business insights related to fleet operations, revenue, maintenance, battery health, and driver performance.

Objectives

- Monitor running, garage, and charging vehicles.
- Analyze manufacturer-wise vehicle distribution.
- Generate month-wise revenue for each vehicle.
- Analyze month-wise maintenance cost.
- Identify the driver generating maximum and minimum revenue.
- Detect drivers with the highest overspeed violations.
- Monitor battery level and expected travelling distance.
- Perform correlation analysis between numerical features.

Dataset Information

| Attribute | Details |
|-----------|---------|
| Total Records | 10,000 |
| Unique Vehicles | 12 |
| Manufacturers | Tata, Mahindra, MG, BYD |
| Drivers | 12 |
| Columns | 15 |

Dataset Columns

- Trip_ID
- Vehicle_ID
- Manufacturer
- Model
- Driver_Name
- Trip_DateTime
- Vehicle_Status
- Charging_Status
- Battery_Level_%
- Battery_Capacity_kWh
- Expected_Travel_Distance_km
- Trip_Distance_km
- Revenue_Generated
- Maintenance_Cost
- Speed_kmph

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Google Colab
- GitHub

Data Preprocessing

The following preprocessing steps were performed:

- Loaded the dataset using Pandas.
- Checked dataset dimensions.
- Verified column names.
- Checked missing values.
- Removed duplicate records.
- Converted Trip_DateTime into DateTime format.
- Extracted month information for monthly analysis.

 Analysis Performed

The project answers the following business questions:

- Running Vehicle Count
- Garage Vehicle Count
- Charging Vehicle Count
- List of Running Vehicles
- Manufacturer-wise Vehicle Count
- Month-wise Revenue Generation
- Month-wise Maintenance Cost
- Driver with Maximum Revenue
- Driver with Minimum Revenue
- Driver with Maximum Overspeed Violations
- Battery Level Analysis
- Expected Travelling Distance Analysis
- Correlation Matrix
- Correlation Heatmap

Visualizations

The project includes:

- Manufacturer-wise Revenue Bar Chart
- Correlation Heatmap


How to Run

1. Clone the repository.

```bash
git clone https://github.com/srijaa16/EV-Fleet-Management-System.git
```

2. Install the required libraries.

```bash
pip install pandas numpy matplotlib
```

3. Open the notebook.

```text
EVCarDataset.ipynb
```

4. Run all cells in Google Colab or Jupyter Notebook.

Results

The project successfully provides insights into:

- Fleet utilization
- Vehicle availability
- Revenue generation
- Maintenance analysis
- Driver performance
- Overspeed monitoring
- Battery monitoring
- Expected travel distance
- Correlation among numerical features

License

This project is licensed under the MIT License.

 Author

Srijaa

Artificial Intelligence and Machine Learning Student

GitHub: https://github.com/srijaa16
