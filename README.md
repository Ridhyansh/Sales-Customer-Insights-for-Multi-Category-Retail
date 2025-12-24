# Superstore Sales Analysis Using Power BI and SQL


### Problem Statement

The problem addressed in this project is to analyze the sales data of a fictional superstore and gain valuable insights to drive business decisions. The challenges include cleaning and transforming the raw data, performing exploratory analysis, and visualizing the findings in an intuitive and informative manner.

### Solution

The solution involves leveraging Python for data cleaning and transformation tasks. The Excel dataset is cleaned and converted to a CSV file, which is then imported into a SQL database. SQL queries are utilized to extract relevant information and derive insights from the dataset. Power BI is used as the visualization tool to create interactive and visually appealing reports.
This repository showcases the Superstore Sales Analysis project, which aims to analyze and visualize the sales data of a fictional superstore. The project utilizes a combination of Python, SQL, and Power BI to clean the data, perform exploratory analysis, and create interactive reports.

The repository contains the following components:

  *  Python scripts for data cleaning and transformation of the Excel dataset.
  * SQL dump file for importing the transformed data into a SQL database.
  * SQL queries for performing exploratory analysis and extracting insights from the sales data.
  *  Power BI project file (.pbix) containing the interactive reports with three pages: sales performance, customer analysis, and product analysis.

The project demonstrates proficiency in data cleaning, SQL querying, and data visualization using Power BI. The interactive reports provide valuable insights into sales performance, customer behavior, and product analysis, facilitating informed decision-making.

Feel free to explore the project, use the provided scripts and queries, and adapt the analysis to your own datasets. The repository is open for contributions, suggestions, and improvements to enhance the Superstore Sales Analysis.

## Setup and Installation

### Prerequisites

Before setting up the project, ensure you have the following installed:

1. **Python 3.7 or higher** - [Download Python](https://www.python.org/downloads/)
2. **MySQL or MariaDB** - [Download MySQL](https://dev.mysql.com/downloads/) or [Download MariaDB](https://mariadb.org/download/)
3. **Power BI Desktop** (Optional, for visualization) - [Download Power BI](https://powerbi.microsoft.com/desktop/)
4. **Jupyter Notebook** (will be installed via requirements.txt)

### Installation Steps

#### 1. Clone or Download the Repository

```bash
# If using git
git clone <repository-url>
cd Superstore-Sales-Analysis-Using-Power-BI-and-SQL

# Or simply navigate to the project directory
cd D:\Superstore-Sales-Analysis-Using-Power-BI-and-SQL
```

#### 2. Set Up Python Environment

**Option A: Using Virtual Environment (Recommended)**

```bash
# Create a virtual environment
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install required packages
pip install -r requirements.txt
```

**Option B: Install Globally**

```bash
pip install -r requirements.txt
```

#### 3. Set Up SQL Database

**For MySQL/MariaDB:**

```bash
# Login to MySQL
mysql -u root -p

# Or if using MariaDB
mariadb -u root -p
```

Then run the SQL dump file:

```sql
-- In MySQL/MariaDB command line:
source SuperstoreData_cleaned_dump_Dataset.sql;

-- Or import directly:
mysql -u root -p < SuperstoreData_cleaned_dump_Dataset.sql
```

**Alternative: Using MySQL Workbench or phpMyAdmin**

1. Open MySQL Workbench or phpMyAdmin
2. Create a new database connection
3. Import the `SuperstoreData_cleaned_dump_Dataset.sql` file

#### 4. Run the Jupyter Notebook

```bash
# Start Jupyter Notebook
jupyter notebook

# Or use Jupyter Lab
jupyter lab
```

Then open `SuperstoreSalesAnalysis_JupyterNotebook.ipynb` in your browser.

**Note:** The notebook expects `superstore_final_dataset.csv` to be in the same directory. If you need to clean the data, run the notebook cells in order.

#### 5. Run SQL Queries

Connect to your MySQL database and run queries from `Superstore_sales_analysis_SQL_Insights.sql`:

```bash
# Using MySQL command line
mysql -u root -p superstore_db < Superstore_sales_analysis_SQL_Insights.sql

# Or open the file in MySQL Workbench and execute queries
```

#### 6. Open Power BI Dashboard (Optional)

1. Install Power BI Desktop if not already installed
2. Open `Superstore Sales Insights.pbix` in Power BI Desktop
3. If the data source needs to be updated, connect to your SQL database or use the cleaned CSV file

### Quick Start Commands

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Set up database (after MySQL is installed)
mysql -u root -p < SuperstoreData_cleaned_dump_Dataset.sql

# 3. Start Jupyter Notebook
jupyter notebook

# 4. Run SQL queries
mysql -u root -p superstore_db < Superstore_sales_analysis_SQL_Insights.sql
```

### Project Structure

```
Superstore-Sales-Analysis-Using-Power-BI-and-SQL/
│
├── README.md                                    # Project documentation
├── requirements.txt                             # Python dependencies
├── superstore_final_dataset.csv                 # Original dataset
├── superstore_sales_cleaned.csv                 # Cleaned dataset (generated)
├── SuperstoreSalesAnalysis_JupyterNotebook.ipynb # Data cleaning notebook
├── SuperstoreData_cleaned_dump_Dataset.sql      # SQL database dump
├── Superstore_sales_analysis_SQL_Insights.sql   # SQL analysis queries
├── Superstore Sales Insights.pbix              # Power BI dashboard
└── Superstore Sales Insights.pdf               # Power BI report (exported)
```

### Troubleshooting

**Issue: Module not found error**
- Solution: Make sure you've installed all requirements: `pip install -r requirements.txt`

**Issue: Cannot connect to MySQL**
- Solution: Ensure MySQL service is running and credentials are correct

**Issue: CSV file not found**
- Solution: Ensure `superstore_final_dataset.csv` is in the project root directory

**Issue: Power BI cannot load data**
- Solution: Update the data source in Power BI to point to your SQL database or CSV file location