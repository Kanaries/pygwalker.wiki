PyGWalker can use DuckDB in two ways. For a pandas or Polars dataframe, ask PyGWalker to run chart queries in Python. To explore data already in DuckDB, give PyGWalker a SQLAlchemy connection and a query that defines the rows and columns for the chart.

## Query a dataframe

The PyGWalker installation includes DuckDB. In a notebook running 0.5.0.3, pass `kernel_computation=True` to run aggregations in the kernel. On the 0.6 development version, use `computation="kernel"`.

```python
import pandas as pd
import pygwalker as pyg

sales = pd.DataFrame({
    "region": ["East", "West", "East", "West"],
    "revenue": [120, 90, 45, 160],
})
walker = pyg.walk(sales, kernel_computation=True)
```

## Explore a DuckDB database

Install the SQLAlchemy dialect alongside PyGWalker. [DuckDB SQLAlchemy driver](https://github.com/Mause/duckdb_engine)

```sh
python -m pip install pygwalker duckdb-engine
```

Run this cell in a notebook. The temporary table belongs to the open connection. `Connector.from_sqlalchemy_connection()` reuses that connection for chart queries in both 0.5.0.3 and the 0.6 development version.

```python
import pygwalker as pyg
from sqlalchemy import create_engine, text
from pygwalker.data_parsers.database_parser import Connector

engine = create_engine("duckdb:///:memory:")
connection = engine.connect()
connection.execute(text("""
    CREATE TEMP TABLE sales AS
    SELECT * FROM (VALUES ('East', 120), ('West', 90), ('East', 45))
    AS orders(region, revenue)
"""))
source = Connector.from_sqlalchemy_connection(
    connection, "SELECT region, revenue FROM sales"
)
walker = pyg.walk(source)
```

Keep the connection open while using the chart. Run the following cell after you finish.

```python
connection.close()
engine.dispose()
```

For an existing file, `Connector("duckdb:///sales.duckdb", "SELECT region, revenue FROM sales")` opens `sales.duckdb` in the current directory. If your application already has a SQLAlchemy engine for that file, use `Connector.from_sqlalchemy_engine(engine, view_sql)`. [Connector API in 0.5.0.3](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/data_parsers/database_parser.py)
