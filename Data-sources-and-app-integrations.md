## Choose a dataset

| Input | PyGWalker 0.5.0.3 | 0.6 development version |
| --- | --- | --- |
| pandas dataframe | Pass `df` to `pyg.walk(df)`. | Same. |
| Polars dataframe | Install `pygwalker[polars]`. Pass a `polars.DataFrame`. | Same. |
| PyArrow table | Convert it first with `pyg.walk(table.to_pandas())`. | Pass a `pyarrow.Table` directly. |
| Modin or Spark dataframe | Pass a `modin.pandas.DataFrame` or `pyspark.sql.DataFrame` from your existing runtime. For an expensive Spark transformation, cache the dataframe before exploring it. | Same. |
| SQL query | Pass a `Connector` with a SQLAlchemy URL and a `SELECT`, or construct it from an existing SQLAlchemy engine or connection. | Same. |
| Kanaries Cloud dataset | Pass the dataset ID string and configure the API key for an account that can access it. | Same. |

A string in the dataset position identifies a cloud dataset. Read local files with your dataframe library first, for example `pyg.walk(pd.read_csv("sales.csv"))`. `spec` describes charts and occupies a separate argument. [Stable input types](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/services/data_parsers.py) · [Development input types](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/services/data_parsers.py)

## Choose where chart queries run

With a small dataframe the browser can filter and aggregate its rows. Kernel computation lets Python answer each chart query as you interact. For example, PyGWalker can query a dataframe with DuckDB, query a Spark dataframe with Spark SQL, or run the chart query against your database through a `Connector`.

| Notebook workflow | PyGWalker 0.5.0.3 | 0.6 development version |
| --- | --- | --- |
| Use the default for this dataset | `pyg.walk(df)` | `pyg.walk(df)` |
| Calculate in the browser | `pyg.walk(df, kernel_computation=False)` | `pyg.walk(df, computation="browser")` |
| Calculate in the Python kernel | `pyg.walk(df, kernel_computation=True)` | `pyg.walk(df, computation="kernel")` |
| Query an existing SQL view | `pyg.walk(source)` with a `Connector` | Same. |
| Upload a dataframe for Kanaries Cloud computation | `pyg.walk(df, cloud_computation=True)` with an API key | `pyg.walk(df, computation="cloud")` with an API key |

In Jupyter the default for a dataframe depends on its size. An SQL connector uses the kernel by default. For a standalone HTML file with a dataframe, use `pyg.to_html(df)`. The browser receives the embedded data and the file can be opened after the Python process exits. [API reference](https://github.com/Kanaries/pygwalker/wiki/API-Reference) · [DuckDB guide](https://github.com/Kanaries/pygwalker/wiki/PyGWalker-with-DuckDB) · [Snowflake guide](https://github.com/Kanaries/pygwalker/wiki/PyGWalker-with-Snowflake)

## Put the explorer in an application

| Environment | Entry point | How to display it |
| --- | --- | --- |
| Jupyter | `pyg.walk(df)` | Run in a notebook cell. |
| Jupyter widget layout | `from pygwalker.api.anywidget import walk` | Use `walk(df)` as a widget in an ipywidgets layout. [Widget adapter](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/api/anywidget.py) |
| Python script | `pyg.walk(df)` | Starts a local web server and opens the explorer in a browser. |
| Streamlit | `StreamlitRenderer(df)` | Call `.explorer()`, `.table()`, `.viewer()`, or `.chart(index)` in the app. [Streamlit guide](https://github.com/Kanaries/pygwalker/wiki/How-to-use-pygwalker-in-streamlit) |
| Gradio | `get_html_on_gradio(df)` | Pass the result to `gr.HTML` and register the data route when launching Gradio. [Gradio guide](https://github.com/Kanaries/pygwalker/wiki/Use-pygwalker-in-graido) |
| marimo | `from pygwalker.api.marimo import walk` | Install `marimo` alongside PyGWalker and use `walk(df)` as the cell output. Version 0.5.0.3 runs queries in the kernel. |
| Reflex | `from pygwalker.api.reflex import get_component` | Install `pygwalker[reflex]`, return `get_component(df)` from a page, and supply `register_pygwalker_api` from `pygwalker.communications.reflex_comm` as the app's `api_transformer`. [Reflex example](https://github.com/Kanaries/pygwalker/tree/v0.5.0.3/examples/reflex_demo) |

On the 0.6 development branch, marimo also accepts an existing `pygwalker.Walker`. In Reflex, use a dataframe and `computation="browser"`. [marimo adapter](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/api/marimo.py) · [Reflex adapter](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/api/reflex.py)
