# Personalized Diet Analytics Dashboard

A comprehensive Python-based analytics dashboard for personalized diet recommendations with interactive visualizations and data-driven insights.

## Overview

This modern Python Dash application provides sophisticated analytics for personalized diet recommendations with:

- **9 specialized analysis tabs** with professional healthcare design
- **20+ interactive visualizations** using Plotly and Dash with real-time filtering
- **Evidence-based insights** with statistical significance testing (p < 0.01 for BMI correlations)
- **Advanced filtering system** with horizontal filter bar for dynamic data exploration
- **Professional color scheme** designed for healthcare applications
- **Real-time analytics** with 4,355 patient records and 32 health variables

## Quick Start

### Setup and Installation

1. **Create and activate virtual environment:**

   ```bash
   python -m venv venv
   
   # On Windows:
   venv\Scripts\activate
   
   # On macOS/Linux:
   source venv/bin/activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

3. **Start the dashboard:**

   ```bash
   python dashboard_app.py
   ```

4. **Access the dashboard:**
   - Open your browser to `http://localhost:8052`
   - Use the horizontal filter bar to explore different patient subsets
   - Navigate through the 9 specialized analysis tabs

## Features

### 📊 Dashboard Tabs

1. **Executive Summary** - Key insights with professional statistics cards and clinical implications
2. **Population Overview** - 4-panel comprehensive demographic analysis (pie charts, bar charts)
3. **Age Demographics** - Line chart analysis of diet recommendations across age groups
4. **BMI Analysis** - Interactive heatmap showing diet recommendations by BMI category
5. **Health Metrics** - 4-panel box plots (BMI, cholesterol, blood sugar, daily steps by diet type)
6. **Chronic Conditions** - Stacked bar chart analysis of diet recommendations by disease status
7. **Diet Recommendations** - Enhanced analysis with summary cards, pie chart, and bar chart
8. **Statistical Analysis** - Chi-square tests, correlation matrices, significance testing
9. **Data Export** - Download filtered datasets with comprehensive metadata

### 🎛️ Advanced Filtering System

**Horizontal Filter Bar with Real-time Updates:**

**Dropdown Filters:**
- 🔍 **Patient ID Search** - Exact match (P00001) or partial search (P001, 123)
- 👥 **Gender Filter** - Male/Female/Other selection
- 🍽️ **Diet Plan Filter** - Filter by meal plan recommendations  
- 💓 **Health Condition Filter** - Filter by chronic diseases
- 🔄 **Reset Button** - Clear all filters instantly

**Range Sliders:**
- 🎂 **Age Range** - Adjust age demographics (18-79 years)
- ⚖️ **BMI Range** - Filter by body mass index (12-53)
- 🏃 **Exercise Frequency** - Filter by activity level (0-7 days/week)

### 📊 Visualizations

**Population Overview:**
- Chronic Disease Distribution (Pie Chart)
- BMI Category Distribution (Bar Chart) 
- Age Group Distribution (Bar Chart)
- Diet Recommendation Distribution (Pie Chart)

**Health Metrics Analysis:**
- BMI Distribution by Diet Type
- Cholesterol Levels by Diet Type
- Blood Sugar Levels by Diet Type
- Daily Steps by Diet Type

**Interactive Scatter Plots:**
- Age vs BMI by Chronic Disease Status
- Exercise Frequency vs BMI by Diet Recommendation
- Cholesterol vs Blood Sugar by BMI Category
- Daily Steps vs Sleep Hours by Age Group

### 🔄 Real-time Interactivity

- **Dynamic Filtering**: All charts update instantly when filters change
- **Smart Data Handling**: Graceful handling of empty filter results
- **Export Functionality**: Download filtered datasets as CSV
- **Professional Styling**: Consistent healthcare-appropriate design
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Performance Optimized**: Handles 4,355 patient records smoothly

## System Requirements

### Minimum Requirements

- **Python 3.7+**
- **2GB RAM** minimum
- **500MB disk space** for packages and data

### Required Python Packages

**Core Analytics:**
- `pandas>=2.0.0` - Data manipulation and analysis
- `numpy>=1.24.0` - Numerical computing
- `scipy>=1.11.0` - Statistical analysis
- `scikit-learn>=1.3.0` - Machine learning utilities

**Visualization & Dashboard:**
- `plotly>=5.15.0` - Interactive charts and graphs
- `dash>=2.11.0` - Web application framework
- `dash-bootstrap-components>=1.4.0` - UI components

## Data Overview

The dashboard analyzes a comprehensive dataset of **4,355 patient records** with 32 variables:

- **Demographics**: Age, Gender, BMI Categories, Height, Weight
- **Health Metrics**: Blood Pressure, Cholesterol, Blood Sugar Levels
- **Lifestyle Factors**: Exercise Frequency, Sleep Hours, Dietary Habits
- **Medical Conditions**: Chronic Diseases, Genetic Risk Factors, Allergies
- **Nutrition Data**: Caloric Intake, Macronutrient Distribution, Meal Plans

## Key Findings

- **BMI is the strongest predictor** of diet recommendations (p < 0.01)
- **Balanced distribution** across four major diet types (23.8-26.1% each)
- **Lifestyle factors** show significant correlations with dietary preferences
- **Chronic conditions** have limited direct influence, suggesting broader health focus

