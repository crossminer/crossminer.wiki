<table>
<tr><td><b>GET</b></td> <td>/metricprovider/factoids</td></tr>
<tr><td colspan="2">Retrieve a list of factoids supported by the platform.</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yet implemented.</td></tr>
</table>


#### URL Parameters
AN

#### Parameters
NA
#### Response

```json
200(OK)
Content-Type: application/json
[
{
"id": "cocomo",
"name": "Cocomo",
"summary": "....",
"dependencies": []
},{
"id": "org.ossmeter.factoid.bugs.channelusage.BugsChannelUsageFactoid",
"name": "Bug Channel Usage",
"summary": "...",
"dependencies": [
"org.ossmeter.metricprovider.historic.bugs.newbugs.model.BugsNewBugsHistoricMetric",
"org.ossmeter.metricprovider.historic.bugs.comments.model.BugsCommentsHistoricMetric",
"org.ossmeter.metricprovider.historic.bugs.patches.model.BugsPatchesHistoricMetric"
]
}
]
```