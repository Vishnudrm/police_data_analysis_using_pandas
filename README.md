# Police Traffic Stop Data Analysis

A comprehensive exploratory data analysis of police traffic stop records, examining patterns related to driver demographics, violation types, and search practices.

## Overview

This project analyzes **65,535 traffic stop records** spanning 7 years to uncover patterns in law enforcement practices. The analysis examines:
- **Gender disparities** in traffic violations and police searches
- **Stop duration** analysis across different violation types
- **Age distribution** patterns for various traffic violations
- **Search conduct frequency** and demographic factors

## Dataset

The dataset (`police_data.csv`) contains **65,535 traffic stop records** collected over **6 years (2006-2012)** with **15 attributes**:

### Key Statistics
- **Time Period**: January 2006 - September 2012
- **Gender**: 45,164 Male (69%), 16,310 Female (25%)
- **Race**: White 70% | Black 13% | Hispanic 8.5% | Asian 2.5%
- **Mean Driver Age**: 34.1 years (Median: 31, Range: 15-88)
- **Search Rate**: 3.8% of stops involved searches
- **Arrest Rate**: 3.4% of stops resulted in arrests

| Column | Description |
|--------|-------------|
| `stop_date` | Date of the traffic stop |
| `stop_time` | Time of the traffic stop |
| `driver_gender` | Driver's gender (M/F) |
| `driver_age` | Driver's calculated age |
| `driver_race` | Driver's race/ethnicity |
| `violation` | Type of traffic violation |
| `violation_raw` | Raw violation description |
| `search_conducted` | Whether a search was conducted |
| `search_type` | Type of search (if conducted) |
| `stop_outcome` | Citation, Arrest, or other |
| `is_arrested` | Whether driver was arrested |
| `stop_duration` | Duration of the stop |
| `drugs_related_stop` | Whether stop involved drug-related charges |

## Key Analyses

### Violation Breakdown
- **Speeding**: 37,204 stops (57%)
- **Moving Violations**: 11,926 stops (18%)
- **Equipment Issues**: 6,516 stops (10%)
- **Other**: 3,583 stops (5%)
- **Registration/Plates**: 2,243 stops (3%)
- **Seat Belt**: 3 stops (<0.1%)

### 1. Gender & Speeding Violations
Analyzes the frequency of speeding violations across driver genders to identify potential disparities.

### 2. Gender & Search Frequency
Investigates whether gender influences the likelihood of a search being conducted during a stop.

### 3. Stop Duration Analysis
Converts categorical stop duration data to numerical values for statistical analysis:
- **0-15 Min**: 7.5 minutes
- **16-30 Min**: 24 minutes  
- **30+ Min**: 45 minutes

### 4. Age Distribution by Violation Type
Provides statistical summaries (mean, median, std. dev.) of driver ages for each violation category.

## Technologies Used

- **Python 3.12** - Core programming language
- **Pandas** - Data manipulation and analysis
- **Jupyter Notebook** - Interactive data exploration and visualization
- **NumPy** - Numerical computing (dependency of Pandas)

## Installation

### Requirements
- Python 3.12+
- Virtual environment (recommended)

### Setup

1. **Clone or download the repository**
   ```bash
   cd police_data
   ```

2. **Create and activate virtual environment**
   ```bash
   # Create virtual environment
   python3 -m venv myenv
   
   # Activate virtual environment
   source myenv/bin/activate  # On Windows: myenv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter Notebook**
   ```bash
   jupyter notebook
   ```
   Then open `police_analysis.ipynb` in your browser.

## Usage

1. Ensure your virtual environment is activated
2. Launch Jupyter Notebook (see Installation section)
3. Run cells sequentially or use "Run All" to execute the entire analysis
4. Modify queries and visualizations as needed for custom analysis

## Project Structure

```
police_data/
├── police_analysis.ipynb    # Main analysis notebook
├── police_data.csv          # Traffic stop dataset
├── requirements.txt         # Python dependencies
├── .gitignore              # Git ignore rules
├── README.md               # Project documentation
└── myenv/                  # Virtual environment
```

## Data Cleaning

The analysis includes data cleaning steps:
- Removal of columns with all missing values (`country_name`)
- Handling of missing values in various attributes
- Data type conversion for categorical and numerical columns

## Future Enhancements

- [ ] Advanced visualization (matplotlib/seaborn)
- [ ] Statistical hypothesis testing
- [ ] Time-series analysis of traffic stops
- [ ] Demographic bias detection algorithms
- [ ] Interactive dashboards

## License

This project is for educational and analytical purposes.

## Author

Data Analysis Portfolio Project
