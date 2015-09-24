# Features

1. [Configuration File Structure](#configuration-file-structure)
2. [Python Server](#python-server)
    1. Storage/REST API
    2. Plugin Resolution
    3. Query Handling
    4. Updating
3. [Plugins](#plugins)
    1. [Plugin URN Specifications](#plugin-urn-specifications)
    2. [Plugin URN Resolver](#plugin-urn-resolver)
4. [Input Plugins](#input-plugins)
    1. [Multiple Input Panels](#multiple-input-panels)
    2. [Multiple Dataset Handling](#multiple-dataset-handling)
5. [Output Plugins](#output-plugins)
    1. Comparative Results Analysis
6. Update Plugins 
7. Environment UI Updates
8. Documentation

----

# Configuration File Structure

There will be two types of configuration files.

1. Datasets
2. Views

## Datasets

*Datasets* will contain only the information needed to connect to a SPARQL Endpoint including a source, prefixes, and variables. To make datasets easy to manage by humans a name and description are also included.

### Parameters

**type** ```dataset``` For dataset configuration files this is always equal to dataset.

**name** A unique string to identify the dataset when creating views. 

**description** A human discernible description of the data contained in the SPARQL dataset.

*Discussion: Possibly a URN specification would be a good idea for the name. However the URN would have to also be specific to the prefixes and source used. This does not seem as useful as these could*

**source** A URL for a SPARQL endpoint where the data is located at. This must conform to the standard SPARQL endpoint specifications. *link needed to specifications*

**prefixes** An associative array of prefixes that are commonly used when querying the dataset. These are accessible by plugins are always sent during queries. Format is ``` {"prefix_A":"prefix_a_long_form"} ```

**variables** An array of common variables used when querying your dataset. For example if your dataset contains books a *?books* variable would be helpful. 

*Discussion: Eventually more data about the variables should be added such as their default type (verb,subject, or object). We need a fuller understanding of what the text editor and other plugins can do with this information before dictating what information would be helpful to have in the configuration file.*

### Example

````

{
  "type":"dataset",
  "name": "fu-folio",
  "source": "http://folio.furman.edu/fuseki/folio/query",
  "description": "Furman University Classics Dataset",
  "prefixes": {
    "cts:": "http://www.homermultitext.org/cts/rdf/",
    "cite:": "http://www.homermultitext.org/cite/rdf/",
    "hmt:": "http://www.homermultitext.org/hmt/rdf/",
    "citedata:": "http://www.homermultitext.org/hmt/citedata/",
    "dcterms:": "http://purl.org/dc/terms/",
    "rdf:": "http://www.w3.org/1999/02/22-rdf-syntax-ns#",
    "xsd:": "http://www.w3.org/2001/XMLSchema#",
    "olo:": "http://purl.org/ontology/olo/core#"
  },
  "variables": {
    "?folio": [

    ],
    "?image": [

    ]
  }
}

````

## Views

*Views* will contain information for setting up the workplace in the environment. A view contain one or more datasets that are queried from the input plugins. The view can contain one or more input panels each with their own set of plugins and datasets. The view also dictates which plugins appear in the output panel.

### Parameters

**type** ```dataset``` For dataset configuration files this is always equal to dataset.

**name** A unique string to identify the view when displayed in lists. 

**description** A human discernible description of the data contained in the SPARQL dataset.

*Discussion: Possibly a URN specification would be a good idea for the name. However resolving it would require resolving the plugins and may not be extremely helpful. It would also restrict the human readability of the name when in a list. Possibly a separate viewURN parameter would work better.*

### Example

```

{
  "type":"view",
  "name": "Basic",
  "datasets": ["fu-folio"],
  "plugins": {
    "input":[
      {
        "plugins":["sparqplug-in-text","sparqplug-in-cts-browser"],
        "datasets":["fu-folio"]
      },{
        "plugins":["sparqplug-in-text","sparqplug-in-cts-browser"],
        "datasets":["fu-folio"]
      }
    ],
    "output":["sparqplug-out-json","sparqplug-out-citekit","sparqplug-out-table"],
    "detail":[],
    "update":[]
  },
  "citekitSRC": "svc-folio-cts",
  "cts": {
    "types": {
      "Editions": "cts:Edition",
      "Collections": "cite:CiteCollection",
      "Works": "cts:Work",
      "Text Groups": "cts:TextGroup",
      "Translations": "cts:Translation",
      "Image Collections": "cite:ImageArchive"
    }
  }
}

```

----

# Python Server

----

# Plugins

The true power of the SPARQL Environment is contained in the virtual limitless possibilities with plugins. By using URNs to represent plugins they will be easier to share. Implementations of the environments will require resolvers to determine which resources to retrieve for a given plugin.

## Plugin URN Specifications

``` urn:sparqplug:domain.type.name:version ```

**domain** A high level classification for the plugin that is consistent across plugins for the same dataset types. The domain can be multiple levels deep separated by periods. *Example: ```cts``` for the Canonical Text Services plugins.*

**type** The type of the plugin either *in* for input, *out* for output, or *up* for upload.

**name** A shorthand lowercase name for the plugin. This can not contain periods. *Example: ```table``` for the included environment plugin.*

**version** The version number for the plugin.

#### Examples

``` urn:sparqplug:sparqlenvironment.in.text:0.1 ``` URN for version 0.1 of the SPARQL Environments basic input text editor.

## Plugin URN Resolver

The resolver can take a URN and returns URLs for the proper resources needed to use the plugins. The resources are a JSON config file, at least one javascript file, and can optionally contain one or more css files. There will be a default URN Resolver provided with the SPARQL Environment but others can be written. Any resolver needs a repository of URNs mapped to the proper URLs.

### Default URN Resolver Library

The default URN resolver will be a standard javascript library relying on a ```library.json``` file to look up the file paths for the plugins. If someone wants to "install" a new plugin they will need to download it to the plugins folder and add the urn to the ```library.json``` file.

The resolver library will be appended to the standard environment object. Within the environment the resolver can be accessed like below:

```
environment.loadPlugin = function (urn) {
    var plugin = this.resolver.getPlugin(urn);
}

```

The plugins object will contain all the contents of the JSON config file and all of the resources needed for the plugin will also be downloaded.

### Alternative URN Resolver Library

A server could also support a resolver library. The server would store the contents of the library file in a database and the javascript library would query it and then load the resources.

----

# Input Plugins

## Multiple Input Panels

In order to better analysis data comparatively multiple results need to be queried. To create multiple results at the same time the environment can add multiple input panels. When an input panel creates a result set it gets sent to the output section. Each input panel operates separately and creates one or many result sets depending on the number of datasets it is querying.

![Example image of multiple input panels.](https://raw.githubusercontent.com/wcatron/SPARQL-Environment/master/release_0.2/example.tiff)

*Example image of multiple input panels with their own plugins."

## Multiple Dataset Handling

Plugins don't have to change to handle multiple datasets. Their goal is still to create a SPARQL Query. The panel will have a dropdown menu to select which datasets it is querying from defaulting to all.

```
{
   "plugins":["urn:sparqplug:sparqlenvironment.in.text:0.1"]
   "datasets":["dataset-a","dataset-b"]
}
```

----

# Output Plugins

Output plugins also need to be able to handle multiple results, however much like input plugins they show the cumulative results if needed.

## Comparative Results Analysis

Once there are multiple results to deal with plugins can be built with specific comparison tools. The Output plugins must be designed specifically to handle multiple results. A good example would be a table that lists the results side by side and highlights additions and subtractions.

----

# Update Plugins

Queries can be 

----

# Environment UI Updates

----

# Documentation

In an attempt to make SPARQL Environment easier for others to contribute to we will make a considerable effort to document the Javascript code using [JSDoc](https://github.com/jsdoc3/jsdoc).