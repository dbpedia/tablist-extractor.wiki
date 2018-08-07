# Welcome to the tablist-extractor wiki!

## Overview

Wikipedia is a free online encyclopedia having humongous amount of information. Lots
of information are stored in form of lists and tables. So, there is a need to extract these
data and store them appropriately for developing a knowledge graph. As wikipedia pages
can be edited by anyone, no proper structure is followed while editing/creating the pages.
For extracting proper data from lists and tables, two separate projects were developed.
One for extracting data which are present in lists and another for extracting data present
in tables. These projects have different work-flows and employ different methods for
extracting the information. So, the main objective of this project is to develop a single
project which can extract lists data and tables data from wikipedia articles to form RDF Triples which can later be inserted in the Dbpedia dataset.

To use this extractor even for a person with limited knowledge of the project, a GUI is
developed so that we can walk them through the steps of extraction for forming appropriate
triples.

*The detailed progress report of my work and contributions (GSoC'18), can be found **[here](https://github.com/dbpedia/tablist-extractor/wiki/GSoC-18---Progress-Report)**. 

## Architecture

![](https://github.com/dbpedia/tablist-extractor/wiki/images/arch.jpg)

The extractor mainly consists of 3 steps:

* **Exploring Phase:** The purpose of this phase is to surf over resources of domain chosen by user (single resource, or a whole domain) and collect every list's and table's sections/headers met during its work. Then it prints in a output file ( `domain_settings.py` in `domain_explorer` folder) that contains all list sections  and table's headers ( that are grouped to simplify user work). 

* `domain_settings.py` consists of ontology mappings of all the required list's and table's sections/headers. On opening the file, we can see that each mapper has its own dictionary that has to be filled. You can observe that some fields are already filled. This means that `domainExplorer` has found that header in the dictionary or there exists a dbpedia property that has same name. User can add/edit the ontology mappings as required before actually extracting the RDF triples. After adding/editing mapping rules, we can start  with `domainExtractor` (that doesn't need any parameters).

* **Extraction Phase:** During this phase, the mappings are updated in the actual dictionary as edited by the user in `domain_settings.py`. Then it analyzes all the lists, tables present in the wiki pages and selects appropriate mappers and maps the sections/headers present to form RDF triples which are later serialized into RDF graph.

## How to run tablist-extractor

### Exploring Phase

In this phase, the program will analyze the tables, lists information present in wiki pages and collects all the ontology mappings required to form RDF triples.

`python domainExplorer.py [collect_mode] [resource] [language]`

* `collect_mode`: `s` or `t`
	* Use `s` for a single resource and `t` for a whole topic/ domain.

* `resource`: a string representing a class of resources from DBpedia ontology, or a single Wikipedia page of an actor/writer. 

* `language`: `en`, `it`, `de` etc. (for now, available only some languages, for selected domains)

    * a two-letter prefix corresponding to the desired language of Wikipedia pages and SPARQL endpoint to be queried.

* Arguments to specify what data to be extracted. Default values are true.

    * `-t`: a boolean which mentions if tables data are to be extracted or not. Default value is "true".

    * `-l`: a boolean which mentions if lists data are to be extracted or not. Default value is "true".

By running the above command, the mappings required for creating triples are stored in `domain_settings.py` file of `domain_explorer` directory. `domain_settings.py` contains all sections and headers found in exploration of the domain. You will observe a dictionary structure and some fields that have to be filled.

* Next step is to fill `domain_settings.py`. Remember that you are writing mapping rules, so you are making an association between a table's/list's header (or sections) with a dbpedia ontology property.

* After completion of the above step, we are ready for the next phase.

### Extraction Phase

This script reads all the parameters present in `domain_explorer/domain_settings.py` and saves a .ttl file that contains RDF triples obtained by domain's analysis.

`python domainExtractor.py`

The above command creates a .ttl file for the respective resources in the `Extracted` folder.

### Examples

* `python domainExplorer.py s Kobe_Bryant en`

* `python domainExplorer.py s William_Gibson en`

### GUI

A GUI is developed which helps the user extract triples in a simpler way. It also contains some utility functions helpful for the extraction process, which are further discussed below.

#### Extraction

![](https://github.com/dbpedia/tablist-extractor/wiki/images/Extractor_GUI.jpg)

* **Step 1 :** Initially we have to provide resource/domain name, collect mode, language and checkbox to specify to extract tables and/or lists data. Then on clicking the `Explore` button, domain is explored and the corresponding sections/headers of tables/lists are shown in the right panel with their respective ontology mappings.

* **Step 2 :** Now, we can edit the ontology mappings of the section/headers and save them.

* **Step 3 :** Finally, on clicking `Extract Triples`, mappings edited in the above step gets updated in the main dictionary and then the triples are generated and stored in a .ttl file. 

#### Utilities

![](https://github.com/dbpedia/tablist-extractor/wiki/images/Utilities_GUI.jpg)

* In `Add/Edit Mappers` section, we can select a mapper from the list and we get the all the information regarding the mapper such as list headers, table sections, ontology mappings etc,. Basically the contents of custom_mappers.json of that mapper. You can edit the existing mappers and click `Save` button to update. If we want to add a new mapper, you just write a new mapper name in the `Mapper Name` field and fill all the fields required below and click `Save` button.

* In `Add/Edit Domain` section, select a domain from the list and we get all the mappers associated with the domain. We can edit the mappers associated with it and click `Save` button to update.

* In `Check Existence of Ontology` section, we can check if a given word is a valid Dbpedia ontology or not.

* In `List of Resources in a Domain` section, we can get all the resources associated with that domain. 
### Notes

* If everything goes well, three files are created in `/Extracted` folder : two log file (one for domainExplorer and one for domainExtractor) and a .ttl file containing the serialized rdf data set.

### Attributions for 3rd party tools:

This project uses 2 other existing open source projects.

* **JSONpedia**, a framework designed to simplify access at MediaWiki contents transforming everything into JSON. Such framework provides a library, a REST service and CLI tools to parse, convert, enrich and store WikiText documents. 

The software is copyright of Michele Mostarda (me@michelemostarda.it) and released under Apache 2 License.
Link : [JSONpedia](https://bitbucket.org/hardest/jsonpedia)

* **JCommander**,  a very small Java framework that makes it trivial to parse command line parameters. 

Contact Cédric Beust (cedric@beust.com) for more information. Released under Apache 2 License.
Link : [JCommander](https://github.com/cbeust/jcommander)

### Requirements

* **[RDFlib](http://rdflib.readthedocs.io/en/stable/gettingstarted.html)** (v. >= 4.2) 
* **[lxml library](http://lxml.de/lxmlhtml.html)** (v. 3.6)
* **[PyQt5](http://pyqt.sourceforge.net/Docs/PyQt5/)**
* Python 3, Java 1.8
* Stable internet connection