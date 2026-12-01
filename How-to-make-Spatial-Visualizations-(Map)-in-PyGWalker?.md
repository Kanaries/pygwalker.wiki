A point map needs one longitude and one latitude per location. This example uses decimal degrees and a city name to identify each point.

```python
import pandas as pd
import pygwalker as pyg

places = pd.DataFrame({
    "city": ["Seattle", "Portland", "San Francisco"],
    "longitude": [-122.33, -122.68, -122.42],
    "latitude": [47.61, 45.52, 37.77],
})
walker = pyg.walk(places)
```

1. In the chart editor, change **Coordinate System** to **Geographic** and choose the **POI** mark for a point map.
2. Drag `longitude` to **Longitude** and `latitude` to **Latitude**.
3. Drag `city` to **Color** to distinguish the three locations. If the points appear on another continent, check the sign and order of the coordinates. West longitudes and south latitudes are negative.

To keep the map for another session, start the editor with a local spec file and save it after assigning the fields. [Chart specs and exports](https://github.com/Kanaries/pygwalker/wiki/Chart-specs-and-exports)

The [Kaggle map example](https://www.kaggle.com/code/lxy21495892/airbnb-eda-pygwalker-demo) uses Airbnb listings with geographic coordinates.
