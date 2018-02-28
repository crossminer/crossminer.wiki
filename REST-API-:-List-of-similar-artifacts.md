<table>
<tr><td><b>GET</b></td> <td>/api/recommendation/similar/p/{id}/m/{sim_method}/n/{num}</td></tr>
<tr><td colspan="2">Retrieve a list of similar artifacts.</td></tr>
<tr><td colspan="2"> <b>Implemented by : </b> UDA.</td></tr>
</table>

#### URL Parameters

<table>
<tr><td><b>Name</b></td> <td> <b>Description</b></td><td> <b>Details</b></td></tr>
<tr><td> id</td> <td>This parameter specifies the string ID of a specific artifact.</td><td>Required, String value.</td></tr>
<tr><td>sim_method</td> <td>results are computed by using the similarity function specified as parameter.
</td><td>Required, String value which can be Compound, CrossSim, Dependency, Readme, RepoPalCompound or RepoPalCompoundV2.</td></tr>
<tr>
<td>num</td>
<td>Number of expected projects in the results</td>
<td>Required, Integer value.</td>

</tr>
</table>

#### Parameters
NA
#### Response
```json
200(OK)
[{
	id: "5a228cd62e429420384481ab",
	tags: null,
	name: null,
	shortName: null,
	description: "Sample application using Spring Boot, Axon, ElasticSearch, AngularJS and Websockets",
	year: 0,
	active: true,
	homePage: "",
	type: null,
	fullName: "avthart/spring-boot-axon-sample",
	private_: null,
	fork: null,
	html_url: "https://github.com/avthart/spring-boot-axon-sample",
	clone_url: "https://github.com/avthart/spring-boot-axon-sample.git",
	git_url: "git://github.com/avthart/spring-boot-axon-sample.git",
	ssh_url: null,
	svn_url: null,
	mirror_url: null,
	size: 0,
	master_branch: "master",
	parent: null,
}...]

```