Data painter is a new way to interact with data, it allows you to transform, clean your data with a brush tool.

Online notebook tutorial: https://data-painter-tutorial.pygwalker.kanaries.io/


## Use Painter to clean data

Sometimes, there are some dirty data, like outliers, clusters in data that we want to remove, design a python script to clean them can be difficult especially when they are some complex patterns. With data painter, you can remove those data just within seconds.

For any dataframe in python, we can use pyg.walk(df) to turn the dataframe into an embedded visual exploraition app in your jupyter botebook.

```py
import pygwalker as pyg
import pandas as pd

df = pd.read_csv("your data")
df.head()

walker = pyg.walk(df)
```

https://github.com/Kanaries/pygwalker/assets/22167673/f6df8d5c-2e8a-43e7-9f34-7fc7c426a6d9

After remove the data, you can continuely analysis the rest of the data visually in pygwalker, or you can also export the cleaned data to dataframe or even generated SQL to update your databases.

```py
walker.last_exported_dataframe.to_csv("./save_to_a_csv_file", index=False)
```

## Use Painter to create new features/labels

Sometimes, we observed some interested patterns or clusters under some metrics, it can be with insight if we can analysis how the cluster distribute in other metrics. Data painter allows you to annotate your data on flight and then you can directly analysis the new feature you create in other metrics.

https://github.com/Kanaries/pygwalker/assets/22167673/a3d21b67-e9cb-4b24-b644-c015ac5a94c3

