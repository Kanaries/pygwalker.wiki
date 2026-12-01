A cloud spec stores chart definitions and their query workflows. To reopen the charts, pass the spec path and a dataset with the fields those charts use.

1. Configure a Kanaries token and start an explorer in a live notebook with `pyg.walk(df, show_cloud_tool=True)`.
2. Build a chart and choose **save spec** in the chart toolbar. If you started without a spec file, choose **upload as cloud file** and enter a filename.
3. Copy the `ksf://` path from the success message. Use that path the next time you open the explorer.

```python
import pygwalker as pyg

# Use your dataframe and the path returned after upload.
walker = pyg.walk(df, spec="ksf://YOUR_WORKSPACE/sales.json")
```

When you open an explorer with a `ksf://` path, **save spec** writes edits back to that path. With privacy set to `offline`, use a local path such as `spec="sales.json"`. [Configure a token](https://github.com/Kanaries/pygwalker/wiki/How-to-set-your-kanaries-token-in-pygwalker%3F) · [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)
