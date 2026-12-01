### On your own computer

Run `pygwalker login` in a terminal and complete the authorization in your browser. PyGWalker saves the token in its user configuration file. Restart an open notebook kernel or app to read the saved token. [Get a Kanaries API key](https://github.com/Kanaries/pygwalker/wiki/How-to-get-api-key-of-kanaries%3F)

### In a hosted notebook or app

Set the `KANARIES_API_KEY` environment variable through your host's secret settings before Python starts. PyGWalker reads the saved `kanaries_token` first, then falls back to the environment variable. To clear a previously saved key, run the following command and restart Python.

```sh
pygwalker config --reset kanaries_token
```

If your notebook injects the environment variable after you have imported PyGWalker, set the key in the running process before opening an explorer.

```python
import os
from pygwalker import GlobalVarManager

GlobalVarManager.set_kanaries_api_key(os.environ["KANARIES_API_KEY"])
```

This call takes effect until Python exits. Keep the token out of notebook source and output. [Token lookup and setters](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/services/global_var.py)
