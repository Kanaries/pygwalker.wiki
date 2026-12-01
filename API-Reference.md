## Python API in 0.5.0.3

Import PyGWalker as `pyg`. In a notebook, keep the object returned by `pyg.walk` if you want to export chart images or use chart data in a later cell. In a Python script, the same call starts a local web server. [0.5.0.3 Python entry points](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/api/adapter.py)

| Call | When to use it |
| --- | --- |
| `pyg.walk(dataset, **options)` | Open the chart editor and data view. Jupyter returns a `PygWalker` instance. |
| `pyg.render(dataset, spec)` | Display charts from a saved configuration with filter controls. |
| `pyg.table(dataset)` | Open the data table to inspect fields and records. |
| `pyg.to_html(df, spec="")` | Return an embeddable HTML iframe string. The browser receives the data and can run the explorer without a Python session. |
| `pyg.component(dataset)` | Build a chart in Python with methods such as `.bar().encode(...)` or `.line().encode(...)`. |
| `pyg.FieldSpec(fname=..., ...)` | Override how PyGWalker interprets or labels one column. Pass a list of these objects to `field_specs`. |

### Open the explorer

Store IDs are categories even when the source column contains integers. Tell PyGWalker how to treat those IDs with a field specification.

```python
import pandas as pd
import pygwalker as pyg

df = pd.DataFrame({
    "store_id": [101, 102, 101],
    "revenue": [120.0, 95.0, 80.0],
})
walker = pyg.walk(
    df,
    field_specs=[
        pyg.FieldSpec(fname="store_id", semantic_type="nominal", analytic_type="dimension"),
        pyg.FieldSpec(fname="revenue", semantic_type="quantitative", analytic_type="measure"),
    ],
)
```

Drag `store_id` to the horizontal axis and `revenue` to the vertical axis. Choose Sum for revenue to see totals of 200 for store 101 and 95 for store 102.

### Options for walk

| Option | Default in 0.5.0.3 | Meaning |
| --- | --- | --- |
| `dataset` | Required | A pandas, Polars, Modin or Spark dataframe, a database `Connector`, or a Kanaries dataset ID. Read a local CSV into a dataframe first. |
| `spec` | `""` | Start with an empty editor. Supply a local JSON filename to save and reopen charts, or pass a JSON string to load an existing configuration. URLs and Kanaries config references are also supported. |
| `field_specs` | `None` | Infer field types from the data. Override individual columns with `FieldSpec`. Use `display_as` for a display label. |
| `default_tab` | `"vis"` | Use `"vis"` for the editor or `"data"` for the data view. |
| `appearance` | `"media"` | Follow the system color scheme or choose `"light"` or `"dark"`. |
| `theme_key` | `"g2"` | Choose the chart theme. Other keys are `"vega"` and `"streamlit"`. |
| `kernel_computation` | `None` | Choose automatically for dataframes. Set to `True` to run chart queries in Python or `False` to compute in the browser. Notebook database connectors use the backend. |
| `cloud_computation` | `False` | Set to `True` to upload the dataset to Kanaries Cloud for computation. |
| `show_cloud_tool` | `True` | Show the cloud tools when the privacy setting permits them. Set to `False` to hide them. |
| `kanaries_api_key` | `""` | Supply a credential for Kanaries Cloud operations. |
| `gid` | `None` | Let PyGWalker generate an ID for the explorer, or supply an integer or string. |
| `env` | `"JupyterWidget"` | Notebook display transport. Calling `walk` without an explicit transport works across the two versions on this page. |

### Build a chart in Python

Install the export extra for chart definitions that Python converts to HTML.

```bash
python -m pip install "pygwalker[export]"
```

With the dataframe above, run this in a notebook cell. The final expression displays a bar chart.

```python
chart = pyg.component(df).bar().encode(x="store_id", y="SUM(revenue)")
chart
```

Use `chart.to_html()` to get the single chart as a string. For a table or a filterable view of saved charts, the HTML module also provides `to_table_html(df)` and `to_render_html(df, spec)`. [Component API](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/api/component.py) · [HTML API](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/api/html.py)

## Development version 0.6.0rc0

The following APIs are in the repository's 0.6 development version. Check `pyg.__version__` in your notebook before using these examples. [0.6 release notes](https://github.com/Kanaries/pygwalker/blob/main/docs/RELEASE_0_6.md)

| API | Use |
| --- | --- |
| `pyg.Walker(dataset, ...)` | Configure an explorer once, then call `.show()` in a notebook or a script. `.to_streamlit()` creates a Streamlit renderer from the constructor settings. |
| `computation="auto"` | Let PyGWalker select a backend. Set `"browser"` for in-browser queries, `"kernel"` for live Python queries, or `"cloud"` to upload the data and query it in Kanaries Cloud. This option replaces the legacy computation flags. |
| `spec_path="stores.json"` | Use a local file for chart definitions. Supply either `spec_path` or `spec` in a call. |
| `pyarrow.Table` | Pass an Arrow table directly as the dataset. |
| `walker.to_code(dataset_name="df")` | Return Python code that opens the chart definitions last synchronized to the kernel. Run it after defining the named dataframe. |
| `pyg.spec.migrate(spec)` | Read an older specification and return a dictionary in the current schema. |

```python
w = pyg.Walker(df, spec_path="stores.json", computation="browser")
w.show()
```

After saving the chart in the editor, use `w.to_html()` for an iframe or `w.to_html_without_iframe()` for the HTML document. Both need browser computation. For a live notebook session you can use `computation="kernel"` and keep Python running while you explore. Notebook calls to `pyg.walk` and the default `w.show()` now use anywidget. [Walker implementation](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/api/walker.py) · [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)
