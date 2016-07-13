Table Annotator contains three classes to annotate content of the tables. However, always first one that performs Functional and structural disentangling of the tables need to be applied. Other two use the results of the functional and structural annotations and additionally annotate text in the cells. 

## TableAnnotator (class:TablInExMain)
This class runs the disentangling process and performs functional and structural annotations. It can also perform some of the semantic annotations using DBPedia, Wordnet, SKOS resources or UMLS (MetaMap). However, it is not advisable to perform annotation using MetaMap by starting this class, since MetaMap on some special characters may crash, which will cause whole disentangling process to be interrupted and some features of it never used. Please use MetaMapAnnotatorMain for annotating text of cells using MetaMap. We have described how to run this class on the [separate wiki page](https://github.com/nikolamilosevic86/TableAnnotator/wiki/Installation-and-running-instructions). The Class is located under tablInEx package.

## Specific pragmatic classification (SpecPragmatic)

SpecPragmatic class can be used to perform pragmatic classification of the tables. It fills the SpecPragmatics field in the database. It does not need any parameters to run. It is located under package "classifiers"

## MetaMapAnnotatorMain

This class is used to annotated content of the cells using MetaMap. It will output id of the last annotated cell, so you can continue from there in annotation in case MetaMap crashes for some reason. The only argument is the id of the cell where you want annotation to continue from. It is heavily advisable to use this class for MetaMap annotation rather then settings that will set main disentangling class (class:TablInExMain) perform the MetaMap annotation. Prior running, ensure you have MetaMap server running. 