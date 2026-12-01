Configure a Kanaries token in the Python environment running your notebook and open the dataframe with `pyg.walk(df, show_cloud_tool=True)`. Cloud uploads require a live Python session and a privacy setting that allows cloud tools. [Configure a token](https://github.com/Kanaries/pygwalker/wiki/How-to-set-your-kanaries-token-in-pygwalker%3F)

1. Build a chart, then open the save menu in the chart toolbar and choose **upload chart**.
2. Enter the dataset name and chart name. If you have multiple charts, the dialog offers to create a dashboard. Clear **Create Dashboard?** to upload the charts individually.
3. Review **Is Public?** before choosing **upload**. The dialog selects it by default. Clear it to create a private chart or dashboard.
4. Open the management link in the success message. For a public chart or dashboard, the message also includes a link to share.

The client creates the backing dataset as private. With a dataframe it uploads the source data, including columns absent from the chart. With a database connector it registers a data source and query. To reuse the chart layout with your own dataframe, you can save the spec separately. [Dataset uploads](https://github.com/Kanaries/pygwalker/wiki/How-to-upload-your-dataset-to-kanaries-cloud%3F) · [Save a cloud spec](https://github.com/Kanaries/pygwalker/wiki/Use-cloud-config-in-pygwalker-to-save-your-spec)
