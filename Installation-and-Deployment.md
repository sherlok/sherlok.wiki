## Requirements

Sherlok requires a **Java 7 runtime** (JRE). Before you install Sherlok please check your Java version first by running (and then install/upgrade accordingly if needed):

    java -version

Depending on what pipelines are used, a typical Sherlok install takes **100-200 MB of disk space**. 

## Installation

Sherlok [releases](https://github.com/renaud/sherlok/releases) are standalone Java programs that run on multiple platforms (Windows, OSX, Linux). 

* Download and unzip the latest Sherlok [release](https://github.com/renaud/sherlok/releases)
* Run `bin/sherlok` (Unix), or `bin/sherlok.bat` (Windows)


## Deployment

At server startup, each Sherlok instance can be configured to start in one of 3 modes:

* master (default). In this mode, it is possible to edit ([CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete)) pipelines and bundles, as well as annotate text. This is the recommended mode for development.
* sealed (by using the `--sealed` flag). In *sealed* mode, all create, update and delete CRUD requests are blocked, meaning that the sealed Sherlok instance is 'read-only'. Sealed mode is useful if you have configured your Sherlok instance, and do not want to allow modifications (only annotating).
* slave (by setting the parameter `-master-url` to the url of a corresponding Sherlok master instance). A Sherlok slave server `GET`s all its configuration (pipelines, engines, bundles, resources) from the provided master instance. All `PUT` and `DELETE` requests are blocked, as in sealed mode. Slave mode is useful in a distributed environment, where stateless slave instances are configured from the master, and can be easily scaled up or down.

![](https://github.com/sherlok/sherlok/blob/master/docs/deployment.jpg)