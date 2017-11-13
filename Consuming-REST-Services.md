## When to use ?
This guideline describes general way of consuming REST services of CROSSMINER. Its basically for the use of CROSSMINER rest APIs in other tools/applications. 

## Context
Crossminer has REST APIs implemented through restlet framework as inherited from the OSSMETER platform. The REST APIs response is in **JSON format**. 

## Steps
1. The first step would be the type of HTTP method. `GET` method to retreive the data could be used. The data retreived will be in JSON format. A small example in the play application of OSSMETER platform explained here :

`Promise<List<MetricD>> resultPromise = WS.url("http://localhost:8182/raw/metrics").get().map( ... ).recover();`

`WS` is the play framework REST API that takes `url` which is `http://localhost:8182/raw/metrics` and the type of method which is `get()`. This REST API call gives the list of the metrics in the Json format.

2. With the help of the Json API such as **Jackson ** [tutorial link here](http://www.tutorialspoint.com/jackson/), we can serialize and deserialize the Json objects to use in our application.

## Comment
The APIs for REST call and Json mapping depends on the kind of framework and programming languages chosen. 