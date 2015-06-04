# Architecture

![](https://github.com/sherlok/sherlok/blob/master/docs/architecture.jpg)



# Concepts

### Pipelines

A pipeline describes the steps to perform a text mining analysis (e.g. split words, remove determinants, annotate locations, ...). For example, the pipeline below first performs some preprocessing: segmenting raw text in sentences and tokens (words), then tagging words with their corresponding [part-of-speech](http://en.wikipedia.org/wiki/Part-of-speech_tagging). This preprocessing is then used by two [named entity recognizers](http://en.wikipedia.org/wiki/Named-entity_recognition) (NERs) that identify *persons* and *location*.

    {
      "name" : "opennlp.ners.en",
      "version" : "1.7.0",
      "description" : "annotates English persons and locations using OpenNLP models",
      "domain" : "dkpro",
      "script" : [
        "ENGINE opennlp.segmenter.en:1.7.0;",
        "ENGINE opennlp.pos.en:1.7.0;".
        "ENGINE opennlp.ner.person.en:1.7.0;",
        "ENGINE opennlp.ner.location.en:1.7.0;"
     ],
      "output" : {
        "include_annotations" : [ "de.tudarmstadt.ukp.dkpro.core.api.ner.type.NamedEntity" ]
      }
    }


* `name`: a unique name for this pipeline. Letters, numbers and underscore only
* `version`: a unique id for this pipeline. Letters, numbers and underscore only
* `description` (optional)
* `language` (optional, defaults to 'en'): which ISO language this pipeline works for
* `domain`: useful to group pipelines together. Letters, numbers, dots, slashes and underscore only
* `script`: a [Ruta](Ruta scripting language) (in this case it just calls 4 [engines](#engines))
* `output.include_annotations`: which annotations to include in the output JSON


### Bundles

A Bundle helps group together a set of library dependencies.

    {
      "name" : "dkpro.opennlp.en",
      "version" : "1.6.2",
      "description" : "all opennlp engines and models for English",
      "domain" : "dkpro/en",      
      "repositories" : {
        "dkpro" : "http://zoidberg.ukp.informatik.tu-darmstadt.de/artifactory/public-model-releases-local/"
      },
      "dependencies" : [ {
        "value" : "de.tudarmstadt.ukp.dkpro.core:de.tudarmstadt.ukp.dkpro.core.stanfordnlp-gpl:1.6.2"
      }, {
        "value" : "de.tudarmstadt.ukp.dkpro.core:de.tudarmstadt.ukp.dkpro.core.opennlp-asl:1.6.2"
      }],
      "engines" : [
         ... (see below)
      ]
    }

* `name`: a unique name for this bundle. Letters, numbers and underscore only
* `version`: a unique id for this bundle. Letters, numbers and underscore only
* `description` (optional)
* `domain`: useful to group pipelines together. Letters, numbers, dots, slashes and underscore only
* `repositories`: additional maven repositories
* `dependencies`: a list of all the dependencies of this bundle 

Dependencies have the following formats: 

    { "mvn": "{group_id}:{artifact_id}:{version}"}
    { "git": "{git_url}:{revision_id}"}
    { "jar": "{jar_url_or_path}"}

* `mvn` (default) corresponds to a released maven artifact
* `git` can be any accessible git repository that contains a Maven project ([TODO](https://github.com/sherlok/sherlok/issues/4))
* `jar` corresponds to a local or remote jar ([TODO](https://github.com/sherlok/sherlok/issues/4))



### Engines

An engine performs a single text analysis step in a pipeline. Engines can be reused across different pipelines. This is how we can define its configuration settings:

    {
        "name": "opennlp.segmenter.en",
        "version": "1.6.2",
        "class": "de.tudarmstadt.ukp.dkpro.core.opennlp.OpenNlpSegmenter",
        "params" {
            "language": "en"
        }
    }

* `name`: a unique name for this engine. Letters, numbers and underscore only
* `version`: a unique id for this engine. Letters, numbers and underscore only
* `description` (optional)
* `class`: the Java UIMA class name of this engine
* `parameters`: provides (or overwrites) the engine parameters. Some parameters are optionals, other are required (these are defined in the UIMA engine).

### External Resources & Configuration Variables

If an engine or a pipeline script requires some external resources, Sherlok can fetch them automatically, provided that the bundle or pipeline definition contains a *configuration variable*. Those variables are local to their configuration file.

Configuration variables go in the `config` top-level JSON object as follows:

    {
      ...
      "config": {
        "aName": {
          "type": "text", 
          "value": "a value"
        },
        "anotherName": {
          "type": "git", 
          "url": "an URL",
          "ref": "a Git object"
        },
        "yetADifferentName": {
          "type": "http", 
          "url": "an URL"
        },
        ...
      }
      ...
    }

* `name`: the variable name must be unique in the bundle/pipeline definition; only alphanumeric or underscore characters are allowed;
* `type`: (optional) can be either `text` (default), `git`, `http`;
* if `type` is `text`, then the `value` key must be present.
* if `type` is `git`, then the `url` key must be present. `ref` is optional (default value is `master`) and denotes a Git object such as a branch, a tag or a commit SHA;
* if `type` is `http`, then the `url` key must be present and can refer to either a HTTP or a HTTPS URL.
* optionally, `"mode": "ruta"` can be present inside `git` and `http` variables to activate the [RUTA mode](https://github.com/sherlok/sherlok/wiki/Architecture-and-Concepts#ruta-mode).

Then the `name` can be used in both engines' parameter values and pipelines' scripts by writing `$name`.

To illustrate concretely how they are defined and use we propose the following two examples. 

#### Bundle Example

Excerpt from [`config/bundles/bluima.preprocessing_0.1.json`](https://github.com/sherlok/sherlok/blob/master/config/bundles/bluima.preprocessing_0.1.json):

    {
      "name": "bluima.preprocessing",
      "domain": "bluima",
      "version": "1.0.1",
      "dependencies": [
        {
          "value": "ch.epfl.bbp.nlp:bluima_opennlp:1.0.1"
        }
      ],
      "config": {
        "bluima": {
          "type": "git", 
          "url": "https://github.com/BlueBrain/bluima_resources.git",
          "ref": "master"
        },
        "chunker" : {
          "value": "opennlp/chunker"
        }
      },
      "engines": [
        {
          "name": "ChunkAnnotator",
          "description": "OpenNLP Chunker provides chunks to tokens in IOB format (e.g. B-NP, I-VP)",
          "class": "ch.epfl.bbp.uima.ae.ChunkAnnotator",
          "parameters": {
            "posTagSetPreference": [
              "de.julielab.jules.types.GeniaPOSTag"
            ],
            "modelFile": [
              "$bluima/$chunker/Chunker_Genia.bin.gz"
            ]
          }
        }
      ]
    }

Here, when the `ChunkAnnotator` engine is instantiated in a pipeline, Sherlok will clone `BlueBrain/bluima_resources` inside a subdirectory of `config/runtime/git` and replace all the occurrences of `$bluima` by the full path to this subdirectory.

And since `$chunker` simply to a text variable, it will be substituted by `opennlp/chunker`.

#### Pipeline Example

Here we show how configuration variable can be used in pipeline. Notice that the RUTA mode is enabled.

    {
      "name" : "countries",
      "version" : "1",
      "description" : "Example that annotates countries",
      "domain" : "examples",
      "config" : {
        "countries" : {
          "type" : "http",
          "url" : "https://gist.githubusercontent.com/mantognini/a63ba8aa0ff1e08c4144/raw/5204299af09b9d5f0c20c54f57ec8de16d326a45/countries.txt",
          "mode" : "ruta"
        }
      },
      "script" : [
        "WORDLIST CountriesList = '$countries';",
        "DECLARE Country;",
        "Document{-> MARKFAST(Country, CountriesList)};"
      ]
    }

#### Ruta Mode

As hinted above, configuration variable can activate the "RUTA mode". What it does is, instead of substituting configuration variables by a full path they are replaced by a relative path to RUTA's `resourcePaths` parameter that Sherlok use. This is mandatory when working with external resources directly in RUTA scripts.

Engines should not require this mode to be enabled.

#### Supporting More Kinds of Configuration Variables

Currently Sherlok only supports `git`, `http` and `text` kinds of configuration variable. Extending the support to other communication protocol is relatively easy.

If you want to add support for `<insert protocol name here>` protocol. The first thing to do is create a class subclassing `org.sherlok.config.ConfigVariable` and implement its `getProcessedValue()` methods. When executed, this function should download (if not in cache) the remote resource and save them on disk under the `config/runtime/<protocol>/` folder. Let's call this new class `ProtocolConfigVariable`.

Then, `org.sherlok.config.ConfigVariableFactory` needs to be updated as follow:

 1. the `factory()` method should return an instance of `ProtocolConfigVariable` when the `type` of the configuration variable is `<protocol>`;
 2. if applicable, the `cleanerFactory()` method should return an object implementing `ConfigVariableCleaner` and its `clean()` method, which removes all the downloaded files via this `<protocol>`.

The rest is automatically handled by the Sherlok.