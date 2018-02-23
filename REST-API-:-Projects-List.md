<table>
<tr><td>POST</td> <td> /administration/projects</td></tr>
<tr><td colspan="2">Retrieve a list of monitored projects.</td></tr>
</table>

#### URL Parameters
NA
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