A Kanaries API key authorizes operations such as publishing a chart or writing a spec to your workspace. You can explore a local dataframe without an account.

On a computer with a browser, run the login command in the Python environment where you use PyGWalker.

```sh
pygwalker login
```

Follow the authorization link in the terminal. After you authorize PyGWalker, the command saves the token locally and prints the associated user and workspace names. Restart an already-running notebook kernel to load it.

If you need a key for a hosted notebook or an app, sign in to Kanaries and open the API key settings for your workspace. Store the key in the environment that runs Python. [Kanaries API key settings](https://kanaries.net/analytics/settings?tab=apikey) · [Configure an existing key](https://github.com/Kanaries/pygwalker/wiki/How-to-set-your-kanaries-token-in-pygwalker%3F)
