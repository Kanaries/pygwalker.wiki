## Embed PyGWalker in Gradio

`get_html_on_gradio()` creates an iframe for `gr.HTML`. Register `PYGWALKER_ROUTE` when launching the app so the chart can send queries to Python. The route import below works with PyGWalker 0.5.0.3 and the 0.6 development version.

```sh
python -m pip install "pygwalker==0.5.0.3" gradio
```

Save this as `app.py`.

```python
import gradio as gr
import pandas as pd
from pygwalker.api.gradio import get_html_on_gradio
from pygwalker.communications.gradio_comm import PYGWALKER_ROUTE

sales = pd.DataFrame({
    "region": ["East", "West", "East", "West"],
    "revenue": [120, 90, 45, 160],
})

with gr.Blocks() as demo:
    gr.HTML(get_html_on_gradio(sales, kernel_computation=True))

if __name__ == "__main__":
    demo.launch(app_kwargs={"routes": [PYGWALKER_ROUTE]})
```

Run `python app.py` and open the local URL that Gradio prints. Put `region` on the horizontal axis and `revenue` on the vertical axis to build a chart.

On 0.5.0.3, add `spec="sales.json", spec_io_mode="rw"` to `get_html_on_gradio()` if you want the explorer to save chart definitions to a file on the app server. On the 0.6 development version, use `spec_path="sales.json"` for the file and `computation="kernel"` for queries. [Gradio adapter in 0.5.0.3](https://github.com/Kanaries/pygwalker/blob/v0.5.0.3/pygwalker/api/gradio.py) · [Development adapter](https://github.com/Kanaries/pygwalker/blob/main/pygwalker/api/gradio.py)
