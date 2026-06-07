# 🌍 Advanced Python Project (2025/2026)
## Carbon Emission Data Analysis

## Student
- ### Mohammad alghzawi
- ### Rashed nofal


### 🎓 Course Information
- **Instructor:** Dr. Ali Azwai & Dr. Ala Abuthawabeh  
- **Semester:** Second Semester 2025/2026  
- **Project Title:** Carbon Emission Dataset Analysis  


---

## 📌 Objective
This project focuses on performing **data analysis and visualization** using Python libraries such as:

- Pandas
- NumPy
- Matplotlib
- Seaborn

Students will clean, explore, visualize, and interpret real-world carbon emission data to understand environmental and industrial impacts.

---

## 📊 Dataset Description
The dataset contains multi-source operational, financial, and ESG-related data from publicly listed companies.

Each record includes:
- Energy consumption (renewable & non-renewable)
- Production output
- Supply chain transport data
- Temperature and environmental indicators
- Industry sector classification
- Carbon emission target variable: **Carbon_Emission_tCO2e**

📎 Dataset Source:  
https://www.kaggle.com/datasets/freshersstaff/carbon-emission-forecasting-dataset  

---

## 🧪 Project Workflow

### 1️⃣ Load & Inspect Data
- Load dataset using Pandas
- Display first rows (`head()`)
- Check structure (`info()`)
- Generate statistical summary (`describe()`)

---

### 2️⃣ Data Cleaning
- Handle missing values
- Fix incorrect data types
- Remove duplicates (if any)

---

### 3️⃣ Exploratory Data Analysis (EDA)

#### 📈 Basic Statistics
Compute:
- Mean
- Median
- Maximum
- Minimum

For:
- Total_Energy_Consumption_kWh  
- Renewable_Energy_Consumption_kWh  
- NonRenewable_Energy_Consumption_kWh  
- Production_Output_Units  
- Supply_Chain_Transport_km  

#### 📊 Visualizations
- Distribution plots for each variable
- Bar chart (frequency analysis)
- Line plot for energy trends over time
- Scatter plots:
  - Emissions vs Temperature
  - Emissions vs Time

---

### 4️⃣ Bivariate & Multivariate Analysis
- Compare relationships between variables
- Correlation heatmap
- Boxplot of **Carbon_Emission_tCO2e** grouped by Industry Sector
- Pairplot of selected features
- Group-based analysis (Region / Category if available)

---

### 5️⃣ Time Series Analysis
- Convert time column to datetime
- Plot emissions over time
- Plot temperature trends
- Time series decomposition:
  - Trend
  - Seasonality
- Rolling statistics:
  - Moving average
  - Rolling variance

---

### 6️⃣ Advanced Analytical Questions

Answer the following:

1. Which emission sources show the highest variability?
2. Are emissions normally distributed?
3. Which variables are strongly correlated?
4. Is there a clear trend in emissions over time?
5. Do seasonal patterns exist in the dataset?

---

### 7️⃣ Submission Requirements
- Jupyter Notebook (.ipynb) OR Google Colab file
- PDF report with findings
- GitHub repository link

---


## 🛠️ Technologies Used
- Python 3.9+
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Statsmodels

---

## 📁 Project Structure
