## Project Administration API
The Administration API provides services related to platform administration, user management  and registration of projects to  be analyse by the platform.

> Base URL : **"/administration/"**

### Project Management
Manage registration of projects analysed by the platform.


<table>
<tr><td>[[Projects List|REST API : Projects List]]</td><td>POST</td> <td> /administration/projects</td></tr>
<tr><td colspan="3">Retrieve a list of monitored projects.</td></tr>
</table>

<table>
<tr><td>[[Paginated Projects List|REST API : Paginated Projects List]]</td><td>POST</td> <td> /administration/projects/{page}</td></tr>
<tr><td colspan="3">Retrieve a list of monitored projects.</td></tr>
</table>

<table>
<tr><td>[[Project Search|REST API : Project Search]]</td><td>POST</td> <td> /administration/projects/search</td></tr>
<tr><td colspan="3">Retrieve a list of monitored projects base on a search query</td></tr>
</table>

<table>
<tr><td>[[Project|REST API : Project]]</td><td>POST</td> <td> /administration/projects/{projectId}</td></tr>
<tr><td colspan="3">Retrieve the metadata of a specific project.</td></tr>
</table>



<table>
<tr><td>[[Import Project|REST API : Import Project]]</td><td>POST</td> <td> /administration/projects/import</td></tr>
<tr><td colspan="3">Import a new project to be analyzed by the platform. Take as input the URL of the repository of the project to import.</td></tr>
</table>

<table>
<tr><td>[[Register Project|REST API : Register Project]]</td><td>POST</td> <td> /administration/projects/register</td></tr>
<tr><td colspan="3">Register a new project to be analyzed by the platform. Take as input the definition of project to analyse.</td></tr>
</table>



#### User Management

## Metrics Provider API
Access to Mertics collected  by the Metrics Provider component.

<table>
<tr><td>[[List of Metric Visualisation | REST API : List of Metric Visualisation]]</td><td>POST</td> <td> /metricprovider/projects/p/{projectId}/m/{metricId}</td></tr>
<tr><td colspan="3">Retrieve the visualisation of a specific project metric provider. Visuali-
sations are defined in the MetVis language</td></tr>
</table>

<table>
<tr><td>[[List of Project Factoids  | REST API : List of Project Factoids]]</td><td>POST</td> <td> /metricprovider/projects/p/{projectId}/f</td></tr>
<tr><td colspan="3">Retrieve a list of project factoids. Factoids are components, which are
used to aggregate low level metric providers.</td></tr>
</table>


<table>
<tr><td>[[Project Factoid|REST API : Project Factoid]]</td><td>POST</td> <td> /metricprovider/projects/p/{projectId}/f/{factoidId}</td></tr>
<tr><td colspan="3">Retrieve the data of a specific factoid for a project.</td></tr>
</table>

<table>
<tr><td>[[List of Metrics|REST API : List of Metrics]]</td><td>POST</td> <td> /metricprovider/metrics</td></tr>
<tr><td colspan="3">Retrieve a list of the visualisable metric providers supported by the plat-
form. It includes information about how the metric provider should be visualised</td></tr>
</table>


<table>
<tr><td>[[List of Raw Metrics|REST API : List of Raw Metrics]]</td><td>POST</td> <td> /metricprovider/raw/metrics</td></tr>
<tr><td colspan="3">Retrieve a list of the all of the metric providers supported by the plat-
form.</td></tr>
</table>

<table>
<tr><td>[[List of Factoids|REST API : List of Factoids]]</td><td>POST</td> <td> /metricprovider/factoids</td></tr>
<tr><td colspan="3">Retrieve a list of factoids supported by the platform.</td></tr>
</table>


<table>
<tr><td>[[List of Factoids|REST API : List of Factoids]]</td><td>POST</td> <td> /metricprovider/raw/projects/p/{projectId}/m/{metricId}</td></tr>
<tr><td colspan="3">Retrieve the raw data of a project’s metric provider. This is essentially a
JSON dump of the metric provider’s MongoDB collection.</td></tr>
</table>




## Korkflow Execution Engine API

## Knowledge Base API

## DevOps Dashboard API




