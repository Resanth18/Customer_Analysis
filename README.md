# Customer Churn Analysis

## 📊 Project Overview

This project analyzes customer churn patterns using data science techniques to identify key factors that influence customer retention and provide actionable business recommendations.

## 🎯 Objective

- Analyze customer churn patterns in a dataset of 900 customers
- Identify key factors that influence customer retention
- Provide actionable business recommendations to reduce churn
- Create visualizations to communicate insights effectively

## 📁 Files

- `Customer_Churn_Analysis.ipynb` - Main Jupyter notebook with complete analysis
- `customer_churn.csv` - Dataset containing customer information and churn status
- `README.md` - Project documentation

## 🔍 Dataset Information

- **Total Records:** 900 customers
- **Features:** 10 columns (9 predictors + 1 target)
- **Target Variable:** Churn (0 = Retained, 1 = Churned)
- **Churn Rate:** 16.7% (150 churned customers)

### Features:
- **Names** - Customer identifier
- **Age** - Customer age in years
- **Total_Purchase** - Total amount spent by customer
- **Account_Manager** - Binary indicator for dedicated account manager
- **Years** - Number of years as customer (tenure)
- **Num_Sites** - Number of sites/locations associated with customer
- **Onboard_date** - Date when customer was onboarded
- **Location** - Customer's physical address
- **Company** - Company name associated with customer
- **Churn** - Target variable (0=Retained, 1=Churned)

## 📈 Key Findings

1. **Account Manager Impact**: Customers with dedicated account managers show significantly lower churn rates
2. **Purchase Amount Correlation**: Higher spending customers are more likely to be retained
3. **Tenure Effect**: Longer-term customers have lower churn rates
4. **Feature Correlations**: Total purchase amount shows the strongest correlation with churn
5. **Business Impact**: Churn represents significant revenue loss potential

## 💡 Business Recommendations

1. **Expand Account Manager Program** - Assign dedicated managers to high-value customers
2. **Customer Value Enhancement** - Implement upselling programs for low-spending segments
3. **Early Intervention** - Create 30/60/90 day check-in programs for new customers
4. **Predictive Analytics** - Develop churn prediction models using identified features
5. **Retention Incentives** - Launch loyalty programs for tenure milestones

## 🛠️ Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation and analysis
- **Matplotlib** - Basic plotting
- **Seaborn** - Statistical data visualization
- **Plotly** - Interactive visualizations
- **NumPy** - Numerical computing
- **Jupyter Notebook** - Interactive development environment

## 🚀 Getting Started

### Prerequisites

Make sure you have Python 3.x installed along with the required packages:

```bash
pip install pandas matplotlib seaborn plotly numpy jupyter
```

### Running the Analysis

1. Clone this repository:
```bash
git clone https://github.com/Resanth18/Customer_Analysis.git
```

2. Navigate to the project directory:
```bash
cd Customer_Analysis
```

3. Launch Jupyter Notebook:
```bash
jupyter notebook
```

4. Open `Customer_Churn_Analysis.ipynb` and run all cells

## 📊 Analysis Sections

1. **Dataset Understanding** - Data loading, exploration, and feature descriptions
2. **Exploratory Data Analysis (EDA)** - Visualizations and pattern identification
3. **Insights & Recommendations** - Key findings and business recommendations
4. **Deliverables** - Executive summary and actionable insights
5. **Conclusion** - Summary and next steps

## 📈 Expected Impact

- Target 2-3% churn rate reduction
- Potential to save customers and revenue
- Improved customer satisfaction and lifetime value
- Data-driven customer retention strategy

## 👨‍💻 Author

**Data Science Intern** - Customer Churn Analysis Project

## 📄 License

This project is part of a data science internship evaluation task.

## 🤝 Contributing

This is an internship project, but suggestions and improvements are welcome!

## 📞 Contact

For questions about this analysis, please open an issue in this repository.

---

*This analysis provides a data-driven foundation for customer retention strategy and should be reviewed quarterly to ensure continued effectiveness.*
