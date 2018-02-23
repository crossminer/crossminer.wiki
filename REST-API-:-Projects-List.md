<table>
<tr><td>POST</td> <td> /administration/projects</td></tr>
<tr><td colspan="2">Retrieve a list of monitored projects.</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> not yet implemented </td></tr>
</table>

#### URL Parameters
<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td>page</td> <td>This parameter specifies the number of pages to be returned by
the server.</td><td>Optional, integer value.</td></tr>
<tr><td>size</td> <td>This parameter specifies the size of a page.</td><td>Optional, integer value.</td></tr>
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