As database system TableAnnotator is using mySQL. Database is created using DataBaseFileDrugs.sql. Currently name of the database is hardcoded (soon this will be changed and name, host and port of database will be imputed as parameter) and it should be named table_db_drugs.

The following picture presents our database ERR diagram:

![Image of database model](https://github.com/nikolamilosevic86/TableAnnotator/blob/master/DatabaseModel.png)

* OriginalArticle table contains original article stored as XML
* Article table contains basic information about article, including its title, authors, ids, abstract, etc.
* Author table contains information about article's authors. They are bound with foreign keys to article, since article may have multiple authors. 
* Affiliation and Email tables present the emails and affiliations of the authors. They are in separate tables because one author may have multiple emails or affiliations
* ArtTable table represents single table in the document. It contains basic general information about tables such as captions, footers, order of table in document. Also it contains structural and pragmatic type of the table
* Cell table presents single cell in the table. It is bound to the table it belongs by foreign key. It contains information about position, content and references to related cells in the table (headers, super-rows, stubs). Also, for simpler querying it contains concatenated content of all related headers, stubs, and super-rows. 
* CellRole table is actually just a dictionary of possible CellRoles. It contains only 4 values (Data, Header, Stub and Super-Row)
* CellRoles defines role of the cell. This is in separate table because one cell may have multiple roles (Data+Super-row, Stub+Super-row, Header+stub)
* Annotation table annotates the cell in the table. It contains span where is the word or phrase that is annotated. Also it contains some provenance information. More about annotation table you can find [here](https://github.com/nikolamilosevic86/TableAnnotator/wiki/Annotation-schema-including-provenience)