# Running the platform

This is a quick start guide to get the OSSMETER platform running from source.

Although these instructions may apply to other versions of Eclipse, they were tested under Eclipse Neon.3 with plug-in development support (Eclipse IDE for RCP Developers package).

A step-by-step video guide is also available at [https://youtu.be/3Ry4KKfNdYg](https://youtu.be/3Ry4KKfNdYg)

## Start MongoDB
You can download MongoDB from the [MongoDb website](http://www.mongodb.org/downloads).

Instructions for starting mongo can be found in the MongoDB [manual](http://docs.mongodb.org/manual/). For example:

````Shell
mongod --dbpath /data/db --port 27017
````

## Get the Code
Get the latest version of the code, and checkout the `dev` branch (please don't commit to the `master` branch: see [[Developer Guidelines|developer-guidelines]]):

If you are using __Linux / OS X__:
````Shell
git clone https://github.com/ossmeter/ossmeter.git ossmeter
cd ossmeter
git checkout dev
````

If you are using __Windows__ you need to do things differently due to Windows' long file name limit. In the Git shell:
````Shell
mkdir ossmeter
cd ossmeter
git init
git config core.longpaths true
git add remote origin https://github.com/ossmeter/ossmeter.git
git fetch
git checkout dev
````

## Setup Eclipse
Open Eclipse and import all projects from the top level directory of the OSSMETER code (`File -> Import -> Existing projects into workspace`), and wait for all the projects to compile without errors.

## Validate and Run the Platform
Open `org.ossmeter.platform.osgi/ossmeterfromfeature.product`
  * Click the `Validate...` icon in the top right of the product configuration editor (the icon is a piece of paper with a tick)
  * If things do not validate, there's something wrong -- get in touch :) Problems related to `org.eclipse.e4.core.di` aren't critical.
  * Then, click the `Export an Eclipse product` on the left of the `Validate...` button. Uncheck the `Generate p2 repository` checkbox, select a destination directory and validate. After a while, the OSSMETER platform will be generated in the selected directory.
  * The platform can then be run using the generated `eclipse` binary; it accepts the following arguments:
    * `-master`: Spawns a thread in charge of scheduling projects to slaves
    * `-slave`: Spawns a thread that registers with the master and analyses allocated projects
    * `-apiServer`: Starts up the client API on localhost:8182
  * To get a full platform running, first launch a master thread, then a slave, and finally the API server.

If you are developing code for the OSSMETER platform, be sure to check out the [[Developer Guidelines|developer-guidelines]].

## Run the dashboard
The following instructions show how to compile and run the dashboard web app:

  * Enter the `web/org-ossmeter-webapp/` directory within the OSSMETER repository.
  * Compile and package the web app using [sbt](http://www.scala-sbt.org/): `sbt package`.
  * Run the web app on port 9000 using sbt: `sbt start`
  * Navigate to `http://localhost:9000/`