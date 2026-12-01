Use a `Connector` to explore the result of a Snowflake query in a Jupyter notebook. PyGWalker samples the result to identify fields, then sends chart queries to Snowflake as you explore.

## Set up the driver

The PyGWalker 0.5.0.3 `snowflake` extra pins SQLAlchemy 1.4.49, snowflake-sqlalchemy 1.5.0 and PyArrow 10.0.1. In a Python 3.10 environment, use NumPy 1.x with that PyArrow wheel. [Package dependencies](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pyproject.toml)

```sh
python -m pip install "pygwalker[snowflake]==0.5.0.3" "numpy<2"
```

Set `SNOWFLAKE_SQLALCHEMY_URL` in the notebook environment to your connection URL. Include a warehouse and a role with read access to the data you want to chart. For authentication options and URL syntax, see [Snowflake SQLAlchemy](https://docs.snowflake.com/en/developer-guide/sqlalchemy/sqlalchemy).

## Explore orders

The example uses the `ORDERS` table in Snowflake's sample database. Replace the query with a `SELECT` on a table or view that your role can read.

```python
import os
import pygwalker as pyg
from pygwalker.data_parsers.database_parser import Connector

orders = Connector(
    os.environ["SNOWFLAKE_SQLALCHEMY_URL"],
    """
    SELECT O_ORDERDATE AS order_date,
           O_ORDERSTATUS AS order_status,
           O_TOTALPRICE AS total_price
    FROM SNOWFLAKE_SAMPLE_DATA.TPCH_SF1.ORDERS
    """,
)
walker = pyg.walk(orders)
```

Put order status on the horizontal axis and total price on the vertical axis to compare totals. When joining tables, give each selected column a distinct name. If the notebook already has a SQLAlchemy engine, pass it to `Connector.from_sqlalchemy_engine(engine, view_sql)`. [Connector implementation](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/data_parsers/database_parser.py)
