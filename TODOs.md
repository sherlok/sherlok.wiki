## Sherlok

Sherlok is an open source service for text information extraction created at the [Blue Brain Project](http://bluebrain.epfl.ch/) to extend and popularise bluima engines. However, Sherlok is not restricted to neuroscience and as such, does not require any prior neuroscientific knowledge.

### REST-Based Service

The service, provided through a REST API, can be installed in-house by system administrators to
match the specific needs of researchers. From the user perspective, only a basic understanding of
the Hypertext Transfer Protocol (HTTP) is required to build queries used to communicate with
Sherlok.

### UIMA-Based Configurable Service

Internally, Sherlok processes the input text through [Unstructured Information Management Architecture (UIMA)](https://uima.apache.org/) engines or more generally through a [Rule-based Text Annotation (RUTA)](https://uima.apache.org/ruta.html) scripts. Both RUTA and UIMA are projects of the [Apache Software Foundation](http://www.apache.org/) focusing in analysing large volumes of unstructured information in order to discover knowledge that is relevant to an end user. While Sherlok focuses on the Java Frameworks for UIMA, it could be extended in the future to also support the C++ or Scaleout Frameworks.
