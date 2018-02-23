<table>
<tr><td><b>GET</b></td> <td>/metricprovider/factoids</td></tr>
<tr><td colspan="2">Retrieve a list of factoids supported by the platform.</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yet implemented.</td></tr>
</table>


#### URL Parameters

<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>projectId</td> <td>This parameter specifies the string ID of a specific project.</td><td>Required, String value.</td></tr>
<tr><td>factoidId</td> <td>This parameter specifies the string ID of a specific factoid.</td><td>Required, String value.</td></tr>
</table>

#### Parameters
NA
#### Response

```json
200(OK)
Content-Type: application/json
{
"_id" :"1d6e42c0-73e5-4e03-b2e2-9b2f8837c365",
"_type" :"org.ossmeter.platform.factoids.Factoid",
"metricDependencies" :[
"org.ossmeter.metricprovider.historic.bugs.newbugs.model.BugsNewBugsHistoricMetric",
"org.ossmeter.metricprovider.historic.bugs.comments.model.BugsCommentsHistoricMetric",
"org.ossmeter.metricprovider.historic.bugs.patches.model.BugsPatchesHistoricMetric"
],
"metricId" :"org.ossmeter.factoid.bugs.channelusage.BugsChannelUsageFactoid",
"name" :"Bug Channel Usage Factoid",
"stars" :"FOUR",
"factoid" :"The project is associated with 1bug tracking system. In the last year, it has
received high attention. 59new bugs, 265new comments and 46new patches have been posted, in
total. In the last month, 3new bugs, 11new comments and 1new patches have been posted to the
bug trackers of the project."
}
```