## Project Structure

```
├── dashboard_app.py           # Main Python Dash application
├── requirements.txt           # Python dependencies
├── README.md                  # This file
├── data/                      # Cleaned/processed datasets (ready for analysis)
│   ├── processed_diet_data.csv         # Main cleaned dataset (4,355 records)
│   └── disease_diet_contingency.csv    # Processed contingency table
├── datacleaning/              # Data cleaning process documentation
│   └── datacleaning.ipynb     # Jupyter notebook with detailed cleaning steps
├── original/                  # Raw, uncleaned datasets
│   └── Personalized_Diet_Recommendations.csv  # Original raw data
└── venv/                      # Virtual environment (created after setup)
```

## Data Workflow

This project follows a clear data processing pipeline:

1. **Raw Data** (`original/`) - Contains the original, uncleaned dataset
2. **Data Cleaning** (`datacleaning/`) - Jupyter notebook documenting all cleaning steps and processes
3. **Processed Data** (`data/`) - Clean, analysis-ready datasets used by the dashboard
4. **Dashboard** (`dashboard_app.py`) - Visualizes and analyzes the cleaned data

## Design & Color Scheme

### 🎨 Professional Healthcare Color Palette

The dashboard features a carefully designed, healthcare-appropriate color scheme:

- **Professional Blue** (#2E86AB) - Primary headers and navigation
- **Deep Rose** (#A23B72) - Secondary accents and highlights  
- **Warm Orange** (#F18F01) - Energy and nutrition focus
- **Medical Green** (#38A169) - Positive health indicators
- **Trust Blue** (#3182CE) - Information and data elements
- **Clean White** (#FFFFFF) - Pure backgrounds for clarity
- **Charcoal Gray** (#2D3748) - Professional text and contrast

This palette provides excellent contrast, accessibility, and visual appeal while maintaining a trustworthy healthcare aesthetic.

### 🎨 Enhanced Header Design

- **Gradient Background**: Professional blue to deep rose gradient
- **White Text**: High contrast white text with subtle shadow for readability
- **Professional Typography**: Playfair Display serif font for elegance
- **Enhanced Visibility**: Text shadow ensures readability across all devices

## Analytics Capabilities

- **Statistical Analysis**: Chi-square tests, correlations, p-values
- **Demographic Analysis**: Age, gender, BMI distributions
- **Health Metrics**: Blood pressure, cholesterol, blood sugar analysis
- **Diet Recommendations**: Evidence-based meal plan analysis
- **Interactive Filtering**: Real-time data exploration
- **Export Functions**: CSV download of filtered datasets

## Troubleshooting

### Common Issues

1. **Port Already in Use**

   ```bash
   # On Windows, find process using port 8052:
   netstat -ano | findstr :8052
   
   # On macOS/Linux:
   lsof -i :8052
   ```

2. **Missing Dependencies**

   ```bash
   # Reinstall requirements
   pip install -r requirements.txt
   ```

3. **Virtual Environment Issues**

   ```bash
   # Recreate virtual environment
   # On Windows:
   rmdir /s venv
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   
   # On macOS/Linux:
   rm -rf venv
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

4. **Data Loading Issues**

   - Verify `data/processed_diet_data.csv` exists
   - Check file has 4,355 records
   - Ensure CSV is not corrupted or locked by another program

### Getting Help

- **Check Console**: Browser developer tools show any JavaScript errors
- **Verify Data**: Dashboard shows "Data loaded: 4355 records" in terminal
- **Test Filters**: Try Patient ID search with "P00001" to verify functionality
- **Network Issues**: Ensure firewall allows access to port 8052

## Development

### Adding New Features

1. **New Analysis Tab**: Add function in `dashboard_app.py` following the `create_*_filtered()` pattern
2. **Update Navigation**: Add new tab to the `dcc.Tabs` component in the layout
3. **Update Callback**: Add new tab handling in the `render_tab_content()` callback
4. **Data Processing**: Extend analysis using the existing 32 variables in the dataset

### Filter Examples

- **Single Patient**: `P00001`
- **Patient Group**: `P001` (gets ~93 patients)
- **Number Pattern**: `123` (finds all IDs with 123)
- **Age Range**: Slide to 25-45 years
- **BMI Range**: Slide to 18.5-25 (normal weight)

## Project Status

### ✅ Production Ready

- **Fully Functional**: All features tested and working
- **Complete Documentation**: Setup, usage, and troubleshooting guides
- **Professional Design**: Healthcare-appropriate color scheme and layout
- **Real Data**: 4,355 patient records with 32 health variables
- **Performance Optimized**: Handles large datasets smoothly

### 🎯 Key Features

- ✅ **4,355 real patient records** with 32 health variables
- ✅ **Real-time filtering** with horizontal filter bar
- ✅ **Professional healthcare design** with appropriate colors
- ✅ **Statistical validation** with p-values and correlations
- ✅ **Export functionality** for filtered datasets
- ✅ **Responsive design** for all devices
- ✅ **Pure Python implementation** with modern libraries

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## License

This project is open source and provided as-is for educational and research purposes.

---

**🏥 Ready for healthcare analytics? Start exploring at http://localhost:8052**
