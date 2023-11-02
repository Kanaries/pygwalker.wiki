### About privacy levels of pygwalker

Currently, there are three privacy configurations for pygwalker, default is events.

* **offline**: fully offline, no data is send or api is requested
* **update-only**: only check whether this is a new version of pygwalker to update
* **events**: share which events about which feature is used in pygwalker, it only contains events data about which feature you arrive for product optimization. No DATA YOU ANALYSIS IS SEND.

## Using the pygwalker command line tool

This will write your privacy level into your configuration file, which will be used every time the pygwalker code is executed.

### set privacy

```bash
pygwalker config --set privacy=events
```

### reset privacy

```bash
pygwalker config --reset privacy
```

### view all configurations

```bash
pygwalker config --list
```

### find more helps

```bash
pygwalker config --help
```


## Invoking pygwalker fucntion

If you just want to temporarily change your privacy level (Only takes effect when pygwalker is currently called), you can use `GlobalVarManager` to control it.

### set privacy

```python
from pygwalker import GlobalVarManager

GlobalVarManager.set_privacy("events")
```

### get current privacy

```python
from pygwalker import GlobalVarManager

print(GlobalVarManager.privacy)
```