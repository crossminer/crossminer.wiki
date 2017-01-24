Configuration
-------------
- MongoDB installed & started
- Eclipse Neon.2

First steps
-----------
- Clone this repository
- In Eclipse: Import > Existing projects into workspace > (Select the repository root) > All
- Wait a while, everything should compile

MWE
---
This MWE starts the Platform and runs the analysis of Epsilon. It fills the database with some data that we can later query through the REST API or WebApp.

- In Eclipse:
- Open `org.ossmeter.rascal.test` -> `ossmeterfromfeature.product`
- Validate all plug-ins (errors on `org.eclipse.e4.core.di` can be safely ignored)
- Then Run (may take a while the first time due to repo cloning)
- When done, metric results are stored in the "project-name" (in this case, epsilon) database in MongoDB

Platform
--------
- In Eclipse:
- Open `org.ossmeter.platform.osgi` -> `ossmeterfromfeature.product`
- Validate all plug-ins (errors on `org.eclipse.e4.core.di` can be safely ignored)
- Then Run

REST API
--------
- Once the Platform is running, navigate to `http://localhost:8182` to query the REST API (e.g. `http://localhost:8182/projects/p/epsilon`)

Play WebApp
-----------
- (In terminal)
- `$ cd web/org.ossmeter.webapp/`
- `$ sbt run` (may take a while the first time)
- Then, navigate to `http://localhost:9000` to access the WebApp (e.g. `http://localhost:9000/p/epsilon`)
- Current issue: no graphs are displayed because the WebApp requests metrics for which there is "no visualization" in the database.
