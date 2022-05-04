During the ALPHA phase of the project we were presented detailed documentation of the PRONOM 2020 project.
After an in depth analysis of the work previously delivered it was decided to move forward with the RDF/Linked Data approach and adopt the data model proposed.

For the database conversion an R2RML engine was chosen using the criteria of stability and practical usage. The one being applied is an R2RML-F model:https://github.com/chrdebru/r2rml-distributions

On analysis of the current database we identified 101 tables populated with data and 54 empty tables. As the graph structure of the new data model doesn't necessitate utilising the empty tables as foreign key/join table for SQL queries they have become superfluous.  
The list of data tables for functional conversion:

 
[pronomtables.txt](https://github.com/nationalarchives/pronom-ld-beta/files/8110154/pronomtables.txt)

Due to the complexity of the data model each table is converted by a different mapping file. The naming convention is [table-name].ttl for mapping files. eg: actors.ttl is the mapping file for the actors table.

Example:

```
@prefix rr: <http://www.w3.org/ns/r2rml#>. 
@prefix pr: <http://www.nationalarchives.gov.uk/PRONOM/>
@prefix tool: <http://www.nationalarchives.gov.uk/PRONOM/tool.>


<#PRONOM6/tools>
 	rr:logicalTable [ rr:tableName "PRONOM6.dbo.tools" ];
 	rr:subjectMap [
 		rr:template "http://www.nationalarchives.gov.uk/PRONOM/id/Tool/{tool_id}";
 		rr:class pr:Tool;
 	];
 	rr:predicateObjectMap [
        rr:predicate tool:ToolName;
        rr:objectMap [ rr:column "tool_name" ];
    ];
 	rr:predicateObjectMap [
        rr:predicate tool:ToolDescription;
        rr:objectMap [ rr:column "tool_description" ];
 	];
 	rr:predicateObjectMap [
        rr:predicate tool:ClassName;
        rr:objectMap [ rr:column "class_name" ];
 	];
 	.

 <#PRONOM6/tools#view> rr:sqlQuery """
SELECT [tool_id]
     ,[tool_name]
     ,[tool_description]
     ,[class_name]
 FROM [PRONOM6].[dbo].[tools]
""" .
```


Example output expressed as RDF Triple:

```
<http://www.nationalarchives.gov.uk/PRONOM/id/ComponentManifestationFormatsLink/2>
        a       <http://www.nationalarchives.gov.uk/PRONOM/ComponentManifestationFormatsLink> ;
        <http://www.nationalarchives.gov.uk/PRONOM/componentManifestationFormatsLink.FileFormatId>
                11 , 106 , 734 , 408 , 105 , 733 , 407 , 690 , 8 , 406 , 405 , 688 , 188 .
```

The conversion follows the data model provided as closely as possible. To retain access to information not covered by the data model, remaining tables were converted using a simple approach that used table and column names as a base to create predicate and entity names, e.g.:

compression_types table -> CompressionType class

release_date column -> ReleaseDate predicate

One column was dropped and is not converted - it was agreed that source_id from the actors table was deemed redundant. There may be other redundant columns still present, but their presence will not hinder the application in any way.