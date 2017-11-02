## When to use ?
In Crossminer platform we go through PONGO, a template based Java POJO generator to access MongoDB database. With Pongo we can define the data model which generates strongly-typed Java classes. In the following guideline, we will go through the necessary steps to utilize these java classes in the crossminer modules.

## Context
We will take a small example of Pongo Model "**Metricdepend**" to use in the guidelines below. The sample model is the abstract database model to handle the Metric dependencies. To learn about developing a model, we can go through the quick tutorial here [5 mins tutorial](https://github.com/kolovos/pongo/wiki/5-Minute-Tutorial). The small **Metricdepend** model is as shown below :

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
The above model has the main Node MetricProvider which has list of Metrics MetricProviderDesc which has attributes  description, name and list of dependent metricproviders.

Once we have a model, we generate the Java classes using the Pongo jar files which can be downloaded from the Pongo github repository here [Pongo Download](https://github.com/kolovos/pongo/wiki/How-to-Use)

## Steps

### Add dependencies

1. We make sure the mongo jar files are added with Pongo.

<a href="http://imgbb.com/"><img src="http://image.ibb.co/kqmriG/MongoJAr.png" alt="MongoJAr" border="0" /></a>

2. Now we have the model with the generated Java classes, that could be added in the plugin dependency xml file of the module, where we have to use this data model.

<a href="http://ibb.co/kEi236"><img src="http://preview.ibb.co/ccjWwR/Pongo_dependency_addition.png" alt="Pongo dependency addition" border="0" /></a>

To do that, as highlighted above, we go through the plugin.xml to add dependencies.


3. The classes could be imported in our work classes.

<a href="http://ibb.co/nkDKi6"><img src="http://preview.ibb.co/hs1iAm/Pong_import_pacakage.png" alt="Pong import pacakage" border="0" /></a>

### Database Initialization

#### Initialization without OSGI
1. To start with, create the mongo instance 

`Mongo mongo = new Mongo();`


2. We drop the database in the beginning to be sure to have a fresh database.

`mongo.dropDatabase("metricprovider");`

#### Initialization with OSGI

1. Create the Mongo instance.

`mongo = Configuration.getInstance().getMongoConnection();`

2. To associate with Platform.

`platform = new Platform(mongo); `

### Database Operation

#### CREATE
We create the instance of the classes from the database classes.

`MetricProvider metricprovider = new MetricProvider(mongo.getDB("metricprovider")); `

#### WRITE
Now we have the instances where we can use API calls from the java file with getters and setters, basically defined in the java database classes. A small example here :

```
MetricProviderDesc metricproviderdesc = new MetricProviderDesc();
metricproviderdesc.setName("MetricNameTEST");
metricproviderdesc.setDescription("MetricDescriptionTEST");
```
#### READ
We read the values using getters from the classes generated.

`String desc = metricproviderdesc.getDescription();`

#### UPDATE
 
At the end we sync the underlying database.

```
metricprovider.sync(true);
```

## Comment
This wiki has dealt with the access of MongoDB database using PONGO. To continue learning how to modify and make a new model with Pongo, we have another page here ... . 