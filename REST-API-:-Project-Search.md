<table>
<tr><td><b>GET</b></td> <td>/administration/projects/search</td></tr>
<tr><td colspan="2">Find a project by his Name</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yet implemented </td></tr>
</table>


#### URL Parameters

<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>q</td> <td>Name of the project to retrive</td><td>Required String.</td></tr>
</table>

#### Parameters
NA
#### Response

```json
200(OK)
Content-Type: application/json
[{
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
},{
_type: "org.ossmeter.repository.model.github.GitHubRepository",
parent: {},
vcsRepositories: [... ],
communicationChannels: [... ],
bugTrackingSystems: [... ],
companies: [],
languages: [],
contents: [],
downloads: [],
forks: [],
milestones: [],
description: "A pre-commit hook for Git that creates GIFs ...",
full_name: "jrwilliams/gif-hook",
shortName: "gif-hook",
name: "gif-hook",
_private: false,
fork: false,
git_url: "git://github.com/jrwilliams/gif-hook.git",
html_url: "https://github.com/jrwilliams/gif-hook",
clone_url: "https://github.com/jrwilliams/gif-hook.git",
ssh_url: "gitgithub.com:jrwilliams/gif-hook.git",size: 3928]
```