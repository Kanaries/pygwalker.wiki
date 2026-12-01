## Install in your notebook

Run this in a Jupyter cell to install the version used in this example. Restart the kernel if you have already imported PyGWalker in this session.

```python
%pip install pygwalker==0.5.0.3
```

## Plot sales by region

Run the following cell in a directory where you can write files. PyGWalker opens its explorer beneath the cell and uses `sales-charts.json` to store the chart layout.

```python
import pandas as pd
import pygwalker as pyg

sales = pd.DataFrame({
    "region": ["East", "West", "East", "West"],
    "revenue": [120.0, 100.0, 90.0, 60.0],
})
walker = pyg.walk(sales, spec="./sales-charts.json")
```

1. Drag `region` to **X-Axis** and `revenue` to **Y-Axis**.
2. In **Mark Type**, choose **Bar**. Check that the `revenue` field on the Y-axis shows **sum**. East totals 210 and West totals 160.
3. Open **Save** in the chart toolbar and choose **save spec**. Wait for the save confirmation.

## Reopen or share the chart

Rerun the cell to resume editing. To display the saved chart with its filters, run this in a new cell after saving.

```python
pyg.render(sales, spec="./sales-charts.json")
```

For a reader without a Python kernel, write an HTML file and open it in a browser. The file includes the dataframe rows, so choose data you intend to share.

```python
from pathlib import Path

html = pyg.to_html(sales, spec="./sales-charts.json")
Path("sales.html").write_text(html, encoding="utf-8")
```

In a Python script, `pyg.walk(sales)` opens the explorer on a local web server. To write HTML directly from a script, use the `to_html` example above with your dataframe and saved spec.

For named chart exports or a dataframe containing the plotted values, see [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports). For the new file-path and notebook APIs in the development version, see [Migrating to 0.6](https://github.com/Kanaries/pygwalker/wiki/Migrating-to-0.6).
