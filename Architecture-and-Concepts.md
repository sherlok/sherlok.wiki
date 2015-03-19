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


