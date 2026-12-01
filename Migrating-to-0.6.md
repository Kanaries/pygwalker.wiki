This guide compares the **0.5.0.3 release on PyPI** with the **0.6.0rc0 development checkout**. After `import pygwalker as pyg`, check `pyg.__version__` in the kernel or app where your code runs. To try the development version from source, follow the repository setup guide for Python 3.10+, Node.js 22 and Yarn 1. [Published release](https://github.com/Kanaries/pygwalker/releases/tag/v0.5.0.3) · [Development setup](https://github.com/Kanaries/pygwalker/blob/main/docs/DEVELOPMENT.md)

## Update a notebook call

| Task | 0.5.0.3 | 0.6 development |
| --- | --- | --- |
| Open the explorer | `pyg.walk(df)` | Same call. Jupyter now uses anywidget by default. |
| Save to a local spec file | `pyg.walk(df, spec="./charts.json")` | `pyg.walk(df, spec_path="./charts.json")` |
| Run dataframe queries in Python | `pyg.walk(df, kernel_computation=True)` | `pyg.walk(df, computation="kernel")` |
| Compute a dataframe chart in the browser | `pyg.walk(df, kernel_computation=False)` | `pyg.walk(df, computation="browser")` |
| Use Kanaries Cloud for computation | `pyg.walk(df, cloud_computation=True)` | `pyg.walk(df, computation="cloud")`. This uploads the dataset and requires credentials. |
| Explore a PyArrow table | Convert with `table.to_pandas()` before calling `walk`. | Pass the `pyarrow.Table` to `walk` directly. |

Keep using `spec` for inline chart JSON. When using `spec_path`, supply the file path by itself. Omitting `computation` keeps automatic selection. To migrate a call with `use_kernel_calc=True`, use `computation="kernel"`. Remove the old flags when selecting an explicit mode.

Existing `env="Jupyter"` and `env="JupyterWidget"` calls to `walk` use anywidget in 0.6 and emit a deprecation warning. Omit `env` for the default notebook behavior. The repository schedules these aliases and the legacy computation flags for removal in 0.7.0. [0.6 release notes](https://github.com/Kanaries/pygwalker/blob/main/docs/RELEASE_0_6.md)

## Reuse one explorer

In 0.6, create a `Walker` when you want to display it in a notebook and export HTML from the same object. Run this with a dataframe named `df`.

```python
import pygwalker as pyg

explorer = pyg.Walker(df, spec_path="./charts.json", computation="browser")
explorer.show()
```

After editing, use **Save → save spec** in the explorer so Python receives the current chart configuration. In the next cell, write the HTML or print code that recreates the explorer with a variable named `df`.

```python
from pathlib import Path

Path("charts.html").write_text(explorer.to_html(), encoding="utf-8")
print(explorer.to_code(dataset_name="df"))
```

Static HTML needs browser computation. For a live kernel-backed explorer, keep the editor open in Jupyter or use a live framework adapter. [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports) · [Streamlit](https://github.com/Kanaries/pygwalker/wiki/How-to-use-pygwalker-in-streamlit)

## Migrate a saved spec

`pyg.spec.migrate` reads an existing local file, JSON string, dictionary or list and returns a dictionary. Write it to a new file to keep the original for older notebooks.

```python
import json
from pathlib import Path

migrated = pyg.spec.migrate("./charts.json")
Path("charts-0.6.json").write_text(json.dumps(migrated, indent=2), encoding="utf-8")
```

The development checkout also contains a companion JupyterLab and Notebook 7 extension prototype for opening a dataframe from a side panel. It has its own installation steps. [Extension README](https://github.com/Kanaries/pygwalker/blob/main/packages/pygwalker-jupyter/README.md)
