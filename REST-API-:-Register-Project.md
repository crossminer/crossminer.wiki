<table>
<tr><td>POST</td> <td>/administration/projects/register</td></tr>
<tr><td colspan="2">Register a new project to be analyzed by the platform. Take as input the definition of project to analyse.</td></tr>
</table>


#### Parameter
```json
{
  "name":"..",
  "homepage":"...",
  "description":"...",
  "vcs":[{
    "name":"...",
    "url":"...",
    "type":"git"
   }],
   "bts":[{
     "product":"...",
     "url":"...",
     "component":"..."
   }],
   "communication_channels":[{
      "name":"...",
      "url":"...",
      "newsgroup":"..."
   }]
}
```
#### Response
```json
200(OK)
Content-Type: application/json
{
  _type: "org.ossmeter.repository.model.Project",
  parent: {},
  vcsRepositories: [... ],
  communicationChannels: [... ],
  bugTrackingSystems: [... ],
  licenses: [... ],
  persons: [... ],
  companies: [],
  name: "Epsilon",
  shortName: "epsilon"
  "description" :"Epsilon is a family of languages ..."
}
```