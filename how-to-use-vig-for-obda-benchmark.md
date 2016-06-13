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

### Schema Dependencies

The data produced by VIG will satisfy the schema dependencies (primary and foreign keys) of the source database instance. VIG supports multi-attribute primary keys, but it does not currently support multi-attribute foreign keys.

### Column-based Duplicates and NULL Ratios. 

They respectively measure the ratio of duplicates and of nulls in a given column, and are common parameters for the cost estimation performed by query planners in databases. By default, VIG maintains them
in the generated database to preserve the cost of joining columns in a key-foreign key relationship (e.g.,
the join from the last mapping assertion in the mappings for NPD).

This default behavior, however, is not applied with fixed-domain columns, which are columns whose content
does not depend on the size of the database instance. The column state in the table exploration_wellbores is fixed-domain, because it partitions the elements of id into a fixed number of classes 2. Fixed-domain columns can be manually specified, or are automatically detected by VIG through mappings analysis. The analysis searchs for those non-join queries in the mappings having a filter of the form

~~~
SELECT col1, ..., coln FROM TABLE WHERE colName='label'
~~~

and marks these columns as fixed domain. Notice that the automatic analysis performed by VIG captures common cases of fixed-domain columns, as the column 'state' in table 'exploration_table' discussed above. 

To generate values for a fixed-domain column, VIG reuses the values found in D so as
to prevent empty answers for the SQL queries in the mappings. For instance, a value
‘suspended’ must be generated for the column state in order to produce objects
for the class SuspendedWellbore. 