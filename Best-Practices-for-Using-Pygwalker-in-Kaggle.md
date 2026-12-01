## Keep a chart in the notebook

Start with a Kaggle cell that loads a dataframe named `df`, then open the editor in an interactive session.

```python
import pygwalker as pyg

walker = pyg.walk(df)
```

Build the chart, open **Export Code**, and copy the **Python** tab into a new cell below the data-loading cell. The exported code includes the chart settings in `vis_spec`. Check that the final call uses your dataframe variable. Rerun that cell before saving a notebook version.

PyGWalker selects its preview display when Kaggle runs the notebook in batch mode. Keeping the exported spec and workflows in the notebook lets the batch run rebuild a preview from your data. A blank call to `walk(df)` has no saved charts to preview.

## Keep the spec as a file

With PyGWalker 0.5.0.3, point the interactive editor at a writable path.

```python
walker = pyg.walk(df, spec="/kaggle/working/charts.json")
```

Choose **Save → save spec**. Download the JSON while it is available, or keep it as a notebook output. To reproduce the chart in a fresh session, make the saved file available to that session and pass its actual path to `spec`. A fresh run that creates a new empty file at the original path will open a blank editor. [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)

If you use a Kanaries cloud spec across sessions, attach a Kaggle secret named `kanaries_api_key` to the notebook and allow internet access. PyGWalker reads that secret in the interactive notebook. [Cloud spec files](https://github.com/Kanaries/pygwalker/wiki/Use-cloud-config-in-pygwalker-to-save-your-spec)

For an example with public data, open the [Airbnb exploration notebook on Kaggle](https://www.kaggle.com/code/lxy21495892/airbnb-eda-pygwalker-demo).
