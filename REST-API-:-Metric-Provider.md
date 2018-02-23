<table>
<tr><td>GET</td> <td>/metricprovider/raw/projects/p/{projectId}/m/{metricId}</td></tr>
<tr><td colspan="2">Retrieve the raw data of a project’s metric provider. This is essentially a JSON dump of the metric provider’s MongoDB collection.</td></tr>
<tr><td colspan="2"><b>Implemented by : </b> not yet implemented</td></tr>
</table>

#### URL Parameters

<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td>/tr>
<tr><td>projectId</td> <td>This parameter specifies the string ID of a specific project.</td><td>Required, String value.</td></tr>
<tr><td>metricId</td> <td>This parameter specifies the string ID of a specific metric
provider.</td><td>Required, String value.</td></tr>
</table>

#### Parameters
NA
#### Response

```json
200(OK)
Content-Type: application/json
[
{
_id: "a3614b4e-1e71-430b-9ea1-16161e0ac4db",
_type: "org.ossmeter.metricprovider.historic.bugs.sentiment.model.BugsSentimentHistoricMetric",
overallAverageSentiment: 0,
overallSentimentAtThreadBeggining: 0,
overallSentimentAtThreadEnd: 0,
__date: "20071127",
__datetime: {
$date: "2007-11-27T00:00:00.000Z"
}
},{
_id: "b5ebbffe-7d85-404f-a6c7-fa1628e3cc73",
_type: "org.ossmeter.metricprovider.historic.bugs.sentiment.model.BugsSentimentHistoricMetric",
overallAverageSentiment: 0,
overallSentimentAtThreadBeggining: 0,
overallSentimentAtThreadEnd: 0,
__date: "20071129",
__datetime: {
$date: "2007-11-29T00:00:00.000Z"
}
}, ...
]

```