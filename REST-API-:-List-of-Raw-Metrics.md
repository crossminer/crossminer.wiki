<table>
<tr><td><b>GET</b></td> <td>/metricprovider/raw/metrics</td></tr>
<tr><td colspan="2">Retrieve a list of the all of the metric providers supported by the platform.</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yest implemented</td></tr>
</table>


#### URL Parameters
NA

#### Parameters
NA
#### Response

```json
00(OK)
Content-Type: application/json
[{
"name": "Commits",
"type": "org.ossmeter.metricprovider.trans.commits.CommitsTransientMetricProvider",
"description": "Transient metric provider for commits."
},{
"name": "Commits by day",
"type": "org.ossmeter.metricprovider.trans.dailycommits.DailyCommitsMetricProvider",
"description": "Commits group by the day on which they occurred."
},{
"name": "SourceForge importer",
"type": "org.ossmeter.metricprovider.trans.importer.sourceforge.SourceForgeImporterProvider",
description: "This provider enable to update a projects calling a importProject from sourceforge
importer"
},{
"name": "GoogleCode importer",
"type": "org.ossmeter.metricprovider.trans.importer.googlecode.GoogleCodeImporterProvider",
"": "This provider enable to update a projects calling a importProject from google code importer"
}, ...]
```