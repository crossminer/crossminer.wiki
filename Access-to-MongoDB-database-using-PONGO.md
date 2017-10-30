## When to use ?
These guidelines are to be used to describe access to MongoDB database. In Crossminer platform we go through PONGO, a template based Java POJO generator. With Pongo we can define the data model which generates strongly-typed Java classes. In the guidelines we will go through the necessary steps to utilize these java classes in the crossminer modules.

## Point by point guidelines
1. We will take a small example of Pongo Model "**Metricdepend**" to walkover through these guidelines. The sample model is the abstract database model to handle the Metric dependencies. To learn about developing a model, we can go through the quick tutorial here [5 mins tutorial](https://github.com/kolovos/pongo/wiki/5-Minute-Tutorial). The small **Metricdepend** model is as shown below :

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

2. Once we have a model, we generate the Java classes using the Pongo jar files which can be downloaded from the Pongo github repository here [Pongo Download](https://github.com/kolovos/pongo/wiki/How-to-Use)


3. The pongo java files can be generated using command `java -jar pongo.jar metricdepend.emf`


4. Now we have the model with the generated Java classes, that could be added in the plugin dependency xml file of the module, where we have to use this data model.

<a href="http://ibb.co/kEi236"><img src="http://preview.ibb.co/ccjWwR/Pongo_dependency_addition.png" alt="Pongo dependency addition" border="0" /></a>

To do that, as highlighted above, we go through the plugin.xml to add dependencies.


5. The classes could be imported in our work classes.

<a href="http://ibb.co/nkDKi6"><img src="http://preview.ibb.co/hs1iAm/Pong_import_pacakage.png" alt="Pong import pacakage" border="0" /></a>


6. To start with, create the mongo instance 

`Mongo mongo = new Mongo();`


7. We drop the database in the beginning to be sure to have a fresh database.

`mongo.dropDatabase("metricprovider");`


8. We can now create the instance of the classes from database classes.

`MetricProvider metricprovider = new MetricProvider(mongo.getDB("metricprovider")); `


9. Now we have the instances where we can use API calls from the java file with getters and setters, basically defined in the java database classes. A small example here :

```
MetricProviderDesc metricproviderdesc = new MetricProviderDesc();
metricproviderdesc.setName("MetricNameTEST");
metricproviderdesc.setDescription("MetricDescriptionTEST");
```

As we see in the above code snippet, we could set and get the field values from the database with the API from the java classes.
 
10. At the end we sync the underlying database.

```
metricprovider.sync(true);
```
 

## Comment
This wiki has dealt with the access of MongoDB database using PONGO. To continue learning how to modify and make a new model with Pongo, we have another page here ... . 