In a live Jupyter notebook, keep the object returned by `pyg.walk`. In this example, two East-region transactions should produce a single row totaling 140 when you group by region and sum sales.

```python
import pandas as pd
import pygwalker as pyg

df = pd.DataFrame({"region": ["East", "West", "East"], "sales": [100.0, 80.0, 40.0]})
walker = pyg.walk(df)
```

1. Drag `region` to **X-Axis** and `sales` to **Y-Axis**. Choose Sum for sales.
2. Click **export_dataframe** in the chart toolbar. Wait for the success message.
3. In the next cell, read the pandas dataframe that the kernel just created.

```python
chart_rows = walker.last_exported_dataframe
chart_rows
```

Before the first export, the property is `None`. Each export replaces the value for that explorer. Assign the result to a variable to keep it while you explore another grouping.

If you opened the widget without assigning it to a variable, use `pyg.GlobalVarManager.last_exported_dataframe` to read the last export across explorers in the same Python process. [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)
