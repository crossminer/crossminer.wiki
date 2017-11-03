## When to use ? 

In this guideline, we describe ways to extend the mongodb data model with the existing architecture of Crossminer. These guidelines are needed to keep order in the crossminer platform during the evolution, such as adding a new collection/database in the MongoDB.


## Context 
The current mongodb data model has several elements which are structured together with Pongo Model. In order to have the data model evolve without affecting the existing platform, we will have to go through certain guidelines. These guidelines must be looked and followed at the time of development.

The current data model exists in `org.ossmeter.repository.model`. We expect any change here, if done, should not affect the rest of the modules. In general the safest way would be to create another database collections, separated from the existing model.

## Model Evolution
We will propose here two ways of doing new model. 

### CASE 1 : With the existing model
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

If we would like to add one more attribute to the element `ProjectError`, we could add one of the attribute in this model, for example :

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
Here we learnt ways to modify model in the Crossminer platform. We could also know more about the access of data with the Pongo APIs here [link](https://github.com/crossminer/crossminer/wiki/Access-to-MongoDB-database-using-PONGO) .


 