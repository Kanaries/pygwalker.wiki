## Why does my notebook say PyGWalker has no attribute `Walker`?

`Walker` is a public constructor in the 0.6 development version. In 0.5.0.3, run `walker = pyg.walk(df)` in a notebook. Check the version and path that the kernel imported.

```python
import pygwalker as pyg

print(pyg.__version__)
print(pyg.__file__)
```

The same version distinction applies to `computation`, `spec_path` and `pyg.spec.migrate`. [Migrating to 0.6](https://github.com/Kanaries/pygwalker/wiki/Migrating-to-0.6)

## Why is my chart gone after rerunning the cell?

Give the editor a writable spec file, build the chart and choose **Save → save spec** before rerunning. In 0.5.0.3, use `pyg.walk(df, spec="./charts.json")`. Check the notebook's working directory if a different notebook opens with an empty chart. When sharing a notebook, include the saved spec and the data or the code that loads it. [Notebook quick start](https://github.com/Kanaries/pygwalker/wiki/Notebook-quick-start) · [Kaggle](https://github.com/Kanaries/pygwalker/wiki/Best-Practices-for-Using-Pygwalker-in-Kaggle)

## Why is `last_exported_dataframe` empty?

It starts as `None`. Choose the dataframe export action in the live chart toolbar, wait for its success message and then read `walker.last_exported_dataframe` in another cell. The result follows the chart's filters and aggregations. [Export chart data](https://github.com/Kanaries/pygwalker/wiki/How-to-export-your-current-chart-data-to-a-dataframe%3F)

## How can someone view my chart without Jupyter?

Use `pyg.to_html(df, spec="./charts.json")` with an in-memory dataframe and write the returned string to an HTML file. Anyone who receives it can access the embedded data. For a chart that needs a database connection or live queries, use a running app. [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports) · [Data sources and app integrations](https://github.com/Kanaries/pygwalker/wiki/Data-sources-and-app-integrations)

## Why does a Python script open a browser?

`pyg.walk` detects a Jupyter kernel. Outside Jupyter it starts a local web server. For a file-producing script, call `pyg.to_html`. To choose a port and print the local URL, import `webserver` with `from pygwalker.api import webserver` and call `webserver.walk(df, port=8000, auto_open=False)`. [Python API reference](https://github.com/Kanaries/pygwalker/wiki/API-Reference)

## Why do I see an error from `check_update` after a chart opens?

In 0.5.0.3 the background version check can print a traceback if the update service is unreachable or returns an HTTP error. If your chart displays and filters correctly, you can keep using it. To skip future checks in a local session, set privacy to `offline` before creating the explorer. [Privacy settings](https://github.com/Kanaries/pygwalker/wiki/How-to-set-your-privacy-configuration%3F)

## Why does a source checkout report a missing frontend asset?

The Python package reads the compiled Graphic Walker bundles. In a 0.6 source checkout, install Node.js 22 and Yarn 1, then run `yarn install` and `yarn build` in the `app/` directory. Restart the kernel after the build succeeds. Published wheels include the bundles. [Development guide](https://github.com/Kanaries/pygwalker/blob/main/docs/DEVELOPMENT.md)
