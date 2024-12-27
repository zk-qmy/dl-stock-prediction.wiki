# Crawler Class Documentation

## Overview

The `Crawler` class is designed to crawl historical stock data for companies listed on the Vietnamese stock exchange. It retrieves stock data for a given time period and stores it in a staging table. The crawling process can start from a specific ticker symbol, and it handles date formatting, error handling, and database operations.

---
# Table of Contents

1. [Overview](#overview)
2. [Class: Crawler](#class-crawler)
3. [Example Usage](#example-usage)
4. [Error Handling](#error-handling)
5. [Notes](#notes)
6. [Dependencies](#dependencies)

---

## Class: `Crawler`

### Methods

#### 1. `__init__(self)`
**Description:**  
Initializes the `Crawler` class, setting up the SQL manager.

**Example:**  
```python
crawler = Crawler()
```

---

#### 2. `get_last_crawl_date(self, meta_table_name)`
**Description:**  
Fetches the last crawl date from the specified meta table.

**Parameters:**  
- `meta_table_name`: `str`  
  The name of the meta table to fetch the last crawl date from.

**Returns:**  
- `str`: The last crawl date in 'YYYY-MM-DD' format, or the default date `"2000-01-01"` if no date is found.

**Raises:**  
- `CustomException`: If an error occurs while fetching the last crawl date from the database.

**Example:**  
```python
last_crawl_date = crawler.get_last_crawl_date("meta_table")
```

---

#### 3. `get_company_tickers(self, start_ticker="all")`
**Description:**  
Fetches a list of company tickers and their associated exchange codes. The list can be filtered to start from a specific ticker symbol.

**Parameters:**  
- `start_ticker`: `str`, optional (default: `"all"`)  
  The ticker symbol to start crawling from. If `"all"` is provided, the function returns all tickers. Otherwise, it returns tickers starting from the specified symbol.

**Returns:**  
- `list`: A list of tuples containing ticker symbols and their corresponding exchange codes.

**Example:**  
```python
tickers = crawler.get_company_tickers("AAPL")
```

---

#### 4. `crawl_raw_historical_vn(self, staging_table_name, meta_table_name, start_ticker="all")`
**Description:**  
Crawls historical stock data from a given start date to the current date for companies listed on the stock exchange. The data is inserted into a staging table. The crawl can start from a specific ticker symbol.

**Parameters:**  
- `staging_table_name`: `str`  
  The name of the staging table to insert the crawled data into.

- `meta_table_name`: `str`  
  The name of the meta table from which the last crawl date is fetched.

- `start_ticker`: `str`, optional (default: `"all"`)  
  The ticker symbol to start crawling from. If `"all"` is provided, crawling starts from the first ticker. Otherwise, it starts from the specified ticker.

**Returns:**  
- `str`: The end date of the crawl in 'YYYY-MM-DD' format (current date).

**Raises:**  
- `CustomException`: If an error occurs while fetching data or inserting it into the database.

**Example:**  
```python
end_date = crawler.crawl_raw_historical_vn("staging_table", "meta_table", "AAPL")
```

---

## Example Usage

```python
if __name__ == "__main__":
    try:
        CRAWLER = Crawler()
        # Crawl historical stock data for a specific ticker
        CRAWLER.crawl_raw_historical_vn("test_staging", "test_meta", start_ticker="VES")
    except Exception as e:
        logging.error(f"Unexpected error: {e}")
```

---

## Error Handling

- **`CustomException`**: The `Crawler` class uses a custom exception class (`CustomException`) to handle errors, particularly when fetching data from the database or inserting crawled data into the staging table.
  
  **Example:**  
  ```python
  raise CustomException(f"Error processing historical data for {company_tickers[i]}: {e}", sys)
  ```

---

## Notes

- The method `crawl_raw_historical_vn` is responsible for managing the crawl process, including determining the date range, fetching historical data, and inserting the data into the database. The function fetches data from a given starting ticker symbol and processes it in a loop for each company.
- The crawler uses the `listing_companies` function from the `vnstock` package to get the list of tickers and company exchange codes.
- The `get_last_crawl_date` method ensures that the crawler starts from the last successful crawl date.
- The method `get_company_tickers` returns a list of company tickers and exchanges, allowing the crawl to start from any ticker in the list.

---

## Dependencies

- `pandas`: For handling and processing stock historical data.
- `datetime`: For working with date and time, used to calculate the date range for crawling.
- `vnstock`: A third-party library used to fetch the list of companies and their historical stock data.
- `src.Logger`: For logging information and errors during the crawling process.
- `src.Exception`: Contains the `CustomException` used to handle errors.
- `src.etl.SQLManager`: Manages SQL operations, including inserting crawled data into the staging table and fetching the last crawl date.