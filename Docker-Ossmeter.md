
This page lists information about the Ossmeter docker image. It should be noted that the generated image uses the old [Ossmeter binaries](https://github.com/ossmeter/ossmeter) and will not be updated -- all new development will go into the Crossminer repository.

The Docker image is composed of 4 services: 

* oss-web: corresponds to the service of OSSMETER platform website.
* oss-app: service running api server and the orchestrator of OSSMETER slave instances.
* oss-slave: service corresponding to the OSSMETER slaves responsible for the analysis of software projects. There can be several slaves serving the same master for load balancing.
* oss-db: service responsible for the the storage of OSSMETER data. Uses a MongoDB image.

## Running the Ossmeter docker image

The easiest way to build the full stack is to run the docker-compose file:



## Building the Ossmeter docker image

Two containers actually need to be created.

### oss-platform

Build the image from the oss-platform directory:

```
$ docker build -t bbaldassari/ossmeter-platform .
Sending build context to Docker daemon  3.072kB
Step 1/5 : FROM openjdk:8-jdk
```

### oss-web

Build the image from the oss-web directory:

```
$ docker build -t bbaldassari/ossmeter-web .
Sending build context to Docker daemon  3.072kB
Step 1/7 : FROM openjdk:8-jre-alpine
```

## Continuous integration

