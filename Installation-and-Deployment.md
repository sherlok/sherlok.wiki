## Requirements

Sherlok requires a **Java 7 runtime** (JRE). Before you install Sherlok please check your Java version first by running (and then install/upgrade accordingly if needed):

    java -version

Depending on what pipelines are used, a typical Sherlok install takes **100-200 MB of disk space**. 

## Installation

Sherlok [releases](https://github.com/renaud/sherlok/releases) are standalone Java programs that run on multiple platforms (Windows, OSX, Linux). 

* Download and unzip the latest Sherlok [release](https://github.com/renaud/sherlok/releases)
* Run `bin/sherlok` (Unix), or `bin/sherlok.bat` (Windows)

## Scaleout

In order to run a Sherlok text mining application at any scale, Sherlok can be deployed in a distributed setup where one Sherlok service acts as the _master_ node and all other deployed Sherlok instances (_slaves_) pull their configurations (pipelines, engines, bundles, resources) from the provided master instance. The workload is distributed on the slaves through a load balancer and slaves can be dynamically added or removed, depending on the workload. 

## Deployment

At server startup, each Sherlok instance can be configured to start in one of 3 modes:

* master (default). In this mode, it is possible to edit ([CRUD](http://en.wikipedia.org/wiki/Create,_read,_update_and_delete)) pipelines and bundles, as well as annotate text. This is the recommended mode for development.
* sealed (by using the `--sealed` flag). In *sealed* mode, all create, update and delete CRUD requests are blocked, meaning that the sealed Sherlok instance is 'read-only'. Sealed mode is useful if you have configured your Sherlok instance, and do not want to allow modifications (only annotating).
* slave (by setting the parameter `-master-url` to the url of a corresponding Sherlok master instance). A Sherlok slave server `GET`s all its configuration (pipelines, engines, bundles, resources) from the provided master instance. All `PUT` and `DELETE` requests are blocked, as in sealed mode. Slave mode is useful in a distributed environment, where stateless slave instances are configured from the master, and can be easily scaled up or down.

![](https://github.com/sherlok/sherlok/blob/master/docs/deployment.jpg)

## Security & ACL

The sealed mode is convenient to completely freeze the configuration of Sherlok, preventing users to update, add or remove pipelines. However, a system administrator might want more flexibility in the users' access rights. Instead of using a unique, binary settings for all users, one could wish to use a more fine grained [access control list](http://en.wikipedia.org/wiki/Access_control_list) (ACL).

Because many good ACL systems exist, such as the standard unix users or LDAP-based ACL, and have different use cases, Sherlok gives the opportunity to the sysadmin to use their prefered system by creating a proxy, which can be directly integrated inside a firewall if necessary, to filter REST queries.

This way, it is up to the proxy layer to use the underlying ACL system, whatever it is.