*** Attention: Work In Progress. ***

## How VIG can be used in the context of OBDA Benchmarking.

Under the Semantic Web view of OBDA, OBDA systems take as input an OWL 2 QL ontology (TBox), a database instance over some database schema, and a mapping file that relates queries over the database to assertions in the ontology (ABox). 

Bencharks for OBDA systems should ideally give means to perform scalability analyses w.r.t. each of these measures of the input. The NPD benchmark allows for scalability analyses w.r.t. the size of the data component by using VIG to scale a data instance produced starting from real-world data available in the NPD FactPages.

We here show how VIG is adopted in the NPD benchmark, however one has to keep in mind that VIG is a general approach that can be applied in all those contexts where an initial data instance and an OBDA mapping file are available. 

### NPD Ontology

~~~
ShallowWellbore rdfs:subClassOf Wellbore
SuspendedWellbore rdfs:subClassOf Wellbore
ExplorationWellbore rdfs:subClassOf Wellbore
ExplorationWellbore owl:disjointWith ShallowWellbore
~~~

### NPD Mappings

~~~
Target: npdv:wellbore/{id} a npdv:SuspendedWellbore. 
Source: SELECT id FROM shallow_wellbores

Target: npdv:wellbore/{id} a npdb:ExplorationWellbore.
Source: SELECT id FROM exploration_wellbores

Target: npdv:wellbore/{id} a SuspendedWellbore.
Source: SELECT id FROM exploration_wellbores WHERE state=`suspended`

Target: npdv:field/{fid} a Field.
Source: SELECT fid FROM fields

Target: npdv:wellbore/{id} npdv:completionYear {year}^^xsd:integer.
Source: SELECT id, year FROM shallow_wellbores

Target: npdv:wellbore/{id} npdv:name {name}^^xsd:string.
Source: SELECT id, name FROM shallow_wellbores

Target: npdv:wellbore/{id} npdv:completionYear {year}^^xsd:integer.
Source: SELECT id, year FROM exploration_wellbores

Target: npdv:wellbore/{id} npdv:name {name}^^xsd:string.
Source: SELECT id, name FROM exploration_wellbores

Target: npdv:wellbore/{id} npdv:explorationWellboreForField npdv:field/{fid}.
Source: SELECT id, fname FROM exploration_wellbores JOIN fields
~~~

## Similarity Measures

### Data Level