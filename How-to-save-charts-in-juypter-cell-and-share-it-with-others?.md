In Jupyter, pass a filename when you open the editor. On PyGWalker 0.5.0.3, run this cell after creating your dataframe `df`.

```python
import pygwalker as pyg

walker = pyg.walk(df, spec="my-charts.json")
```

Build a chart, open **save** in the toolbar and click **save spec**. Rerun the cell to reopen the editor. To show the saved charts in another cell, call `pyg.render(df, spec="my-charts.json")`.

When you share the notebook, include the JSON file and the data or code that recreates `df`. For a notebook with the spec inline, open **export_code** in the explorer, choose the Python tab and copy the code into a cell after the one that loads `df`.

On the 0.6.0rc0 development version you can pass `spec_path="my-charts.json"` and call `walker.to_code(dataset_name="df")` after saving. For HTML and image exports, follow the worked sales example. [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)
