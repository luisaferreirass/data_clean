# 🧹 DataCleanCo - Data Cleaning Project

## 📋 About the Project

Hands-on project focused on **data cleaning and preprocessing** using Python and Pandas. The goal is to apply fundamental data preparation techniques to get a customer dataset ready for analysis and modeling.

This is an educational project that demonstrates the main steps of data preprocessing, including handling missing values, removing duplicates, standardizing formats, treating outliers, scaling variables and encoding categorical variables.

## 🎯 Goals

- Practice data cleaning and preprocessing techniques
- Identify and fix data quality issues
- Apply outlier treatment methods
- Perform normalization and standardization of variables
- Implement encoding of categorical variables
- Prepare data for future analysis

## 🗂️ Dataset

The `dados_clientes.csv` dataset contains information about customers and their purchases:

- **id_cliente**: Unique customer identifier
- **nome**: Customer name
- **idade**: Customer age
- **genero**: Customer gender
- **renda_anual**: Customer annual income
- **categoria_produto**: Category of the purchased product
- **valor_compra**: Purchase amount
- **data_compra**: Transaction date
- **regiao**: Customer region

## 🛠️ Techniques Applied

### 1. Initial Analysis
- Checking the dataset structure (`info()`)
- Descriptive statistical analysis (`describe()`)
- Identifying missing data
- Detecting duplicates

### 2. Handling Missing Values
- Identifying missing values in all columns
- Context-based imputation strategies
- Removing records when necessary

### 3. Format Standardization
- Converting dates to datetime format
- Fixing inconsistencies in text fields
- Standardizing categories

### 4. Outlier Treatment
**Method: Winsorization with IQR**
- Computing quartiles (Q1, Q3) and IQR
- Defining bounds: `Q1 - 1.5*IQR` and `Q3 + 1.5*IQR`
- Replacing outliers with the bounds (no removal)
- Advantage: keeps the sample size

**Rationale**: The identified outliers (10% of the data) appeared to be real data that, although extreme, should not be removed. Winsorization reduces their impact without losing information.

### 5. Variable Scaling
**Min-Max Normalization**
- Applied to: `idade`, `renda_anual`, `valor_compra`
- Formula: `(x - min) / (max - min)`
- Result: values between 0 and 1
- Useful for scale-sensitive algorithms

### 6. Categorical Variable Encoding
**One-Hot Encoding**
- Applied to: `genero` and `categoria_produto`
- Creation of dummy variables
- Prepares data for machine learning models

## 📊 Visualizations

The project includes visualizations for:
- Distribution histograms of numerical variables
- Boxplots to identify outliers
- Visual analysis before and after treatment

## 🛠️ Technologies Used

- **Python 3.12**
- **Pandas**: Data manipulation
- **Matplotlib**: Data visualization
- **Seaborn**: Statistical charts
- **Google Colab**: Development environment

## 🚀 How to Run

1. **Clone the repository**
```bash
git clone https://github.com/seu-usuario/dataclean-co.git
cd dataclean-co
```

2. **Install the dependencies**
```bash
pip install pandas matplotlib seaborn
```

3. **Run on Google Colab** (recommended)
   - Upload the notebook to Colab
   - Mount your Google Drive
   - Adjust the path: `/content/drive/MyDrive/datasets/dados_clientes.csv`
   - Run the cells in order

4. **Or run locally**
```python
# Adjust the dataset path
df = pd.read_csv('path/to/dados_clientes.csv')
```

## 📈 Cleaning Pipeline

```
1. Data Collection
   ↓
2. Initial Analysis (info, describe, missing values)
   ↓
3. Handling Missing Values
   ↓
4. Format Standardization (dates, text)
   ↓
5. Outlier Treatment (Winsorization)
   ↓
6. Variable Scaling (Min-Max)
   ↓
7. Categorical Encoding (One-Hot)
   ↓
8. Clean Dataset Ready for Analysis
```

## 💡 Key Takeaways

### What worked well:
✅ Winsorization for outliers (keeps the sample size)
✅ One-Hot Encoding for categorical variables
✅ Min-Max normalization to standardize scales
✅ Visual analysis to validate each treatment

### Important decisions:
🎯 Do not remove outliers that look like real data
🎯 Normalize only continuous numerical variables
🎯 Use the appropriate encoding for each type of variable
🎯 Validate each step before moving on

### Concepts practiced:
📚 Data Quality Assessment
📚 Missing Data Handling
📚 Outlier Detection & Treatment
📚 Feature Scaling
📚 Categorical Encoding
📚 Data Preprocessing Pipeline

## 📄 License

This project is licensed under the MIT License.

---

⭐ Project developed to practice data cleaning and preprocessing techniques
