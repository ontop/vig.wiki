*** Attention: Work In Progress. ***

## How VIG can be used in the context of OBDA Benchmarking.

Under the Semantic Web view of OBDA, OBDA systems take as input an OWL 2 QL ontology (TBox), a database instance over some database schema, and a mapping file that relates queries over the database to assertions in the ontology (ABox).

We report a piece for each component of the input taken from the NPD Benchmark.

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
VIG can be used to produce data in all those settings where a source data instance, a relational schema, and a mappings file relating queries over the source instance to elements in an ontology are available. In the NPD benchmark, the source data instance derives from real-world data available at NPD FactPages, and the relational schema, mappings

The NPD benchmark provides a source real-world data instance, a database schema for the instance, and a mappings file relating the elements in the ontology to queries over the data instance. VIG is used to scale the source instance so as to provide the benchmark with the ability of performing scalability analyses w.r.t. data of increasing size. 

### Extract from the NPD Ontology


### Extract from the NPD Mappings

  