# 📱 Google Play Store Analysis using Python | Exploratory Data Analysis (EDA)

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-orange?style=for-the-badge&logo=pandas" />
  <img src="https://img.shields.io/badge/NumPy-Scientific%20Computing-blue?style=for-the-badge&logo=numpy" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-green?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Seaborn-Statistical%20Visualization-4C72B0?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter" />
</p>

---

# 📖 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the **Google Play Store Dataset** to uncover valuable insights into application categories, ratings, reviews, installs, pricing, and other important characteristics.

The notebook demonstrates the complete data analysis workflow, including data cleaning, preprocessing, handling missing values, feature exploration, and visualization using Python's powerful data science libraries.

The objective is to understand application trends, user preferences, and factors influencing app popularity on the Google Play Store.

---

# 🎯 Project Objectives

- Import and inspect the dataset
- Perform data cleaning
- Handle missing values
- Remove duplicate records
- Convert columns into appropriate data types
- Explore relationships between app features
- Visualize key insights
- Prepare the dataset for future machine learning applications

---

# 📂 Dataset Information

**Dataset:** `googleplaystore.csv`

The dataset contains information about thousands of Google Play Store applications.

### Features

| Feature | Description |
|----------|-------------|
| App | Application Name |
| Category | Application Category |
| Rating | User Rating |
| Reviews | Number of User Reviews |
| Size | Application Size |
| Installs | Total Number of Downloads |
| Type | Free or Paid |
| Price | Application Price |
| Content Rating | Target Audience |
| Genres | App Genre |
| Last Updated | Last Update Date |
| Current Version | Current App Version |
| Android Version | Minimum Android Version Required |

---

# 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

# 📊 Exploratory Data Analysis

The notebook includes:

- Dataset Overview
- Dataset Shape
- Column Information
- Data Types
- Descriptive Statistics
- Missing Value Analysis
- Duplicate Detection
- Data Cleaning
- Feature Exploration
- Correlation Analysis
- Data Visualization

---

# 🧹 Data Preprocessing

The following preprocessing steps were performed:

- Removed duplicate records
- Handled missing values
- Converted Reviews into numeric format
- Converted Installs into integer values
- Removed special characters from numerical columns
- Converted Price into numeric format
- Converted Size into a usable format
- Corrected data types for analysis

---

# 📈 Visualizations Included

The project includes several visualizations, including:

- 📊 Count Plots
- 📈 Bar Charts
- 📉 Histograms
- 📦 Box Plots
- 🔥 Correlation Heatmap
- 📍 Scatter Plots
- 🥧 Pie Charts

These visualizations help identify application trends, user preferences, category popularity, install patterns, and rating distributions.

---

# 📁 Project Structure

```
EDA_GOOGLE_PLAY_STORE/
│
├── EDA_Google_play_store.ipynb
├── googleplaystore.csv
├── README.md
```

---

# 🚀 Getting Started

## Clone the Repository

```bash
git clone https://github.com/SaifAK45/EDA_GOOGLE_PLAY_STORE.git
```

---

## Navigate to the Project

```bash
cd EDA_GOOGLE_PLAY_STORE
```

---

## Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

---

## Run Jupyter Notebook

```bash
jupyter notebook
```

Open

```
EDA_Google_play_store.ipynb
```

---

# 📚 Required Libraries

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
```

---

# 📈 Workflow

```
Raw Dataset
      │
      ▼
Data Cleaning
      │
      ▼
Missing Value Handling
      │
      ▼
Data Type Conversion
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Data Visualization
      │
      ▼
Insights & Conclusions
```

---

# 💡 Key Insights

- Explored application ratings and review distributions.
- Identified the most popular app categories.
- Compared free and paid applications.
- Analyzed install count trends across categories.
- Investigated pricing patterns of paid apps.
- Visualized relationships between ratings, reviews, and installs.
- Prepared the dataset for future predictive analysis.

---

# 🚀 Future Improvements

- Feature Engineering
- App Rating Prediction
- Sentiment Analysis on User Reviews
- Machine Learning Models
- Interactive Dashboard using Power BI or Tableau
- Streamlit Web Application

---

# 👨‍💻 Author

## **Saif Ali Khan**

**Artificial Intelligence & Machine Learning Graduate**

### Skills

- Python
- SQL
- Data Analysis
- Machine Learning
- Pandas
- NumPy
- Matplotlib
- Seaborn

**GitHub:** https://github.com/SaifAK45

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Push your branch
5. Open a Pull Request

---

# ⭐ Show Your Support

If you found this project useful, please consider giving it a ⭐ on GitHub.

Your support helps improve the project and encourages future development.

---

# 📜 License

This project is developed for educational and learning purposes.