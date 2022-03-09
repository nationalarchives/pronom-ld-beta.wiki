Welcome to the pronom-ld-beta wiki!

This is the documentation wiki for the PRONOM Beta project.
Technical and visual design elements and decision making processes will be recorded here.

## Alpha Analysis
From our analysis of the current process surrounding the submission and publication of PRONOM we concluded most issues seem to stem from the workflow for updating the database. Internal users find it hard and frustrating and external users find it slow (submission of a new file format to publication) and opaque. Therefore the main focus of the development of the new platform must be in improving this workflow for both internal and external users of PRONOM.

## Proposed Architecture

![PRONOM Architectural Diagram](https://www.wallscope.co.uk/images/PRONOM-Architectural-diagram.png)

PRONOM’s new proposed architecture central point is the knowledge graph. Two main components of the application will interact with the knowledge graph. The PRONOM website frontend which reads from the knowledge graph and the PRONOM editing frontend which writes into the knowledge graph. Access to the knowledge graph will be controlled by an API designed to serve data in a range of different RDF and non-rdf formats.



