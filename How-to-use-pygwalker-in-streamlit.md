Use `StreamlitRenderer` to put the chart editor, a data table, or a saved chart in a Streamlit app. PyGWalker 0.5.0.3 registers its data route on Streamlit's Tornado server. The example below uses Streamlit 1.50.0, which includes that server. [Streamlit 1.50.0 server](https://github.com/streamlit/streamlit/blob/1.50.0/lib/streamlit/web/server/server.py)

```sh
python -m pip install "pygwalker[streamlit]==0.5.0.3" "streamlit==1.50.0"
```

Save this as `app.py`. The app uses a fixed sample dataset, so all sessions can share the cached renderer across Streamlit reruns.

```python
import pandas as pd
import streamlit as st
from pygwalker.api.streamlit import StreamlitRenderer

st.set_page_config(page_title="Sales explorer", layout="wide")


@st.cache_resource
def sales_renderer():
    sales = pd.DataFrame({
        "region": ["East", "West", "East", "West"],
        "revenue": [120, 90, 45, 160],
    })
    return StreamlitRenderer(sales)


renderer = sales_renderer()
explore, rows = st.tabs(["Explore", "Rows"])
with explore:
    renderer.explorer()
with rows:
    renderer.table()
```

Start the app from the directory containing `app.py`.

```sh
python -m streamlit run app.py
```

## Display a saved chart

To author charts on 0.5.0.3, change the constructor to `StreamlitRenderer(sales, spec="sales.json", spec_io_mode="rw")`. Build a chart in the explorer and use its save control. The app process needs write access to that path.

To publish the saved charts, load the file with `StreamlitRenderer(sales, spec="sales.json")` and choose a display method.

| Call | Display |
| --- | --- |
| `renderer.viewer()` | Saved charts with filter controls. |
| `renderer.chart(0)` | The first chart in the spec. Indices start at zero. |
| `renderer.chart(0, size=(600, 350))` | The first chart at the given width and height in pixels. |
| `renderer.explorer(default_tab="data")` | The editor with the data tab open. |

Use distinct `key=` values when mounting the same method twice on one page. To supply an initial filter for a chart, use `PreFilter` with a field that appears in the saved spec.

```python
from pygwalker.api.streamlit import PreFilter

east = PreFilter(field="region", op="one of", value=["East"])
renderer.chart(0, key="east-sales", pre_filters=[east])
```

## Development version (0.6.0rc0 on main)

Use `spec_path="sales.json"` for a local file and `computation="kernel"` for server-side queries. If your application already owns a `pygwalker.Walker`, pass it to `StreamlitRenderer(walker)`. The development adapter supports Streamlit's Starlette server as well as Tornado. [Streamlit adapter](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/api/streamlit.py) · [Server registration](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/communications/streamlit_comm.py)
