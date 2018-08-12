##### This page contains the weekly progress reports for my GSoC-2018 project on TabList-Extractor


## Progress Record

### Community Bonding:

##### 23rd April- 13th May:

Analysed the working of both the projects i.e, list-extractor and table-extractor for better understanding. Gone through the code again to get to know about all the modules and methods present. Discussed the timeline, project development flow and objectives with mentors.

### Coding Period:

#### Week1 (14th May - 20th May):

* **[14 May]:** Analysed the cause of the error while executing the jsonpedia_wrapper.java with different java versions.
* **[15 May]:** Defined the common input parameters for fusing both the extractors and coded them up to parse accordingly.
* **[16 May]:** Examined the whole working flow of both the projects to decide where and how to merge these two extractors.
* **[17-18 May]:** Extracting the resource lists of a particular domain through sparql query, and storing them in a file for future use. Serialized both the parsers, so that list-extractor's `wikiParser` runs after table-extractor's `HtmlTableParser`.
* Next week I will work upon logging the messages during execution of both the parsers and store both the parsed information (so there wouldn't be a need to again parse the wikipedia pages in future phase) in a suitable format.

#### Week2 (21th May - 27th May):

* **[21-22 May]:** Fused both the parsers and stored the parsed information in json format. Added some log statements during the parsing phase. 
* **[23-24 May]:** Writing parse information iteratively into file in chunks so as not to utilise more memory.
* **[25-26 May]:** Analysed the dictionary structures of both the extractors and their usage. Examined different possible common dictionary structures and finalised one structure after discussing with mentors.
* In next week I will be fusing the dictionaries so that both extractors can make use of a single dictionary format.

#### Week3 (28th May - 3rd Jun):

* **[30-31 May]:** Came up with an idea of implementing the fused mapping process. Analysed all the present mappers of list extractors to merge into one generalised mapper. 
* **[1 Jun]:** Migrated both dictionary's data into a single dictionary. Some mappers present in `mapper.py` of list extractor are migrated to `custom_mappers.json` file. For eg. `map_carrer`, `map_band_members`, `map_programs_offered`, `map_other_person_details`.
* **[2-3 Jun]:** Mapping the sections and headers with respect to the new dictionary format and storing these ontology mappings in a file `domain_explorer/domain_settings.py`. This would be helpful in editing ontology mappings or adding new ones which are absent in the actual dictionary.
* Next, I will be working on updating the ontology mappings as edited by the user in `domain_settings.py` and form rdf triples.

#### Week4 (4th Jun - 10th Jun):

* **[5-6 Jun]:** Update the mapping rules in the actual dictionary after the user edits the mappings in domain_setting.py file. Also, removed output_format parameter as it is of lesser use in the context of tablist extractor.
* **[7-8 Jun]:** Making the table extractor work on the new dictionary format for mappings and extraction process. Later serialize the RDF triples formed.
* **[9-10 Jun]:** Making the list extractor work on the new dictionary format for mappings and extraction process. Later serialize the RDF triples formed.
* In next week I will develop a GUI for the whole process.

#### Week5 (11th Jun - 17th Jun)(Evaluation Week):

* **[11 Jun]:** minor tweaks, added requirements.txt, updated readme and wiki.
* **[12 Jun]:** Added isbn mapper and alumni_professor mapper. Migrated mappings of alumni mapper to new dictionary .
* **[13-14 Jun]:** Went through documentation and tutorials of PyQt software.
* **[15 Jun]:** Designed the layout for the extraction process.
* **[16-17 Jun]:** Implemented the execution of extraction process from the interface.

#### Week6 (18th Jun - 24th Jun):

* **[19 - 20 Jun]:** Added another tab in the UI for utility functions helpful for extraction process. Designed layouts for accommodating all the utility functions.
* **[21 Jun]:** Added functionality for adding and editing the custom_mappers.
* **[22 Jun]:** Added functionality for adding and editing domains and their associated mappers, also now user can get list of all resources present in a domain.
* **[23 Jun]:** Added functionality to check if an ontology exists in Dbpedia ontology set. 
* **[24 Jun]:** Added form validation for various fields present in the GUI with error message.

#### Week7 (25th Jun - 1st Jul):

* **[27 Jun]:** In PyQt the contents are not dynamically resized by default. I Enabled dynamic resizing of GUI while the window shape is resized. Basically assigning proper defined layouts to all the contents.
* **[28-29 Jun]:** As suggested, the contents of domain_settings.py are displayed in tree-view format in GUI.
* **[30 Jun-1 Jul]:** Made only property column editable instead of all fields. Renamed the file settings.py to staticValues.py as suggested. Also, mappings migrated from table_extractor project consists of some redundant mappings (mappings of the format "section_name+ontology"), which are removed.

#### Week8 (2nd Jul - 8th Jul):

* Worked on the [issue](https://github.com/dbpedia/tablist-extractor/issues/2) where it gives an error while executing the jsonpedia_wrapper.jar in jsonpedia_convert() of wikiParser.py line 323. Works well with java8 but throws an error with java9. The stack trace of the error is as follows:

```
Exception in thread "main" java.lang.NoClassDefFoundError: com/machinelinking/main/JSONpediaException
 	at java.lang.Class.getDeclaredMethods0(Native Method)
 	at java.lang.Class.privateGetDeclaredMethods(Class.java:2701)
 	at java.lang.Class.privateGetMethodRecursive(Class.java:3048)
 	at java.lang.Class.getMethod0(Class.java:3018)
 	at java.lang.Class.getMethod(Class.java:1784)
 	at sun.launcher.LauncherHelper.validateMainClass(LauncherHelper.java:544)
 	at sun.launcher.LauncherHelper.checkAndLoadMain(LauncherHelper.java:526)
Caused by: java.lang.ClassNotFoundException: com.machinelinking.main.JSONpediaException
 	at java.net.URLClassLoader.findClass(URLClassLoader.java:381)
 	at java.lang.ClassLoader.loadClass(ClassLoader.java:424)
 	at java.lang.ClassLoader.loadClass(ClassLoader.java:357)
 	... 7 more
```

* I tried to find the root cause of the error but couldn't able to debug even after trying various combinations and techniques.
* An alternative of the function jsonpedia_convert(), which uses jsonpedia live services can be used until the issue is resolved.

#### Week9 (9th Jul - 15th Jul):

* There were both space and tab indentations in the code. Changed the entire project to space indentation to maintain consistency.
* Did additional validation in GUI.
* In GUI, during extraction of a resource after completion of a different resource gives combined mappings in the UI. That is due to the file (domain_settings.py) cache present. So, I had to invalidate the previous cache to get only the current resource values.
* Added tips in the Utilities tab of the GUI for better understanding to the user.

#### Week10 (16th Jul - 22nd Jul):

* Added comments in the project modules.

#### Week11 (23rd Jul - 29nd Jul):

* Completed commenting the code.
* Added checkbox to select either list/table extractor or both.
* Migrated extractor code to python3 (will commit after the whole porting completes).

#### Week12 (30th Jul - 5th Aug):

* Migrated the whole project to python 3 and PyQt5.
* Generating proper report after each phase.
* Updated readme and wiki.
* Wikipedia changed the tables structure and so the htmltableparser was modified so that it can extract data from
  the new format.

#### Week13 (6th Aug - 12th Aug):

* Fixed minor bugs in the project.
* Added new domain `BasketballPlayer` to the domains list and its appropriate mappers.
* Generated sample dataset for `BasketballPlayer`.

## Results

Following are the results obtained from extracting data from `BasketballPlayer` domain. During extraction 25 resources were taken into consideration.

```
REPORT:
           Total # resources analyzed: 25
           Total # tables found : 25
           Total # tables analyzed : 25
           Total # of table rows extracted: 236
           Total # of table data cells extracted : 1207
           Total # of exceptions extracting table's data : 0
           Total # of 'header not resolved' errors : 0
           Total # of 'no headers' errors : 3
           Total # of list sections found : 21
           Total # of 'no mapping rule' errors for section : 6
           Total # of 'no mapping rule' errors for headers : 34
           Total # of data cells extracted that needs to be mapped: 1207
           Total # of table's rows triples serialized : 198
           Total # of table's cells triples serialized : 990
           Total # of triples serialized : 1188
           Percentage of table mapping effectiveness  : 0.820
           Total # of lists elements found : 229
           Total # of list elements extracted : 138
           Percentage of list mapping effectiveness  : 0.603
```

## Challenges

* All the list mappers present in mapping_rules.py are not completely migrated to the new fused dictionary format (custom_mappers.json). Some are yet to be converted such as `HONORS`, `FILMOGRAPHY` etc.

* The ontology mappings shown in `domain_settings.py` file are obtained from searching only in `custom_mappers.json`. Some ontology mappings related to lists are left behind in `mapping_rules.py` (list's old dictionary). But during the extraction phase, ontology mappings are searched from both the dictionaries.

* Present project works only on java 1.8 version. For more details refer this [issue](https://github.com/dbpedia/tablist-extractor/issues/2)  

## Future Work

* Improving the GUI so that users can easily extract the triples from the resources.

* Support for more languages and domains by exploring new domains and adding their corresponding mapper functions/ontology mappings so that more data can be extracted.

* Improving the list parser and table parser so as to extract more information from the wiki pages.

## Progress

Progress pages of both list and table extractor projects can be found below:
 *  [GSoC 2017 table-extractor progress page](https://github.com/dbpedia/table-extractor/wiki/GSoC-2017:-Luca-Virgili-progress)
 *  [GSoC 2016 table-extractor progress page](https://github.com/dbpedia/extraction-framework/wiki/GSoC_2016_Progress_Simone "Progress")
 *  [GSoC 2017 list-extractor progress page](https://github.com/dbpedia/list-extractor/wiki/GSoC-2017:-Krishanu-Konar-progress)
 *  [GSoC 2016 list-extractor progress page](https://github.com/dbpedia/extraction-framework/wiki/GSoC_2016_Progress_Federica)
## Mentors

* Luca Virgili
* Krishanu Konar