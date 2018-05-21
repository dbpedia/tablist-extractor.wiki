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

