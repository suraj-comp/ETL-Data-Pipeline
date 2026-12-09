ETL Data Pipeline Project



Project Overview



This project demonstrates an end-to-end ETL (Extract, Transform, Load) process using Python, Pandas, Excel, CSV, and MySQL.



The main objective of this project is to extract data from multiple file formats, clean and transform the raw data, and prepare structured data for storage and further analysis.



This project focuses on practical data engineering and data analytics concepts.



Technologies Used



\- Python – Data processing and transformation

\- Pandas – Data cleaning and manipulation

\- NumPy – Numerical operations

\- Jupyter Notebook – Development and execution

\- MySQL – Database management and data storage

\- SQL – Database creation and queries

\- CSV \& Excel – Input data sources



Project Structure



```text

ETL-Data-Pipeline/

│

├── ETL\_DB.sql

├── proj2-ETL.ipynb

├── products\_data.csv

├── users\_data.csv

├── orders\_data.csv

├── payments\_data.xlsx

├── reviews\_data.xlsx

│

└── README.md

```



ETL Workflow



1\. Extract



\- Imported data from CSV files.

\- Read Excel files using Pandas.

\- Loaded data into Python DataFrames.

\- Worked with multiple datasets such as products, users, orders, payments, and reviews.



2\. Transform



Performed data cleaning and transformation operations:



\- Handled missing values using `fillna()`.

\- Removed duplicate records.

\- Converted data types using `astype()` and `pd.to\_numeric()`.

\- Converted date columns using `pd.to\_datetime()`.

\- Cleaned and organized datasets.

\- Prepared structured data for database storage.



3\. Load



\- Created database and tables using MySQL.

\- Defined table structures and relationships.

\- Loaded structured data into database tables.

\- Used SQL to manage and organize the data.



Datasets Used



| Dataset | File Format |

|---|---|

| Products | CSV |

| Users | CSV |

| Orders | CSV |

| Payments | Excel |

| Reviews | Excel |



Key Skills Demonstrated



\- ETL Process (Extract, Transform, Load)

\- Data Cleaning and Preprocessing

\- Data Manipulation using Pandas

\- Handling CSV and Excel Files

\- Missing Value Treatment

\- Duplicate Data Removal

\- Data Type Conversion

\- MySQL Database Management

\- SQL Queries

\- Python Programming



How to Run This Project



Prerequisites



Install the following tools:



\- Python 3.x

\- Jupyter Notebook

\- MySQL Server

\- MySQL Workbench



Install Required Libraries



```bash

pip install pandas numpy openpyxl jupyter

```



Execution Steps



1\. Clone this repository:



```bash

git clone https://github.com/suraj-comp/ETL-Data-Pipeline.git

```



2\. Navigate to the project folder:



```bash

cd ETL-Data-Pipeline

```



3\. Open Jupyter Notebook:



```bash

jupyter notebook

```



4\. Open `proj2-ETL.ipynb`.



5\. Execute the notebook cells step by step.



6\. Execute `ETL\_DB.sql` in MySQL Workbench to create the database and tables.



Learning Outcomes



Through this project, I gained practical experience in:



\- Understanding the complete ETL workflow.

\- Extracting data from different file formats.

\- Cleaning and transforming raw datasets.

\- Working with Python Pandas.

\- Integrating Python data processing with MySQL.

\- Organizing structured data for further analysis.



Author



Suraj Harankar



\- GitHub: \[suraj-comp](https://github.com/suraj-comp)

\- LinkedIn: \[Suraj Harankar](https://linkedin.com/in/suraj-harankar)



\---



⭐ If you find this project useful, feel free to explore the repository!

