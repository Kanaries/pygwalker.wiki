Pass `appearance="dark"` to open the explorer in dark mode. This notebook example uses a dataframe named `df`.

```python
import pygwalker as pyg

walker = pyg.walk(df, appearance="dark")
```

Use `appearance="light"` for a light background or `appearance="media"` to follow the system preference. `media` is the default. The same option works with `pyg.render`, `pyg.table` and `pyg.to_html`. [Python API reference](https://github.com/Kanaries/pygwalker/wiki/API-Reference)
