After we explore our data visually with pygwalker, it can be very helpful to save those charts in the notebook cell for future usage or sharing.

To achieve it, you need to learn more about params: `spec`

## Method 1: Save charts with a local JSON file (recommanded)
The recommended way to save the charts of pygwalker is to attach a local json file to allow pygwalker to save all configurations in that file.
```
import pygwalker as pyg
walker = pyg.walk(df=df, spec="./my_charts.json")
```

If the spec is set as a local JSON file, you can see a "save" button in the pygwalker's interface. Click the save button after you finished exploration. pygwalker will write all its state into that file. And when you restart the notebook, the charts will be still there. Remember when you share the notebook with other, please share the json file together.
