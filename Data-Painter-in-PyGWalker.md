Data Painter lets you label points by brushing a chart. For example, you can mark a cluster of unusually long trips and use the label to filter the view.

```python
import pandas as pd
import pygwalker as pyg

trips = pd.DataFrame({
    "distance_km": [2.0, 3.5, 4.0, 4.5, 11.5, 12.0],
    "duration_min": [8.0, 13.0, 14.0, 15.0, 52.0, 55.0],
})
walker = pyg.walk(trips)
```

1. Build a scatter plot with `distance_km` on the horizontal axis and `duration_min` on the vertical axis. Turn off aggregation to plot individual trips.
2. Open **Painter** in the chart controls, give a palette color the label `long trip`, and brush the two points at the upper right.
3. Save the paint edit. Use the new paint field to color the chart or filter it by label.

The labels belong to the chart's computed field. To work with the filtered result in Python, use the dataframe export action in the live notebook and read `walker.last_exported_dataframe`. To reproduce the painted chart later, save its spec. [Export chart data](https://github.com/Kanaries/pygwalker/wiki/How-to-export-your-current-chart-data-to-a-dataframe%3F) · [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)

The original walkthroughs show the brush in action. [Label a cluster](https://github.com/Kanaries/pygwalker/assets/22167673/a3d21b67-e9cb-4b24-b644-c015ac5a94c3) · [Filter outliers](https://github.com/Kanaries/pygwalker/assets/22167673/f6df8d5c-2e8a-43e7-9f34-7fc7c426a6d9)
