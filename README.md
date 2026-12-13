# Azure Databricks PySpark Code

Hands-on PySpark notebooks built and run on **Azure Databricks**. The notebooks walk through the core PySpark DataFrame API, from reading data and defining schemas to transformations, joins, window functions, UDFs, writing data and Spark SQL, using the BigMart Sales dataset.

## Tech Stack

- Azure Databricks
- Apache Spark / PySpark
- Spark SQL
- Delta / Parquet / CSV / JSON file formats
- Git integration (Databricks Git folders + GitHub)

## Repository Structure

```
.
├── Files/                  # Sample datasets used by the notebooks
│   ├── BigMart Sales.csv   # Retail sales data (~8.5K rows)
│   └── drivers.json        # Sample JSON data
├── PySpark Code/           # Databricks notebooks
│   ├── Tutorial.ipynb      # Core PySpark: reading, transformations, joins, windows, UDFs, writing, Spark SQL
│   ├── Tutorial_1.ipynb
│   ├── Tutorial_2.ipynb
│   └── Tutorial_3.ipynb
└── README.md
```

## What's Covered in `Tutorial.ipynb`

### 1. Data Reading
- Read JSON and CSV with `spark.read.format(...)` and options (`inferSchema`, `header`, `multiLine`)
- Browse storage with `dbutils.fs.ls`

### 2. Schema Definition
- Inspect schemas with `printSchema()`
- Define schemas with a **DDL string**
- Define schemas with **`StructType` / `StructField`**

### 3. Transformations
| Topic | Functions used |
|---|---|
| Select and rename | `select`, `alias`, `withColumnRenamed` |
| Filtering | `filter` with `&`, `isNull`, `isin` |
| Column operations | `withColumn`, `lit`, `regexp_replace`, `cast` |
| Sorting and limiting | `sort` (asc/desc, multi-column), `limit` |
| Cleaning | `drop`, `dropDuplicates`, `distinct` |
| Combining DataFrames | `union`, `unionByName` |
| String functions | `upper`, `split` (with indexing), `explode` |
| Date functions | `current_date`, `date_add`, `date_sub`, `datediff`, `date_format` |
| Null handling | `dropna` (all / any / subset), `fillna` |

### 4. Aggregations and Reshaping
- `groupBy` with multiple aggregation scenarios
- `collect_list`
- `pivot`
- `when` / `otherwise` conditional logic

### 5. Joins
- Inner, Left and Anti joins

### 6. Window Functions
- `row_number()`
- `rank()` vs `dense_rank()`
- Cumulative sum

### 7. User Defined Functions (UDF)
- Creating a Python function and registering it as a UDF

### 8. Data Writing
- Write to **CSV** and **Parquet**
- Write modes: `append`, `overwrite`, `error`, `ignore`
- Save as a table

### 9. Spark SQL
- Register DataFrames with `createTempView` and query them using SQL

## Dataset

**BigMart Sales** is a retail dataset with item attributes (identifier, weight, fat content, visibility, type, MRP) and outlet attributes (identifier, establishment year, size, location type, outlet type) along with `Item_Outlet_Sales`.

`drivers.json` is a small JSON file used to demonstrate JSON reading.

## How to Run

1. Clone this repo into Databricks (**Workspace → Create → Git folder**) or import the notebooks manually.
2. Upload the files from `Files/` to your Databricks workspace storage. The notebooks read from `/FileStore/tables/`, so upload them there, or update the paths in the notebooks to match your location.
3. Make sure the CSV file name matches the one in the notebook (`BigMart_Sales.csv`).
4. Attach the notebook to a cluster (or serverless compute) and run the cells in order.
