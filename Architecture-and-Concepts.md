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
* `domain`: useful to group pipelines together. Letters, numbers, slashes and underscore only
* `script`: a [Ruta](Ruta scripting language) (in this case it just calls 4 (engines)[#Engines])
* `output.include_annotations`: which annotations to include in the output JSON


### Bundles

A Bundle helps group together a set of library dependencies.

    {
      "name" : "dkpro.opennlp.en",
      "version" : "1.6.2",
      "description" : "all opennlp engines and models for English",
      "repositories" : {
        "dkpro" : "http://zoidberg.ukp.informatik.tu-darmstadt.de/artifactory/public-model-releases-local/"
      },
      "dependencies" : [ {
        "type" : "mvn",
        "value" : "de.tudarmstadt.ukp.dkpro.core:de.tudarmstadt.ukp.dkpro.core.stanfordnlp-gpl:1.6.2"
      }, {
        "type" : "mvn",
        "value" : "de.tudarmstadt.ukp.dkpro.core:de.tudarmstadt.ukp.dkpro.core.opennlp-asl:1.6.2"
      }, ... ]
    }
    
* Name: a unique name for this bundel. Letters, numbers and underscore only
* Version: a unique id for this bundle. Letters, numbers and underscore only
* Description (optional)
* Dependencies: a list of all the dependencies of this bundle 
* Repositories: additional maven repositories

Dependencies can optionally have the following formats: 

    { "mvn": "{group_id}:{artifact_id}:{version}"}
    { "git": "{git_url}:{revision_id}"}
    { "jar": "{jar_url_or_path}"}

* `mvn` corresponds to a released maven artifact, this is the default value.
* `git` can be any accessible git repository that contains a Maven project (TODO)
* `jar` corresponds to a local or remote jar (TODO)



### Engines

An engine performs a single text analysis step in a pipeline. Engines can be reused across different pipelines. This is how we can define its configuration settings:

    {
        "name": "opennlp.segmenter.en",
        "version": "1.6.2",
        "domain": "dkpro",
        "class": "de.tudarmstadt.ukp.dkpro.core.opennlp.OpenNlpSegmenter",
        "bundle": "dkpro.opennlp.en:1.6.2",
        "params" {
            "language": "en"
        }
    }

* Name: a unique name for this engine. Letters, numbers and underscore only
* Version: a unique id for this engine. Letters, numbers and underscore only
* Domain: useful to group engines together. Letters, numbers, slashes and underscore only
* Description (optional)
* Class: the Java UIMA class name of this engine
* Bundle: which bundle this engine comes from (see Bundle chapter below)
* Parameters: provides (or overwrites) the engine parameters. Some parameters are optionals, other are required (this is defined in the UIMA engine).