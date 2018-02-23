<table>
<tr><td><b>GET</b></td> <td>/metricprovider/projects/p/{projectId}/m/{metricId}</td></tr>
<tr><td colspan="2">Retrieve the visualisation of a specific project metric provider. Visuali- sations are defined in the MetVis language</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yet implemented</td></tr>
</table>


#### URL Parameters

<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>projectId</td> <td>This parameter specifies the string ID of a specific project.</td><td>Required, String value.</td></tr>
<tr><td>metricId</td> <td>This parameter specifies the string ID of a specific metric
provider.</td><td>Required, String value.</td></tr>
</table>
#### URL Parameters
NA
#### Parameters
NA
#### Response

```json
200(OK)
Content-Type: application/json
{
"id": "averageSentiment",
"name": "Average Sentiment",
"description": "...",
"type": "LineChart",
"datatable": [
{
Date: "20071127",
"Average Sentiment": 0
},
{
"Date": "20071129",
"Average Sentiment": 0
}, ...
]
"timeSeries": true,
"categorical": false,
"x": "Date",
"y": "Average Sentiment"
}
```