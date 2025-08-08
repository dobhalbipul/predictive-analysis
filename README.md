# 📊 Predictive Analysis Project

A comprehensive collection of statistical analysis and predictive modeling demonstrations using Python. This repository contains practical examples of data analysis techniques including descriptive statistics, outlier detection, and statistical modeling.

## 🚀 Features

- **Statistical Analysis**: Comprehensive demos covering measures of central tendency, dispersion, and position
- **Outlier Detection**: Implementation of Z-score based outlier detection and removal
- **Data Visualization**: Interactive plots and charts using matplotlib
- **Real-world Datasets**: Analysis of mtcars dataset and supermarket sales data

## 📁 Project Structure

```
predictive-analysis/
├── module1_demo1/          # Data I/O and Data Types
│   ├── demo1.ipynb
│   └── mtcars.csv
├── module1_demo2/          # Measures of Central Tendency
│   ├── demo2.ipynb
│   └── mtcars.csv
├── module1_demo3/          # Measures of Dispersion
│   ├── demo3.ipynb
│   └── mtcars.csv
├── module1_demo4/          # Measures of Position
│   ├── demo4.ipynb
│   └── mtcars.csv
├── module1_supermarket/    # Supermarket Data Analysis
│   ├── supermarket.ipynb
│   └── supermarket.csv
├── module2_outliers_zscore/ # Outlier Detection & Removal
│   ├── outliers_zscore.ipynb
│   └── heights.csv
├── requirements.txt
├── .gitignore
└── README.md
```

## 🛠️ Setup Instructions

### Prerequisites
- Python 3.7+
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd predictive-analysis
   ```

2. **Create and activate virtual environment**
   ```powershell
   # Windows PowerShell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
   
   ```bash
   # Linux/macOS
   python -m venv .venv
   source .venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Jupyter notebooks**
   ```bash
   jupyter notebook
   ```

## 📚 Modules Overview

### Module 1: Introduction to Statistical Analysis

- **Demo 1**: Data I/O and Data Types
  - Reading CSV files with pandas
  - Data type exploration
  - Basic data visualization

- **Demo 2**: Measures of Central Tendency
  - Mean, median, mode calculations
  - Different types of means (arithmetic, geometric, harmonic)
  - Practical applications

- **Demo 3**: Measures of Dispersion
  - Range, variance, standard deviation
  - Interquartile range (IQR)
  - Skewness and kurtosis

- **Demo 4**: Measures of Position
  - Percentiles and quartiles
  - Z-score calculations
  - Statistical positioning

- **Supermarket Project**: Real-world data analysis
  - Descriptive statistics on sales data
  - Cashier performance analysis
  - Revenue analysis and insights

### Module 2: Outlier Detection

- **Z-score Method**: Statistical outlier detection
  - 3-sigma rule implementation
  - Outlier identification and removal
  - Data cleaning techniques
  - Bell curve visualization

## 🔧 Technologies Used

- **Python 3.x**: Core programming language
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Matplotlib**: Data visualization
- **SciPy**: Statistical functions
- **Jupyter**: Interactive notebooks

## 📊 Sample Analyses

- Statistical analysis of automotive data (mtcars dataset)
- Sales performance analysis for supermarket data
- Height distribution analysis with outlier detection
- Revenue analysis and employee performance metrics

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Contact

- **Author**: [Your Name]
- **Email**: [your.email@example.com]
- **Project Link**: [https://github.com/yourusername/predictive-analysis](https://github.com/yourusername/predictive-analysis)

## 🙏 Acknowledgments

- Data sources: Kaggle datasets
- Statistical methods: Based on standard statistical practices
- Inspiration: Real-world data analysis needs
