# **SQLConnection and SQLManager Documentation**

## **Overview**

This repository contains two primary classes:
- **SQLConnection**: Responsible for connecting to a MySQL database.
- **SQLManager**: Manages database operations such as creating tables, inserting data, and handling metadata related to crawled data.

Both classes use SQLAlchemy for database interaction and logging for tracking operations.

## **Table of Contents**
- [SQLConnection Class](#sqlconnection-class)
  - [Methods](#methods)
  - [Example Usage](#example-usage)
- [SQLManager Class](#sqlmanager-class)
  - [Methods](#methods-1)
  - [Example Usage](#example-usage-1)

---

## **SQLConnection Class**

### **Overview**
The `SQLConnection` class is responsible for loading the database configuration from a YAML file and establishing a connection to the MySQL database.

### **Methods**

#### `__init__(self, config_path="config.yaml")`
- **Description**: Initializes the connection by loading the configuration from a specified YAML file (default is `config.yaml`).
- **Parameters**: 
  - `config_path`: Path to the configuration file (YAML format).
  
#### `load_config(self, config_path)`
- **Description**: Loads the configuration file that contains database connection details.
- **Parameters**: 
  - `config_path`: Path to the configuration file.
- **Returns**: A dictionary containing the database connection settings.

#### `get_db_engine(self)`
- **Description**: Creates a connection engine using the database credentials from the configuration file.
- **Returns**: An SQLAlchemy engine object.

#### `get_db_connection(self)`
- **Description**: Establishes a connection to the database and returns the connection object.
- **Returns**: An active database connection.

### **Example Usage**

```python
from src.etl.SQLConnection import SQLConnection

# Initialize connection
connection = SQLConnection()

# Get database engine
engine = connection.get_db_engine()

# Get database connection
conn = connection.get_db_connection()
```

---

## **SQLManager Class**

### **Overview**
The `SQLManager` class interacts with the database for creating tables, inserting data, and managing metadata related to crawled data.

### **Methods**

#### `__init__(self)`
- **Description**: Initializes the `SQLManager` by fetching the database engine from the `SQLConnection` class.

#### `check_table_exists(self, table_name)`
- **Description**: Checks if a table exists in the database.
- **Parameters**: 
  - `table_name`: The name of the table to check.
- **Returns**: `True` if the table exists, `False` otherwise.

#### `create_metadata_table(self, table_name="crawl_metadata")`
- **Description**: Creates a metadata table to store information about the last crawl date.
- **Parameters**: 
  - `table_name`: Name of the metadata table (default is `crawl_metadata`).
- **Returns**: `True` if the table was created or already exists, `False` if there was an error.

#### `update_metadata_table(self, last_crawl_date, table_name="crawl_metadata")`
- **Description**: Updates the metadata table with the last crawl date.
- **Parameters**:
  - `last_crawl_date`: The date of the last crawl.
  - `table_name`: Name of the metadata table (default is `crawl_metadata`).
- **Returns**: `True` if the date was updated, `False` if there was an error.

#### `fetch_last_crawl_date(self, table_name="crawl_metadata")`
- **Description**: Fetches the last crawl date from the metadata table.
- **Parameters**: 
  - `table_name`: Name of the metadata table (default is `crawl_metadata`).
- **Returns**: The latest crawl date or `None` if no data is found.

#### `create_table_from_df(self, df, table_name)`
- **Description**: Creates a table in the database based on the structure of a given DataFrame.
- **Parameters**:
  - `df`: The DataFrame to create the table from.
  - `table_name`: The name of the table to create.
- **Returns**: `True` if the table is created successfully, `False` if there was an error.

#### `insert_data_from_df(self, df, table_name, chunksize=1000)`
- **Description**: Inserts data from a DataFrame into a database table.
- **Parameters**:
  - `df`: The DataFrame containing the data to insert.
  - `table_name`: The name of the table to insert data into.
  - `chunksize`: The number of rows to insert at once.
- **Returns**: `True` if the data is inserted successfully, `False` if there was an error.

#### `close_connection(self)`
- **Description**: Closes the database connection.
- **Returns**: None.

### **Example Usage**

```python
from SQLManager import SQLManager
import pandas as pd

# Sample DataFrame
df = pd.DataFrame({
    "id": [1, 2, 3, 4, 5],
    "name": ["Alice", "Bob", "Charlie", "Pudding", "Cake"],
    "salary": [1000.5, 1500.75, 2000.0, 2012.3, 20110.2],
    "is_active": [True, False, True, False, True],
    "hire_date": pd.to_datetime([
        "2020-01-01", "2019-05-15", "2018-07-30",
        "2021-02-10", "2011-01-20"
    ])
})

# Initialize SQLManager
manager = SQLManager()

# Create table from DataFrame
manager.create_table_from_df(df, table_name="employees")

# Insert data from DataFrame
manager.insert_data_from_df(df, table_name="employees")

# Create metadata table
manager.create_metadata_table()

# Update metadata table
manager.update_metadata_table("2001-01-23")

# Fetch the last crawl date
last_crawl = manager.fetch_last_crawl_date()
print(f"Last crawl date: {last_crawl}")

# Check if the metadata table exists
if manager.check_table_exists("crawl_metadata"):
    print("Metadata table exists.")
```
## Rollback Workflow
### Rollback within an operation group
**1. Open a Global Connection and Transaction**
* Use a single connection and start a transaction.
* Pass the connection and transaction to all operations.

**2. Execute Each Operation**
* Each operation uses the shared connection and transaction.
* If an operation fails, it raises an exception, which triggers the rollback of the global transaction.

**3. Commit or Rollback**
* If all operations succeed, commit the transaction.
* If any operation fails, rollback the entire transaction to revert all changes made by the previous successful operations.
### Rollback between groups
---

## **Conclusion**

The `SQLConnection` and `SQLManager` classes simplify the process of connecting to and managing a MySQL database. The SQLManager provides convenient methods to create tables, insert data, and manage metadata, making it easy to handle database operations efficiently.
