# Exploratory-Data-Analysis-of-Mobile-Phones

# Mobile Phones Data Collection, Data Cleaning and Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project focuses on collecting mobile phone information from Flipkart using Python Web Scraping techniques and performing Data Cleaning and Exploratory Data Analysis (EDA).

The main objective is to collect mobile phone details from different brands, organize the unstructured web data into a structured dataset, clean the collected information, and explore the relationships between mobile phone prices, ratings, and technical specifications.

This project demonstrates the practical application of Python, Web Scraping, Data Manipulation, Data Cleaning, Statistical Analysis, and Data Visualization techniques.

## 🎯 Project Objectives

- Collect mobile phone information from Flipkart.
- Extract relevant details such as brand, model, price, ratings, RAM, storage, camera, display, and battery capacity.
- Convert the extracted information into a structured Pandas DataFrame.
- Export the collected data into CSV format.
- Identify and handle missing values and duplicate records.
- Convert columns into appropriate data types.
- Perform Univariate, Bivariate, and Multivariate Analysis.
- Understand patterns and relationships between mobile phone features.
- Generate meaningful observations from the available data.

## 🌐 Data Collection

**Data Source:** [Flipkart](https://www.flipkart.com/)

The mobile phone dataset was collected from Flipkart using Python Web Scraping techniques.

### Web Scraping Process

The following Python libraries and techniques were used:

- **Requests:** To send HTTP requests and retrieve webpage content.
- **BeautifulSoup:** To parse HTML content and extract relevant information.
- **Regular Expressions (re):** To extract specific information such as brand names, model names, storage, RAM, and other specifications.
- **Pandas:** To organize the extracted information into a structured DataFrame.
- **NumPy:** To handle missing values and numerical operations.

The scraping notebook contains a loop designed to collect data across multiple Flipkart search-result pages (up to 40 pages).

## 📊 Dataset Information

The uploaded dataset contains **912 records and 13 columns**.

### Dataset Features

| Column | Description |
|---|---|
| BRAND_NAME | Mobile phone brand |
| MODEL_NAME | Mobile phone model |
| COLOR | Available mobile phone color |
| STORAGE(GB) | Storage capacity |
| PRICE | Mobile phone price |
| RATINGS | Customer rating |
| RATINGS_COUNT | Total number of ratings |
| REVIEWS_COUNT | Total number of customer reviews |
| RAM | RAM capacity |
| ROM | Internal storage capacity |
| DISPLAY | Display size |
| CAMERA | Camera specification |
| BATTERY | Battery capacity |

## 🛠️ Data Cleaning and Preprocessing

Data cleaning was performed to improve the quality and consistency of the dataset.

The following operations were included in the notebook:

1. **Understanding the Dataset**
   - Checked the number of rows and columns.
   - Inspected column names and data types.
   - Used `head()`, `tail()`, `sample()`, and `info()`.
   - Generated descriptive statistics using `describe()`.

2. **Handling Missing Values**
   - Identified missing values using `isnull().sum()`.
   - Replaced missing categorical values with appropriate placeholder values.
   - Used median imputation for selected numerical columns.

3. **Correcting Data Types**
   - Removed currency symbols and commas from price values.
   - Converted price into a numerical format.
   - Cleaned ratings and reviews count columns.
   - Converted appropriate columns into numerical data types.

4. **Removing Duplicates**
   - Identified duplicate records.
   - Removed duplicate rows using `drop_duplicates()`.

5. **Outlier Analysis**
   - Considered outlier detection and treatment as part of the data-cleaning workflow.

## 📈 Exploratory Data Analysis (EDA)

Exploratory Data Analysis helps understand the dataset, identify patterns, discover relationships, and extract useful information.

The notebook covers the following analytical approaches:

### 1. Univariate Analysis

Analyzing individual variables to understand their distributions and characteristics.

**Numerical Analysis:**
- Mean, median, and standard deviation.
- Distribution of numerical variables.
- Identification of unusual values.

**Categorical Analysis:**
- Frequency distribution.
- Brand-wise distribution.
- Category counts.

### 2. Bivariate Analysis

Analyzing relationships between two variables.

Examples of areas to explore:

- Mobile phone price vs ratings.
- RAM vs price.
- Storage vs price.
- Battery capacity vs price.
- Brand vs average price.
- Brand vs customer ratings.

### 3. Multivariate Analysis

Analyzing multiple variables together to understand their combined relationships.

Examples include:

- Correlation analysis.
- Correlation matrix.
- Heatmaps.
- Grouped analysis.
- Pivot tables and cross-tabulations.

### Visualization Techniques

The EDA workflow includes the following visualization techniques:

- Histogram
- Box Plot
- Bar Plot
- Count Plot
- Pie Chart
- Scatter Plot
- Violin Plot
- Distribution Plot
- KDE Plot
- Heatmap

## 💻 Technologies and Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| NumPy | Numerical operations |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Requests | Web scraping |
| BeautifulSoup | HTML parsing |
| Regular Expressions | Pattern matching and data extraction |
| Jupyter Notebook | Development and analysis environment |

## 📂 Project Files

```text
Mobile-Phones-Data-Collection-and-EDA/
│
├── EDA_Project.ipynb
│   └── Data collection, preprocessing, cleaning and EDA
│
├── mobiles_df1.csv
│   └── Collected mobile phone dataset
│
├── README.md
│   └── Project documentation
│
└── requirements.txt
    └── Required Python libraries
```

## ⚙️ Installation and Execution

Follow these steps to run the project on your local machine.

### Step 1: Clone the Repository

```bash
git clone https://github.com/kusuma990/Exploratory-Data-Analysis-of-Mobile-Phones.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Mobile-Phones-Data-Collection-and-EDA
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Open `EDA_Project.ipynb` and execute the cells to explore the project workflow.

**Note:** The web scraping section requires an internet connection and the availability of the source website. Website HTML structures may change over time, so the scraping code might require updates.

## 🔍 Key Learning Outcomes

Through this project, I gained practical experience in:

- Collecting real-world data using Web Scraping.
- Extracting information from HTML pages using BeautifulSoup.
- Applying Regular Expressions for data extraction.
- Converting unstructured information into structured datasets.
- Performing data cleaning and preprocessing.
- Handling missing values and duplicate records.
- Working with numerical and categorical variables.
- Understanding statistical summaries and data distributions.
- Exploring relationships between different variables.
- Using Python libraries for data analysis.

## 🚀 Future Improvements

- Automate data collection and update the dataset regularly.
- Improve the web scraping process to handle website structure changes.
- Perform more detailed outlier analysis.
- Add comprehensive visualizations and interactive dashboards.
- Compare mobile phone brands based on price and specifications.
- Develop a mobile phone price comparison dashboard.

## 👩‍💻 Author

**Kusuma Kumari Bodduluri**

- GitHub: [Your GitHub Profile](https://github.com/kusuma990)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/in/kusuma-kumari-bodduluri/)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**Thank you for visiting my project!**
