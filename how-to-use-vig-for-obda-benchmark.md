*** Attention: Work In Progress. ***

## How VIG can be used in the context of OBDA Benchmarking.

Under the Semantic Web view of OBDA, OBDA systems take as input an OWL 2 QL ontology (TBox), a database instance over some database schema, and a mapping file that relates queries over the database to assertions in the ontology (ABox).

We report a piece for each component of the input taken from the NPD Benchmark.

### NPD Ontology

~~~
ShallowWellbore rdfs:subClassOf Wellbore

~~~

VIG can be used to produce data in all those settings where a source data instance, a relational schema, and a mappings file relating queries over the source instance to elements in an ontology are available. In the NPD benchmark, the source data instance derives from real-world data available at NPD FactPages, and the relational schema, mappings

The NPD benchmark provides a source real-world data instance, a database schema for the instance, and a mappings file relating the elements in the ontology to queries over the data instance. VIG is used to scale the source instance so as to provide the benchmark with the ability of performing scalability analyses w.r.t. data of increasing size. 

### Extract from the NPD Ontology


### Extract from the NPD Mappings

  