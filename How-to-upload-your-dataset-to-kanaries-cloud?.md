### Upload a dataframe with its chart

Open the dataframe in a notebook with `pyg.walk(df, show_cloud_tool=True)`. In the explorer's save menu, choose **upload chart**. PyGWalker uploads the dataframe as Parquet and creates a chart that uses it. The upload includes the source rows and columns, even when the chart shows an aggregate or a filtered subset. Pass only the data you intend to upload. [Chart upload steps](https://github.com/Kanaries/pygwalker/wiki/How-to-upload-your-pygwalker-charts-to-kanaries-cloud-and-share-others%3F)

On 0.5.0.3, the standalone `create_cloud_dataset(df)` helper raises a `TypeError` when inferring fields for a pandas dataframe. Use the explorer upload described above for that release.

### Register a database query

For a database accessible to Kanaries Cloud, the standalone helper accepts a `Connector` and returns a dataset ID. Set `DATABASE_URL` to a SQLAlchemy connection URL for your database and `KANARIES_API_KEY` to your workspace key. Replace the query with the fields you want to share.

```python
import os
from pygwalker.api.kanaries_cloud import create_cloud_dataset
from pygwalker.data_parsers.database_parser import Connector

orders = Connector(os.environ["DATABASE_URL"], "SELECT region, revenue FROM orders")
dataset_id = create_cloud_dataset(
    orders,
    name="Regional revenue",
    is_public=False,
    kanaries_api_key=os.environ["KANARIES_API_KEY"],
)
```

PyGWalker sends the view SQL and reuses or creates a cloud data source. When creating one, it sends the connector's URL and database type. Use a database account with access to the data you want the service to query. [Dataset upload implementation](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/services/cloud_service.py)
