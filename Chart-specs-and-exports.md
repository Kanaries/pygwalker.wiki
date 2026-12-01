A PyGWalker spec records the fields, filters, aggregations and layout of your charts. Reopen a spec with a dataframe that has the columns the charts use. To share an explorer that a reader can open without Python, export HTML with the dataframe embedded.

## Save a spec in a notebook

On 0.5.0.3, start the editor with a filename. The directory must already exist and be writable by the kernel.

```python
import pandas as pd
import pygwalker as pyg

df = pd.DataFrame({
    "region": ["East", "West", "East"],
    "sales": [100.0, 80.0, 40.0],
})
walker = pyg.walk(df, spec="sales.json")
```

Drag `region` to the horizontal axis and `sales` to the vertical axis. Set sales to Sum and choose a bar chart. Open **save** in the toolbar and click **save spec**. The kernel writes the chart definitions to `sales.json` in its working directory. Save again after editing.

Rerun the original cell to continue editing. To display the saved charts and their filters, run a separate cell.

```python
pyg.render(df, spec="sales.json")
```

To share the editable setup, include `sales.json` and the code or file that creates `df`. You can also open **export_code** in the explorer and copy the Python code into a notebook cell that runs after you load the data.

## Share an HTML explorer

With the same dataframe and saved spec, write the HTML string to disk. Recipients can open the file in a browser. It contains the dataframe rows you supplied, including columns outside the displayed chart.

```python
from pathlib import Path

html = pyg.to_html(df, spec="sales.json")
Path("sales-explorer.html").write_text(html, encoding="utf-8")
```

## Export one chart

In the live notebook editor, select the chart you want and click **save spec**. Then inspect `walker.chart_list` in another cell. It lists chart names with a saved image in this session. After restarting the kernel, open the chart and save again if the name is missing.

```python
name = walker.chart_list[0]  # With several charts, choose a name from walker.chart_list.
walker.save_chart_to_file(name, "sales.png", save_type="png")
walker.display_chart(name, title="Sales by region")
```

| Result | Python call |
| --- | --- |
| PNG bytes from the saved image | `walker.export_chart_png(name)` |
| HTML string for a single chart | `walker.export_chart_html(name)` |
| SVG bytes when the saved chart contains SVG data | `walker.export_chart_svg(name)` |
| Chart file on disk | `walker.save_chart_to_file(name, path, save_type="png")`, with `"png"`, `"html"` or `"svg"` |

PNG and SVG export reuse the image captured by the frontend. If the frontend captured a PNG, use the chart toolbar's SVG download to request a vector image directly. HTML previews use the saved chart definition and workflow to query the data. [0.5.0.3 chart export methods](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/api/pygwalker.py)

## Use chart data in Python

Click **export_dataframe** in the live explorer's chart toolbar. After the success message, run this cell to see the chart query result, including its filters and aggregations.

```python
chart_rows = walker.last_exported_dataframe
chart_rows.head()
```

Run the export again after changing a filter or aggregation. [Export chart data to a dataframe](https://github.com/Kanaries/pygwalker/wiki/How-to-export-your-current-chart-data-to-a-dataframe%3F)

## Work with specs on 0.6.0rc0 (development)

Use `spec_path` for a local file. In a live notebook, save your edits before exporting code so Python has the current chart definitions.

```python
w = pyg.Walker(df, spec_path="sales.json", computation="browser")
w.show()
```

After **save spec**, run the following in a new cell. The generated script expects a dataframe named `df`.

```python
print(w.to_code(dataset_name="df"))
```

To migrate an existing spec, pass its path, JSON string, dictionary or list to `pyg.spec.migrate`. The function returns a dictionary. Choose an output file to persist the result.

```python
import json
from pathlib import Path

updated = pyg.spec.migrate("sales.json")
Path("sales-migrated.json").write_text(json.dumps(updated, indent=2), encoding="utf-8")
```

[0.6 spec migration](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/spec.py) · [Python API reference](https://github.com/Kanaries/pygwalker/wiki/API-Reference)
