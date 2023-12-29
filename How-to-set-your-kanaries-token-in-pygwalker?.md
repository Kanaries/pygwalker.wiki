Here are three ways to set you api key.


### By login-cli to login in local(recommend, pygwalker >= 0.3.20)

```bash
pygwalker login
```

### By invoking pygwalker conifg command(recommend)

```bash
pygwalker config --set kanaries_token=your_api_key
```

### By setting your local environment variable

variable name: `KANARIES_API_KEY`

* macos / linux

  ```bash
  echo 'export KANARIES_API_KEY="your api key"' >> ~/.zshrc
  ```

  or

  ```bash
  echo 'export KANARIES_API_KEY="your api key"' >> ~/. bash_profile
  ```

* windows

  ```bash
  setx KANARIES_API_KEY “<your api key>”
  ```

### By invoking pygwalker function

```python
from pygwalker import GlobalVarManager

GlobalVarManager.set_kanaries_api_key("your api key")
```

### Ohter

About how to get kanaries token, please refer it: [How to get api key of kanaries?](https://github.com/Kanaries/pygwalker/wiki/How-to-get-api-key-of-kanaries%3F)