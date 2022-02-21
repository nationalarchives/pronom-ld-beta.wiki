During the ALPHA phase of the project we were presented detailed documentation of the PRONOM 2020 project.
After an in depth analysis of the work previously delivered it was decided to move forward with the RDF/Linked Data approach and adopt the data model proposed.

For the database conversion an R2RML engine was chosen using the criteria of stability and practical usage. The one being applied is an R2RML-F model:https://github.com/chrdebru/r2rml-distributions

On analysis of the current database we identified 101 tables populated with data and 54 empty tables. As the graph structure of the new data model doesn't necessitate utilising the empty tables as foreign key/join table for SQL queries they have become superfluous.  
The list of data tables for functional conversion:

 
[pronomtables.txt](https://github.com/nationalarchives/pronom-ld-beta/files/8110154/pronomtables.txt)





 