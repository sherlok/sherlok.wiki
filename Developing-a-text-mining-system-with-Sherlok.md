### Goals

### Comparison to other systems

### Examples 

Check the examples first


### Tests

### Development cycle

The goal of Sherlok is to allow quick prototyping and rapid iteration cycles when developing new text mining system. A typical iteration looks like this:

1. identify a problem
1. update the pipeline script or
1. update the [local](Ruta-scripting-language#local-resources) resources or
1. update the [remote](Architecture-and-Concepts#external-resources--configuration-variables) resources
    1. then you need to reload the resources  (e.g. with `curl -X DELETE http://localhost:9600/clean/runtime_resources`, see [REST routes](REST-Queries#list-of-available-rest-queries))
1. write more tests to ensure that the above modifications are working.
1. go back to 1. and keep iterating until