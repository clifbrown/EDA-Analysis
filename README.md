# Maji Ndogo Agricultural Data Analysis - Part 2: EDA and Data Validation

## Project Overview

This project is part of the **Maji Ndogo Integrated Project**, focusing on **Exploratory Data Analysis (EDA)** and **Data Validation** of agricultural datasets from the Maji Ndogo region. The analysis aims to uncover patterns, relationships, and insights about crop yields, soil conditions, weather patterns, and other agricultural variables.

### Key Objectives

1. **Exploratory Data Analysis**: Understand the distribution and relationships between variables in the agricultural dataset
2. **Data Validation**: Compare farm measurements with independent weather station data to ensure data accuracy
3. **Pattern Discovery**: Identify which factors most influence crop yields across different crop types
4. **Data Quality Assessment**: Validate the reliability of collected agricultural data

## Project Structure

```
alx vscode/
├── README.md
├── requirements.txt
├── .gitignore
├── Integrated_Project_P2_EDA_and_data_validation_notebook.ipynb
└── Maji_Ndogo_farm_survey_small.db
```

## Data Sources

The project uses three main data sources:

1. **Agricultural Database** (`Maji_Ndogo_farm_survey_small.db`)
   - Geographic features (elevation, latitude, longitude, location, slope)
   - Weather features (rainfall, temperature)
   - Soil and crop features (fertility, soil type, pH)
   - Farm management features (pollution level, plot size, crop type, yield)

2. **Weather Station Data** (Remote CSV)
   - Real-time IoT sensor measurements from 5 weather stations
   - Temperature, rainfall, and air quality (pollution) data
   - Raw message format requiring regex extraction

3. **Field-to-Weather Station Mapping** (Remote CSV)
   - Links each agricultural field to the nearest weather station
   - Used for data validation and comparison

## Setup Instructions

### Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab
- SQLite3 (included with Python)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd "alx vscode"
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter**
   ```bash
   jupyter notebook
   ```

5. **Open the notebook**
   - Navigate to `Integrated_Project_P2_EDA_and_data_validation_notebook.ipynb`

## Notebook Sections

### 1. Data Import and Cleaning
- Connects to SQLite database
- Performs data cleaning and standardization
- Removes duplicates and corrects data types
- **Output**: Cleaned DataFrame with 5,654 records and 18 features

### 2. Exploratory Data Analysis (EDA)

#### 2.1 Univariate Analysis
- **Descriptive Statistics**: Mean, median, std dev for all numeric variables
- **Distribution Plots**: KDE plots for 16 numeric columns
- **Key Insights**:
  - Elevation: Mean ~750m, range 0-1400m
  - Rainfall: Bimodal distribution (~400mm and ~1700mm peaks)
  - Slope: Left-skewed distribution with outliers
  - Standard_yield: Approximately normal distribution

#### 2.2 Categorical Analysis by Location
- Rainfall patterns across 5 provinces:
  - Akatsi: ~1585 mm (highest)
  - Sokoto: ~1705 mm
  - Hawassa: ~1326 mm
  - Kilimani: ~791 mm (lowest)
  - Amanzi: ~724 mm
- Crop type distribution by location

#### 2.3 Continuous Relationship Analysis
- **Pairplot**: Visualizes all pairwise relationships colored by crop type
- Shows clustering of crop types in specific feature spaces
- Reveals elevation-temperature linear relationship

#### 2.4 Categorical Relationships
- **Crosstab Analysis**: Crop type vs Location
  - Low-rainfall regions dominated by potatoes, wheat, maize
  - High-rainfall regions dominated by tea, rice, bananas, coffee

#### 2.5 Yield Analysis
- **Correlations with Standard_yield**:
  - Strongest: Annual_yield (r=0.221)
  - Moderate: Min_temperature_C (r=0.144)
  - Weak negative: Pollution_level (r=-0.286), pH (r=-0.197)
  - Negligible: Rainfall (r=0.039), Ave_temps (r=0.007)

#### 2.6 Crop-Specific Analysis
- **Coffee**:
  - Positive correlation with rainfall (higher rain → higher yield)
  - Benefits from higher soil fertility
  - Negatively affected by pollution
  
- **Cassava**:
  - Strongest positive correlation with pH (r=0.593)
  - Prefers less acidic (higher pH) soils

### 3. Data Validation

#### 3.1 Weather Station Data Extraction
- Uses regex patterns to extract measurements from unstructured sensor messages
- Handles multiple message formats:
  - Temperature: "12.82C", "14.53 C."
  - Rainfall: "1917.49mm", "571.21 mm"
  - Pollution: "Index = 0.18"

