## When to use ? 

In this guideline, we describe ways to extend the CROSSMINER data model with the existing architecture of Crossminer. These guidelines are needed to keep order in the crossminer platform during the evolution, such as adding a new collection/database in the MongoDB.

## Context 
THe CROSSMINER platform use MongoBb as database. The access to the database is managed using the Pongo , a framework which manage the mapping between MongoDb documents and Java class. Each MongoDb document is mapped on a Java class which which extend the Pongo class.This Java class are generated form an emf file which describe the data model. 

The current data model is composed of multiple documents which are mapped to several Pongo classes. This Java classes are organized in plugins : 

* **The Platform data model (org.ossmeter.repository.model)** : Contains data related to project administration ,  metric execution process and authentification system.
* **Source Code Repositroy managers (org.ossmeter.repository.model.'project delta manager')** : Contains configuration informations related to source codes managemeny tools.
* **Metric Providers data models (in each metric provider plugins)** :  Each metric provider implementation contains his once data model.

## Model Evolution
We will propose here two ways of doing new model. 

### CASE 1 : Evolution of the existing data model
The first way would be to make changes directly in the existing model. This option is to be used carefully as it may affect the rest of the platform modules. Therefore, it must be well checked, such that the rest of the part of the platform remains the same.

A part of repository model from `org.ossmeter.repository.model/ossmeter.emf` is here 

```
@db
class ProjectRepository extends NamedElement {
  val Project[*] projects;
  val Role[*] roles;
  .
  .
  .
  val ProjectError[*] errors;
}

@customize
class ProjectError {
	attr Date date;
        .
        .
        .
	attr String stackTrace;
}
...
```

If we would like to add one more attribute to the element `ProjectError`, we could add it this way :

```diff
@db
class ProjectRepository extends NamedElement {
  val Project[*] projects;
  val Role[*] roles;
  .
  .
  .
  val ProjectError[*] errors;
}

@customize
class ProjectError {
	attr Date date;
        .
        .
        .
	attr String stackTrace;

+       attr String TestAttribute;
}
...
```

 
### CASE 2 : A separate model
The second way is to evolve the data model by building a new model/ database/ collection in Mongodb. This pongo model is separate from the existing model with separate database and thus avoids issues of breaking the existing model.

Here we show a small example: Lets take a case, where we would like to add a new model that handles the list  of metrics with their dependencies.

```
package org.crossminer.metricdepend.model;

@db
class MetricProvider {
        val MetricProviderDesc[] Metricproviders;

}

class MetricProviderDesc {
        attr String name;
        attr String description;
        val DependentMetricProvider[] Dependentmetricproviders;
        attr String type;
}

class DependentMetricProvider {
	@searchable
	attr String metricprovidername;
}
```
Once we have the model, we can generate the Java classes from the jars here [5 mins tutorial](https://github.com/kolovos/pongo/wiki/5-Minute-Tutorial).

## Comment
Here we learnt ways to modify model in the Crossminer platform. To know more about the access of data with the Pongo APIs [link here](https://github.com/crossminer/crossminer/wiki/Access-to-MongoDB-database-using-PONGO) .


 
***
