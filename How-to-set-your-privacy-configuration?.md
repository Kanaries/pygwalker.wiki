PyGWalker 0.5.0.3 defaults to `update-only`. Choose a setting before you open the explorer.

| Setting | What it does |
| --- | --- |
| `update-only` | Allows the background version check. Its request contains the package name, version and a randomly generated identifier stored on your machine. |
| `offline` | Skips the version check, hides the cloud tools and rejects remote chart specs, including `ksf://` paths and HTTP URLs. |
| `events` | Legacy value with the same version-check behavior as `update-only`. |

For a local notebook, use a local dataframe or database, save specs to a local path and leave `cloud_computation` at its default of `False`. Explicit cloud operations such as publishing a dataset still involve network requests. [Version check](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/services/check_update.py) · [Spec loading](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/services/spec.py)

### Save the setting for future sessions

Run this in the Python environment where you installed PyGWalker, then restart any open notebook kernel or app.

```sh
pygwalker config --set privacy=offline
```

To restore the default, run `pygwalker config --reset privacy`.

### Change the setting in a running notebook

Run this before creating a walker. The setting applies to subsequent walkers in the same Python process.

```python
from pygwalker import GlobalVarManager

GlobalVarManager.set_privacy("offline")
print(GlobalVarManager.privacy)
```