#### 3.2 Mean Comparison
- Calculates average temperature, rainfall, and pollution per weather station
- Compares weather station means with agricultural field data
- **Results**: 7 out of 15 measurements within 1.5% tolerance
  - Temperature: Strong agreement across all stations
  - Rainfall/Pollution: Some discrepancies (possibly due to microclimates)

#### 3.3 Validation Insights
- The temperature data matches well with weather stations
- Rainfall and pollution measurements show ~50% tolerance threshold
- Suggests either measurement issues or localized weather effects

## Key Visualizations and Outputs

### Distribution Plots
- **Multi-panel KDE plot**: Shows all 16 numeric variables with mean lines
- **Rainfall by Crop Type**: KDE overlay reveals crop-rainfall preferences

### Relationship Plots
- **Pairplot**: 9×9 matrix of all pairwise relationships
- **Violin Plots**: Rainfall distribution across crop types
- **Scatter Plots**: Standard_yield vs pH by crop type
- **Scatter Plot**: Rainfall vs Standard_yield (r=0.039, no relationship)

### Rainfall by Soil Type
- Rocky, Sandy, Loamy: < 1,500 mm rainfall
- Peaty: 1,204-1,587 mm (narrower range)
- Silt, Volcanic: > 1,500 mm rainfall

### Interactive Widget
- **Crop Type Selector**: Choose any crop to see Elevation vs Annual_yield relationship
- Updates dynamically with Plotly visualization

## Key Findings

1. **Crops are regionally optimized**: Crops are planted in locations matching their environmental preferences
2. **Multiple factors affect yield**: No single variable strongly predicts yield; complex interactions exist
3. **Rainfall-yield uncorrelated**: Despite expectations, overall rainfall shows virtually no linear relationship with standard yield (r=0.039)
4. **Soil type matters**: Clear separation of soil types by rainfall preferences
5. **Pollution is detrimental**: Inverse relationship with yield (r=-0.286)
6. **Cassava prefers higher pH**: Strongest crop-specific correlation (r=0.593)
7. **Temperature matters for coffee**: Coffee shows positive yield response to rainfall and soil fertility

## Correlation Strengths

### Strongest Linear Relationships
| Variable Pair | Correlation |
|---------------|-------------|
| Rainfall & Soil_fertility | 0.753 |
| Elevation & Min_temperature_C | ~0.70 |
| Cassava: pH & Standard_yield | 0.593 |

### Variables Least Related to Standard_yield
| Variable | Correlation |
|----------|-------------|
| Ave_temps | 0.007 |
| Rainfall | 0.039 |
| Slope | 0.057 |

## Technologies Used

- **Python 3.x**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib**: Static visualizations
- **Seaborn**: Statistical data visualization
- **Plotly**: Interactive visualizations
- **SQLAlchemy**: Database connectivity
- **Scikit-learn**: Data preprocessing
- **Jupyter Notebook**: Interactive analysis environment

## Dependencies

See `requirements.txt` for complete list. Main packages:
- pandas
- numpy
- matplotlib
- seaborn
- plotly
- sqlalchemy
- ipywidgets
- nbformat

## Usage Tips

1. **Run cells sequentially**: The notebook is designed to be run from top to bottom
2. **Interactive widget**: Use the crop selector to explore Elevation vs Annual_yield relationships
3. **Large plots**: Some visualizations (pairplots) take 30+ seconds to generate
4. **Memory**: On systems with <4GB RAM, the pairplot may require optimization

## Future Enhancements

- Machine learning models to predict yields
- Regional-specific predictive models for each crop
- Temperature optimization analysis
- Soil type improvement recommendations
- Weather pattern forecasting integration
- Interactive dashboard with Plotly Dash

## Notes for MCQ Preparation

The notebook is designed to help answer multiple-choice questions about:
- Data interpretation and visualization
- Correlation analysis and relationships
- Code modification and debugging
- Pattern recognition and inference
- Data quality and validation concepts

## Contact & Attribution

**Project**: Maji Ndogo Agricultural Analysis - Part 2
**Purpose**: Educational - ALX Data Science Program
**Last Updated**: March 2026

## License

This project is part of an educational program. Data is from Maji Ndogo (fictional agricultural dataset for learning purposes).

---

## Getting Help

If you encounter issues:
1. Ensure all packages in `requirements.txt` are installed
2. Check that the database file `Maji_Ndogo_farm_survey_small.db` is in the same directory
3. Verify internet connection (for remote CSV data loading)
4. Clear notebook kernel and restart if outputs are strange

For questions or improvements, please refer to course materials or instructor guidance.
