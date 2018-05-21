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