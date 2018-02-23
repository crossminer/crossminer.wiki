<table>
<tr><td><b>GET</b></td> <td>/metricprovider/metrics</td></tr>
<tr><td colspan="2">Retrieve a list of the visualisable metric providers supported by the plat- form. It includes information about how the metric provider should be visualised</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yet implemented</td></tr>
</table>


#### URL Parameters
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