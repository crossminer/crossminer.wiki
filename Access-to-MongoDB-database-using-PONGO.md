## When to use ?

This guideline present how to the CROSSMINER Platform can access to his data stored in a MongoDb data base. The guideline describe how to create a connection to the MongoDb database and how to perform CRUS operation on platform datas.

## Context

The CROSSMINER platform use a MongoDb data base to store his data. We go through **PONGO**, a template based _Java POJO generator_ to access **MongoDB** database. With Pongo we can define the data model which generates strongly-typed Java classes.

In this guideligne, we will present two case : 
* The access to MongoDb Document on from aneclipse plugin integrate to the CROSSMINER platform.
* The access to MongoDb Document on from an external Java application.
Then we will present how to preform basic CRUD operation with a PONGO Java data model.

We consider that the PONGO Java data model already exist. If it's not the case , please refer the fooling guideline to create the data model : https://github.com/crossminer/crossminer/wiki/Extend-MongoDB-Data-Model

## You want to access to MongoDB Document from an Eclipse Plugin ?

### 1. Add a dependency to the Java Data Model

### 2. Initiate a Connection to the Data Base


## You want to access to MongoDB Document on from an External Java Application ?

### 1. Add a dependency to the Java Data Model

### 2. Initiate a Connection to the Data Base

## Basic CRUD with a PONGO Java data model

### 1. CREATE

### 2. READ

### 3. UPDATE

### 4. DELETE


### Add dependencies

1. Generated Java classes from Pongo could be added in the plugin dependency xml file of the module, where we have to use this data model.

<a href="http://ibb.co/kEi236"><img src="http://preview.ibb.co/ccjWwR/Pongo_dependency_addition.png" alt="Pongo dependency addition" border="0" /></a>

To do that, as highlighted above, we go through the `plugin.xml` to add dependencies. We add them in the required plugins in the dependencies.


2. The classes could be imported in our work classes.

<a href="http://ibb.co/nkDKi6"><img src="http://preview.ibb.co/hs1iAm/Pong_import_pacakage.png" alt="Pong import pacakage" border="0" /></a>

### Database Initialization

#### Initialization without OSGI
This is for the applications not integrated in the Crossminer platform.

<a href="http://imgbb.com/"><img src="http://image.ibb.co/kqmriG/MongoJAr.png" alt="MongoJAr" border="0" /></a>

We add the Mongo Jars to fullfil the dependencies and create an instance of Mongo. 

`Mongo mongo = new Mongo();`


#### Initialization with OSGI
For the module integrated in the platform, we create the Mongo instance with class Configuration.

`mongo = Configuration.getInstance().getMongoConnection();`

In Ossmeter platform, we could associate Mongo instance with the Platform instance as

`platform = new Platform(mongo); `

### Database Operation
We explain here the database operations create, read, write/update.

#### CREATE
We create the instance of the database in the following way.

`MetricProvider metricprovider = new MetricProvider(mongo.getDB("metricprovider")); `

Where `metricprovider` is the database and `mongo` is the instance of the mongodb.

After doing write/update data operations in the database, we do :

`
metricprovider.sync(true);
`

#### WRITE
Now we have the instances where we can use API calls from the java file with getters and setters, basically defined in the java database classes. A small example here :

```
MetricProviderDesc metricproviderdesc = new MetricProviderDesc();
metricproviderdesc.setName("MetricNameTEST");
metricproviderdesc.setDescription("MetricDescriptionTEST");
```
#### READ

##### CASE 1
We read the values using getters from the classes generated. This is possible only when we have the Pongo generated Java Class instance. 

`String desc = metricproviderdesc.getDescription();`

##### CASE 2
To read the values when we do not have the instances of 'generated Pongo Java classes' in the working class, we will have to access through the MongoDB `findone` query.

`DBObject p = projectRepo.getProjects().getDbCollection().findOne(query, ex);`

Above API call is an example taken from `org.ossmeter.platform.client.api/ProjectResource.java` to do a read for a particular document without having the instance of the class.

 


## Comment
This wiki has dealt with the access of MongoDB database using PONGO. To continue learning how to modify and make a new model with Pongo, we have another page here [link](https://github.com/crossminer/crossminer/wiki/Extend-MongoDB-Data-Model) . 