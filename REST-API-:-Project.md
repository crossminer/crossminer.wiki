<table>
<tr><td><b>GET</b></td> <td>/administration/projects/{projectId}</td></tr>
<tr><td colspan="2">Retrieve the metadata of a specific project</td></tr>
<tr><td colspan="2"> <b>Implemented by : not yest implemented</b></td></tr>
</table>
 	

#### URL Parameters

<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>projectId</td> <td>This parameter specifies the string ID of a specific project.</td><td>Required, String value.</td></tr>
</table>

#### Parameters
NA
#### Response

```json
200(OK)
Content-Type: application/json
X-My-Header: The Value
{
"parent" :{},
"vcsRepositories" :[
{
"name" :"epsilon",
"url" :"http://dev.eclipse.org/svnroot/modeling/
org.eclipse.epsilon"
}
],
"communicationChannels" :[
{
"name" :"eclipse.epsilon",
"url" :"news.eclipse.org/eclipse.epsilon",
"authenticationRequired" :true,
"port" :80,
"lastArticleChecked" :"-1"
}
],
"bugTrackingSystems" :[
{
"url" :"https://bugs.eclipse.org/bugs/xmlrpc.cgi",
"product" :"Epsilon",
"component" :"Core"
}
],
"persons" :[],
"licenses" :[],
"name" :"modeling.epsilon",
"shortName" :"modelingepsilon",
}
```