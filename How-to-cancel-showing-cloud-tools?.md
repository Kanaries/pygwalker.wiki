Pass `show_cloud_tool=False` to hide the cloud upload controls for a particular explorer. This notebook example still lets you save your chart configuration to a local file.

```python
import pandas as pd
import pygwalker as pyg

df = pd.DataFrame({"region": ["West", "East"], "sales": [120, 95]})
walker = pyg.walk(df, spec="sales.json", show_cloud_tool=False)
```

To skip the background version check as well, set privacy to `offline` before creating the walker. [Privacy settings](https://github.com/Kanaries/pygwalker/wiki/How-to-set-your-privacy-configuration%3F)
