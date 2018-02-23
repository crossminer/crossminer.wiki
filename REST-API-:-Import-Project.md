<table>
<tr><td>POST</td> <td>/administration/projects/import</td></tr>
<tr><td colspan="2">Import a new project to be analyzed by the platform. Take as input the URL of the repository of the project to import.</td></tr>
</table>


#### Parameter
```json
{
  "url" : "https://github.com/crossminer/crossminer"
}
```
#### Response
```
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