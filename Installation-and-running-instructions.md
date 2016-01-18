## Prerequisites
For annotation it is necessary to install [MetaMap](https://metamap.nlm.nih.gov/) and [WordNet](https://wordnet.princeton.edu/). 

## Installation
1. Download zip file from https://github.com/nikolamilosevic86/TableAnnotator/releases/tag/0.2
2. Unzip folder
3. Check settings.cfg file and edit what is necessary
4. Check file_properties.xml (possibly no edit is necessary if WordNet is installed correctly and you run on Windows)

## Running
Command to run on dailymed data set: 
```
java -jar TableAnnotator.jar DrugLabelSmall\prescription dailymed
makestats -compexclassify -doie -ld -databasesave
```

Command to run on PMC data set: 
```
java -jar TableAnnotator.jar PMCDataPath PMC
makestats -compexclassify -doie -ld -databasesave
```