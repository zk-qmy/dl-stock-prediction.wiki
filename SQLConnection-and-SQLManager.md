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
- **Raises**:
  - `CustomException` for file-related or YAML errors.
  
#### `load_config(self, config_path)`
- **Description**: Loads the configuration file that contains database connection details.
- **Parameters**: 
  - `config_path`: Path to the configuration file.
- **Returns**: A dictionary containing the database connection settings.
- **Raises**:
  - `CustomException` for file not found or YAML parsing issues.

#### `get_db_engine(self)`
- **Description**: Creates a connection engine using the database credentials from the configuration file.
- **Returns**: An SQLAlchemy engine object.
- **Raises**:
  - `CustomException` for SQLAlchemy connection issues.

#### `get_db_connection(self)`
- **Description**: Establishes a connection to the database and returns the connection object.
- **Returns**: An active database connection.
- **Raises**:
  - `CustomException` for connection failures.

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

#### `check_table_exists(self, conn, table_name)`
- **Description**: Checks if a table exists in the database.
- **Parameters**: 
  - `conn`: Database connection object
  - `table_name`: The name of the table to check.
- **Returns**: `True` if the table exists, `False` otherwise.

#### `check_empty_table(self, conn, table_name)`
- **Description**: Checks if a table is empty.
- **Parameters**:
  - `conn`: Database connection object.
  - `table_name`: Name of the table to check.
- **Returns**: Row count of the table.

#### `truncate_table(self, conn, table_name)`
- **Description**: Deletes all data from a table without dropping it.
- **Parameters**:
  - `conn`: Database connection object.
  - `table_name`: Name of the table to check.

#### `create_table_like(self, conn, output_table, source_table)`
- **Description**: Creates a new table with the same schema as an existing table.
- **Parameters**:
  - `conn`: Database connection object.
  - `output_table`: Name of the new table.
  - `source_table`: Name of the source table.

#### `create_metadata_table(self, meta_table_name)`
- **Description**: Creates a metadata table to store information about the last crawl date.
- **Parameters**: 
  - `meta_table_name`: Name of the metadata table.

#### `update_metadata_table(self, conn, last_crawl_date, meta_table_name)`
- **Description**: Updates the metadata table with the last crawl date.
- **Parameters**:
  - `conn`: Database connection object.
  - `last_crawl_date`: The date of the last crawl.
  - `table_name`: Name of the metadata table.

#### `fetch_last_crawl_date(self, meta_table_name)`
- **Description**: Fetches the last crawl date from the metadata table.
- **Parameters**: 
  - `meta_table_name`: Name of the metadata table.
- **Returns**: The latest crawl date or `None` if no data is found.

#### `create_table_from_df(self, conn, df, table_name)`
- **Description**: Creates a table in the database based on the structure of a given DataFrame.
- **Parameters**:
  - `conn`: Database connection object.
  - `df`: Pandas DataFrame to create the table from.
  - `table_name`: The name of the table to create.

#### `insert_data_from_df(self, df, table_name, chunksize=1000)`
- **Description**: Inserts data from a DataFrame into a database table.
- **Parameters**:
  - `conn`: Database connection object.
  - `df`: Pandas DataFrame containing the data to insert.
  - `table_name`: The name of the table to insert data into.
  - `chunksize`: The number of rows to insert at once. Default is 1000.
#### `upsert_data_from_table_to_table(self, conn, input_table_name, destination_table_name)`
- **Description**: Merges data from one table into another, inserting new records or updating existing ones.
- **Parameters**:
  - `conn`: Database connection object.
  - `input_table_name`: Source table name.
  - `destination_table_name`: Target table name.

#### `close_connection(self)`
- **Description**: Closes the database connection.
- **Returns**: None.

### **Example Usage**

```python
from SQLManager import SQLManager
import pandas as pd

if __name__ == "__main__":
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

    # New DataFrame for upsert
    df_new = pd.DataFrame({
        "id": [6],  # Note: '3' and '4' exist in the original, '6' is new
        "name": ["New Employee"],
        "salary": [3000.0],
        "is_active": [True],
        "hire_date": pd.to_datetime([
            "2023-11-15"
        ])
    })

    staging_table_name = "staging_employees"
    main_table_name = "main_employees"
    backup_table_name = "backup_employees"
    meta_table = "meta"
    manager = SQLManager()
    try:
        manager.run_group1_insert_raw_to_staging(df, staging_table_name)
        print("Done group 1")
        with manager.connection.connect() as connection:
            manager.create_table_like(
                connection, main_table_name, staging_table_name)
            manager.create_table_like(
                connection, backup_table_name, main_table_name)
            manager.create_metadata_table(connection, meta_table)
        manager.run_group2_insert_staging_to_main_n_backup(
            staging_table_name, main_table_name, backup_table_name)
        print("Done group 2")
        manager.run_group3_update_meta_n_clear_staging(
            "2021-12-03", meta_table_name=meta_table,
            staging_table_name=staging_table_name)
        print("Done processing!!!!!!")
    except CustomException as e:
        logging.error(e)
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
* Begin a separate transaction for each group.  
* If an operation within a group fails:  
  * Roll back only that group's transaction.   
* Example scenario:  
  * Group 1 succeeds: Results from Group 1 are committed.  
  * Group 2 fails: Group 2's operations are not committed. Raise an error to stop the program.
  * Group 3 remains unaffected.
---

## **Conclusion**

The `SQLConnection` and `SQLManager` classes simplify the process of connecting to and managing a MySQL database. The SQLManager provides convenient methods to create tables, insert data, and manage metadata, making it easy to handle database operations efficiently.
