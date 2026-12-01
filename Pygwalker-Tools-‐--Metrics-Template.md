The experimental `pygwalker_tools.metrics` module groups event rows by date and calculates metrics using SQL. Map the template field names to columns in your dataframe or database connector.

### Count daily visitors

```python
import pandas as pd
from pygwalker_tools.metrics import MetricsChart, get_metrics_datas

events = pd.DataFrame({
    "day": pd.to_datetime(["2026-01-01", "2026-01-01", "2026-01-02"]),
    "visitor": ["A", "A", "B"],
})
fields = {"date": "day", "user_id": "visitor"}
rows = get_metrics_datas(events, "uv", fields)
print(sorted(rows, key=lambda row: row["date"]))

MetricsChart(events, fields).uv()
```

The result contains one unique visitor on each day. The last expression displays the chart in a notebook. Use the chart's `.html` property to get the HTML string.

### Choose a metric

| Chart method | Required field mappings | Parameters |
| --- | --- | --- |
| `pv()` | `date` | None |
| `uv()`, `mau()` | `date`, `user_id` | None |
| `new_user_count()` | `date`, `user_id`, `user_signup_date` | None |
| `retention()` | `date`, `user_id`, `user_signup_date` | `time_unit`, `time_size` |
| `cohort_matrix()` | `date`, `user_id`, `user_signup_date` | Generates daily retention for days 1 through 30 |
| `active_user_count()`, `user_churn_rate_base_active()` | `date`, `user_id` | `within_active_days` |

Pass parameters in the `params` dictionary when constructing `MetricsChart`. For example, `params={"time_unit": "day", "time_size": 7}` measures the share of a signup cohort that returned on day seven. [Metric definitions](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker_tools/metrics/core.py)
