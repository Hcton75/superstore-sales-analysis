# 📊 Superstore Sales Analysis

**Comprehensive business analytics using Pandas GroupBy operations**

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Pandas](https://img.shields.io/badge/Pandas-1.5+-green.svg)](https://pandas.pydata.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange.svg)](https://jupyter.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

![Superstore Analysis](https://img.shields.io/badge/Status-Complete-success)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Key Features](#key-features)
- [Technologies Used](#technologies-used)
- [Analysis Performed](#analysis-performed)
- [Key Insights](#key-insights)
- [Visualizations](#visualizations)
- [Installation & Usage](#installation--usage)
- [Project Structure](#project-structure)
- [Results](#results)
- [Future Enhancements](#future-enhancements)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

---

## 🎯 Overview

This project demonstrates advanced **Pandas GroupBy operations** through comprehensive analysis of a retail Superstore dataset containing 9,994 transactions. The analysis answers critical business questions about sales performance, profitability, customer behavior, and regional trends using data aggregation, transformation, and visualization techniques.

**Project Goals:**
- Master GroupBy operations (single and multi-level grouping)
- Perform complex aggregations (sum, mean, count, min, max, median)
- Extract actionable business insights from sales data
- Create professional data visualizations
- Apply data cleaning and preprocessing techniques

**Key Achievement:** 17 different GroupBy operations with 11 professional visualizations delivering actionable business intelligence.

---

## 📊 Dataset

**Source:** [Kaggle - Superstore Dataset](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)

**Details:**
- **Records:** 9,994 transactions
- **Original Columns:** 21
- **Cleaned Columns:** 16 (removed IDs and single-value columns)
- **Date Range:** 2014-2017
- **Geographic Coverage:** United States (4 regions, 49 states)
- **Business Segments:** Consumer, Corporate, Home Office
- **Product Categories:** Furniture, Office Supplies, Technology

**Data Quality:**
- ✅ No missing values
- ✅ Proper encoding handled (Windows-1252)
- ✅ Data types optimized (categorical conversion)
- ✅ Datetime columns parsed correctly

---

## ✨ Key Features

### **Advanced GroupBy Techniques**
- ✅ Single and multi-column grouping
- ✅ Multiple simultaneous aggregations
- ✅ Named aggregations for clarity
- ✅ Hierarchical grouping (Category → Region → Segment)
- ✅ Efficient use of `observed=True` parameter

### **Business Analytics**
- ✅ Customer segmentation analysis
- ✅ Regional performance comparison
- ✅ Time-based trend analysis
- ✅ Profit margin calculations
- ✅ Discount impact assessment
- ✅ Top customer identification

### **Professional Visualizations**
- ✅ 11 different charts and plots
- ✅ Bar charts (vertical and horizontal)
- ✅ Line plots for trends
- ✅ Heatmaps for cross-tabulation
- ✅ Proper labeling, titles, and formatting

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Python 3.8+** | Core programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computations |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical visualizations |
| **Jupyter Notebook** | Interactive analysis environment |
| **Chardet** | Encoding detection |

---

## 🔍 Analysis Performed

### **1. Category Performance Analysis**
```python
df.groupby("category")["profit"].agg(["sum", "min", "max"])
```
- Identified most profitable categories
- Calculated profit ranges and variability
- Revealed Technology as highest revenue generator

### **2. Regional Analysis**
```python
df.groupby(["category", "region"])["profit"].agg(["sum", "count"])
```
- Compared sales across 4 US regions
- Identified West region as most profitable
- Analyzed transaction counts by region

### **3. Customer Segmentation**
```python
df.groupby('segment').agg({
    'sales': 'sum',
    'profit': 'sum',
    'customer name': 'nunique'
})
```
- Analyzed Consumer, Corporate, and Home Office segments
- Calculated average sale per customer
- Determined segment profitability

### **4. Time-Based Trends**
```python
df.groupby('order month')['sales'].sum()
```
- Identified seasonal patterns
- Found November as peak sales month
- Tracked monthly revenue trends

### **5. Sub-Category Analysis**
```python
df.groupby("sub-category")["sales"].sum().nlargest(10)
```
- Ranked 17 sub-categories by performance
- Identified Phones as top revenue generator
- Analyzed profitability vs. sales volume

### **6. Discount Impact**
```python
df.groupby("discount")["profit"].agg(["count", "mean", "min", "max"])
```
- Revealed inverse relationship: higher discounts = lower profits
- Analyzed 12 different discount levels
- Provided pricing strategy insights

### **7. Top Customer Analysis**
```python
df.groupby('customer name').agg({
    'sales': 'sum',
    'profit': 'sum',
    'order date': 'count'
})
```
- Identified top 10 customers by revenue
- Calculated average order values
- Analyzed purchase frequency patterns

### **8. Profit Margin Analysis**
```python
category_metrics['Profit Margin %'] = (
    category_metrics['profit'] / category_metrics['sales'] * 100
)
```
- Calculated profit margins by category
- Identified high-volume, low-margin products
- Provided cost optimization recommendations

---

## 💡 Key Insights

### **📈 Business Performance**

**Top Performers:**
- 🥇 **Technology** generates $836,154 in sales (highest revenue)
- 🥈 **Office Supplies** delivers $122,491 in profit (most consistent)
- 🥉 **West Region** leads with highest profitability across all categories

**Customer Behavior:**
- **Top Customer:** Sean Miller ($25,043 in sales)
- **Best Segment:** Consumer segment (51% of total sales)
- **Peak Season:** November ($352,461 in monthly sales)

**Product Performance:**
- **Best Sub-Category:** Phones ($330,007 in sales, 17.1% of total revenue)
- **Profit Leaders:** Copiers ($55,618), Phones ($44,516), Accessories ($41,937)
- **Loss Leaders:** Tables (-$17,725), Bookcases (-$3,473) - need pricing review

### **🎯 Strategic Recommendations**

1. **Inventory Management:**
   - Increase Technology category stock for Q4 (November peak)
   - Focus on Phones, Copiers, and Chairs (high profit)
   - Review pricing strategy for Tables and Bookcases (negative profit)

2. **Regional Strategy:**
   - Invest more in West region (highest profitability)
   - Investigate South region underperformance
   - Replicate West region's success factors

3. **Discount Policy:**
   - Avoid discounts above 20% (profit becomes negative)
   - Products with 0% discount generate highest total profit
   - Re-evaluate 40%+ discount strategy

4. **Customer Focus:**
   - Implement loyalty program for top 10 customers ($250K+ revenue)
   - Target Consumer segment with personalized marketing
   - Increase Corporate segment engagement

---

## 📊 Visualizations

The project includes 11 professional visualizations:

1. **Sales by Category** - Bar chart showing revenue distribution
2. **Profit by Region** - Regional profitability comparison
3. **Monthly Sales Trend** - Line plot revealing seasonality
4. **Top 10 Sub-Categories** - Horizontal bar chart for easy reading
5. **Segment Performance** - Grouped bar chart (sales vs. profit)
6. **Category vs. Region Heatmap** - Cross-tabulation visualization
7. **Profit Distribution** - Box plot by category
8. **Discount Impact** - Bar chart showing discount-profit relationship
9. **Customer Segment Analysis** - Multi-plot comparison
10. **Time-Based Trends** - Monthly revenue and profit patterns
11. **Profit Margin Comparison** - Category profitability analysis

**Visualization Best Practices Used:**
- ✅ Consistent figure sizing (12x6)
- ✅ Clear titles and axis labels
- ✅ Grid lines for readability
- ✅ Appropriate color schemes
- ✅ Proper chart type selection

---

## 🚀 Installation & Usage

### **Prerequisites**
```bash
Python 3.8+
pip (Python package manager)
```

### **Clone the Repository**
```bash
git clone https://github.com/Hcton75/superstore-sales-analysis.git
cd superstore-sales-analysis
```

### **Install Dependencies**
```bash
pip install -r requirements.txt
```

Or install manually:
```bash
pip install pandas numpy matplotlib seaborn jupyter chardet
```

### **Run the Notebook**
```bash
jupyter notebook superstore_nb.ipynb
```

### **Dataset Setup**
1. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
2. Place `Sample - Superstore.csv` in the project directory
3. Run all cells in the notebook

---

## 📁 Project Structure

```
superstore-sales-analysis/
│
├── superstore_nb.ipynb          # Main analysis notebook
├── Sample - Superstore.csv      # Dataset (not included in repo)
├── requirements.txt             # Python dependencies
├── README.md                    # Project documentation
├── LICENSE                      # MIT License
│
└── images/                      # Visualization outputs (optional)
    ├── sales_by_category.png
    ├── regional_performance.png
    └── ...
```

---

## 📈 Results

### **Quantitative Findings**

| Metric | Value |
|--------|-------|
| **Total Revenue** | $2,297,201 |
| **Total Profit** | $286,397 |
| **Overall Profit Margin** | 12.47% |
| **Total Transactions** | 9,994 |
| **Unique Customers** | 793 |
| **Average Order Value** | $229.86 |
| **Peak Month Sales** | $352,461 (November) |

### **Category Breakdown**

| Category | Sales | Profit | Margin |
|----------|-------|--------|--------|
| Technology | $836,154 | $145,455 | 17.4% |
| Office Supplies | $719,047 | $122,491 | 17.0% |
| Furniture | $741,999 | $18,451 | 2.5% |

### **Regional Performance**

| Region | Profit | % of Total |
|--------|--------|------------|
| West | $108,418 | 37.8% |
| East | $91,523 | 32.0% |
| Central | $39,706 | 13.9% |
| South | $46,749 | 16.3% |

---

## 🔮 Future Enhancements

**Planned Improvements:**

1. **Predictive Analytics**
   - Sales forecasting using time series models
   - Customer churn prediction
   - Inventory demand forecasting

2. **Advanced Visualizations**
   - Interactive dashboards with Plotly
   - Geographic maps with Folium
   - Animated trend visualizations

3. **Machine Learning**
   - Customer segmentation with K-Means clustering
   - Product recommendation systems
   - Price optimization models

4. **Additional Analyses**
   - Shipping cost analysis
   - Return rate investigation
   - Customer lifetime value (CLV) calculation

5. **Automation**
   - Automated reporting scripts
   - Email alerts for key metrics
   - Database integration

---

## 👨‍💻 Author

**Jeremy Koome**

- GitHub: [@Hcton75](https://github.com/Hcton75)
- Email: jeremykoome475@gmail.com
- Location: Nairobi, Kenya

**About Me:**  
Data Science enthusiast on an 18-month learning journey, currently in Week 2 focusing on advanced Pandas operations and business analytics. This project demonstrates mastery of GroupBy operations and professional data analysis techniques.

**Other Projects:**
- [Netflix Data Visualization](https://github.com/Hcton75/netflix-visualization-practice) - A+ grade
- [Titanic ML Analysis](https://github.com/Hcton75/titanic-ml-analysis) - A grade
- [Used Cars Analysis](https://github.com/Hcton75/used-cars-analysis) - B+ grade

---

## 📚 Learning Outcomes

**Technical Skills Demonstrated:**

✅ **Pandas Mastery:**
- Advanced GroupBy operations (single, multi-level, hierarchical)
- Multiple aggregation functions
- Data transformation techniques
- Efficient data type optimization

✅ **Data Cleaning:**
- Encoding detection and handling
- Type conversion (categorical, datetime)
- Column selection and removal
- Memory optimization

✅ **Data Visualization:**
- Multiple chart types (bar, line, heatmap, box plot)
- Professional formatting
- Clear labeling and titles
- Color scheme selection

✅ **Business Analytics:**
- KPI calculation and interpretation
- Trend analysis and seasonality detection
- Customer segmentation
- Profitability analysis

✅ **Code Quality:**
- Clean, readable code
- Proper documentation
- Logical structure
- Reusable functions

---

## 🙏 Acknowledgments

- **Dataset:** [Vivek Patel](https://www.kaggle.com/vivek468) on Kaggle
- **Learning Resources:** 
  - [Corey Schafer - Pandas GroupBy](https://www.youtube.com/watch?v=txMdrV1Ut64)
  - [Keith Galli - GroupBy Tutorial](https://www.youtube.com/watch?v=Wb2Tp35dZ-I)
  - [Data School - GroupBy Operations](https://www.youtube.com/watch?v=qy0fDqoMJx8)
- **Inspiration:** 18-month Data Science roadmap by Tech With Tim
- **Tools:** Kaggle, Jupyter, Pandas, Matplotlib, Seaborn

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 📞 Contact & Feedback

**Found this project helpful?** ⭐ Star this repository!

**Questions or suggestions?** 💬 Open an issue or reach out directly!


---

## 🎓 Project Stats

![GitHub last commit](https://img.shields.io/github/last-commit/Hcton75/superstore-sales-analysis)
![GitHub repo size](https://img.shields.io/github/repo-size/Hcton75/superstore-sales-analysis)
![GitHub language count](https://img.shields.io/github/languages/count/Hcton75/superstore-sales-analysis)
![GitHub top language](https://img.shields.io/github/languages/top/Hcton75/superstore-sales-analysis)

---

<div align="center">

**Made with ❤️ by Jeremy Koome**

**Week 2, Day 1 - Data Science Journey**

[⬆ Back to Top](#-superstore-sales-analysis)

</div>

---

## 📊 Quick Stats

```
📈 Lines of Code:        ~800
🔍 Analyses Performed:   17 GroupBy operations
📊 Visualizations:       11 professional charts
💡 Insights Generated:   8 key findings sections
```

---

**Last Updated:** March 17, 2026  
**Version:** 1.0  
**Status:** ✅ Complete & Production-Ready
