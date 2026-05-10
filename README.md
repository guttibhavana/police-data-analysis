# police-data-analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on a police dataset using Python and Pandas.

The analysis focuses on:
- Data cleaning
- Handling missing values
- Gender-based analysis
- Traffic stop analysis
- Statistical analysis
- Understanding driver behavior patterns

---

## Technologies Used
- Python
- Pandas

---

## Dataset Information
The dataset contains police stop records including:
- Driver gender
- Driver age
- Violation type
- Search conducted
- Stop duration
- Other traffic stop related information

---

## Objectives
- Analyze police traffic stop records
- Practice data cleaning techniques
- Perform statistical analysis
- Compare violation patterns
- Explore gender-based trends in traffic stops

---

## Features Implemented

### 1. Data Exploration
- Display dataset records
- Analyze dataset structure
- Check missing values

```python
data.head()
data.isnull().sum()
```

---

### 2. Data Cleaning
Removed the column containing missing values.

```python
data.drop(columns='country_name', inplace=True)
```

---

### 3. Speeding Violation Analysis
Analyzed whether men or women were stopped more often for speeding violations.

```python
data[data['violation'] == 'Speeding'].driver_gender.value_counts()
```

---

### 4. Search Conducted Analysis
Checked whether gender affects who gets searched during traffic stops.

```python
data.groupby('driver_gender').search_conducted.sum()
```

---

### 5. Stop Duration Analysis
Converted categorical stop durations into numerical values and calculated the average stop duration.

```python
data['stop_duration'] = data['stop_duration'].map({
    '0-15 Min': 7.5,
    '16-30 Min': 24,
    '30+ Min': 45
})

data['stop_duration'].mean()
```

---

### 6. Age Distribution Analysis
Compared age distributions for different types of violations.

```python
data.groupby('violation').driver_age.describe()
```

---

## Key Learning Outcomes
Through this project, I learned:
- Data cleaning using Pandas
- Handling missing values
- GroupBy operations
- Statistical analysis techniques
- Data transformation methods
- Exploratory data analysis concepts

---

## Future Improvements
- Add data visualizations using Matplotlib and Seaborn
- Build interactive dashboards
- Perform deeper statistical analysis
- Add correlation analysis
- Create visual reports and charts

---

## Requirements

Install dependencies using:

```bash
pip install pandas
```

---

## How to Run

```bash
python police_analysis.py
```

---

## Conclusion
This project demonstrates the use of Python and Pandas for performing exploratory data analysis on police traffic stop datasets. The analysis includes data cleaning, statistical operations, grouping, and pattern analysis to better understand traffic stop behaviors and trends.

---

## Author
Gutti Bhavana
