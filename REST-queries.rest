Here we summarise the different actions supported by Sherlok.

Quick Introduction to REST Queries With cURL
--------------------------------------------

`REST <http://en.wikipedia.org/wiki/Representational_state_transfer>`_ is a communication protocol, usually based on top of HTTP, that groups queries into *verbs* such as `GET`, `POST`, `PUT` or `DELETE`.

To communicate with such a protocol and a server like Sherlok, you can use the command line utility `cURL  <http://en.wikipedia.org/wiki/CURL>`_. A REST query is basically defined by a *verb-url* pair. The general structure of a command line instruction is::

    $ curl --header "Content-Type: <mime-type>" \
           --request <verb> \
           --data '<data>' \
           <url>

Or, in its short version::

    $ curl -H "Content-Type: <mime-type>" -X <verb> -d '<data>' <url>

Where we have:

<mime-type>
    An `Internet media type <http://en.wikipedia.org/wiki/Internet_media_type>`_ such as ``application/json``.

<verb>
    A HTTP verb such as `GET`, `POST`, `PUT` or `DELETE`.

<data>
    The data to be sent to the server.

<url>
    A specific URL, such as ``http://localhost:9600/test/bluima.sentence``, or ``http://localhost:9600/annotate/bluima.sentence?text=some text``. As you'll see below, the URL can contain parameters for the query.

When no data is expected for the query, both the header part and the data part of the query can be omitted. Furthermore, by default the verb is `GET`.

When using a `POST` REST query, Sherlok expect the data to be in `JSON <http://json.org/>`_ format. For example, for the annotate `POST` query defined below, the full cURL command would be::

    $ curl --request POST --header "Content-Type: application/json" \
           --data '{"text": "<TEXT GOES HERE>"}' \
           http://localhost:9600/annotate/bluima.sentence

The format of pipeline and bundle definition is described in the `Concepts <https://github.com/sherlok/sherlok/wiki/Architecture-and-Concepts#concepts>`_ section.

List of Available REST Queries
------------------------------

+---------------------+-----------+------------------------------------------------------------+
| Action              | Verb      | URL                                                        |
+=====================+===========+============================================================+
| Annotate            | GET       | ``/annotate/<pipeline>?text=<text>``                       |
+                     +-----------+------------------------------------------------------------+
|                     | GET       | ``/annotate/<pipeline>?text=<text>&version=<version>``     |
+                     +-----------+------------------------------------------------------------+
|                     | POST      | ``/annotate/<pipeline>``                                   |
+                     +-----------+------------------------------------------------------------+
|                     | Annotate the given ``<text>`` with the selected ``<pipeline>``.        |
|                     | (The <version> setting is optional.)                                   |
+---------------------+-----------+------------------------------------------------------------+
| List                | GET       | ``/pipelines``                                             |
+                     +-----------+------------------------------------------------------------+
|                     | Return a list of available pipelines.                                  |
+                     +-----------+------------------------------------------------------------+
|                     | GET       | ``/bundles``                                               |
+                     +-----------+------------------------------------------------------------+
|                     | Return a list of available bundles.                                    |
+                     +-----------+------------------------------------------------------------+
|                     | GET       | ``/resources``                                             |
+                     +-----------+------------------------------------------------------------+
|                     | Return a list of available RUTA resources.                             |
+---------------------+-----------+------------------------------------------------------------+
| Install             | POST      | ``/pipelines``                                             |
+                     +-----------+------------------------------------------------------------+
|                     | Uploads a new pipeline.                                                |
|                     | The data of the request is the JSON definition of the pipeline.        |
+                     +-----------+------------------------------------------------------------+
|                     | POST      | ``/bundles``                                               |
+                     +-----------+------------------------------------------------------------+
|                     | Uploads a new bundle.                                                  |
|                     | The data of the request is the JSON definition of the bundle.          |
+                     +-----------+------------------------------------------------------------+
|                     | POST      | ``/resources/<filename>``                                  |
+                     +-----------+------------------------------------------------------------+
|                     | Uploads a new RUTA resource as ``<filename>``.                         |
+---------------------+-----------+------------------------------------------------------------+
| Download            | GET       | ``/pipelines/<pipeline>/<version>``                        |
+                     +-----------+------------------------------------------------------------+
|                     | Downloads the given version of the mentioned pipeline definition.      |
+                     +-----------+------------------------------------------------------------+
|                     | GET       | ``/bundles/<bundle>/<version>``                            |
+                     +-----------+------------------------------------------------------------+
|                     | Downloads the given version of the mentioned bundle definition.        |
+                     +-----------+------------------------------------------------------------+
|                     | GET       | ``/resources/<filename>``                                  |
+                     +-----------+------------------------------------------------------------+
|                     | Downloads the given resource as a `application/octet-stream`.          |
|                     | Sherlok will set the Content-Disposition header field with the         |
|                     | appropriate filename.                                                  |
+---------------------+-----------+------------------------------------------------------------+
| Delete              | DELETE    | ``/pipelines/<pipeline>/<version>``                        |
+                     +-----------+------------------------------------------------------------+
|                     | Deletes the given version of the mentioned pipeline definition.        |
+                     +-----------+------------------------------------------------------------+
|                     | DELETE    | ``/bundles/<bundle>/<version>``                            |
+                     +-----------+------------------------------------------------------------+
|                     | Deletes the given version of the mentioned bundle definition.          |
+                     +-----------+------------------------------------------------------------+
|                     | DELETE    | ``/resources/<filename>``                                  |
+                     +-----------+------------------------------------------------------------+
|                     | Deletes the given resource.                                            |
+                     +-----------+------------------------------------------------------------+
|                     | DELETE    | ``/clean/resources/<type>``                                |
+                     +-----------+------------------------------------------------------------+
|                     | Deletes all resources downloaded by any `configuration variable`__     |
|                     | of kind <type>.                                                        |
+                     +-----------+------------------------------------------------------------+
|                     | DELETE    | ``/clean/resources``                                       |
+                     +-----------+------------------------------------------------------------+
|                     | Deletes all resources downloaded by any configuration variable.        |
+---------------------+-----------+------------------------------------------------------------+
| Test                | GET       | ``/test/<pipeline>``                                       |
+                     +-----------+------------------------------------------------------------+
|                     | Runs the tests associated with the given pipeline.                     |
+                     +-----------+------------------------------------------------------------+
|                     | POST      | ``/test``                                                  |
+                     +-----------+------------------------------------------------------------+
|                     | Upload a temporary pipeline and runs its tests.                        |
|                     | The pipeline is discarded afterward.                                   |
+---------------------+-----------+------------------------------------------------------------+
| Reload Sherlok      | GET       | ``/test/<pipeline>``                                       | 
| configuration       +-----------+------------------------------------------------------------+
|                     | Reload the configuration files.                                        |
|                     | Especially useful if they were modified manually.                      |
+---------------------+-----------+------------------------------------------------------------+

__ https://github.com/sherlok/sherlok/wiki/Architecture-and-Concepts#external-resources--configuration-variables
