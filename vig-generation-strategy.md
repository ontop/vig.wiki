*** Warning: Work in Progress ***

We here explain how VIG scales up an initial data instance through an example based on the NPD benchmark. The example is constructed upon the following components:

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

VIG is a __data scaler__, that is, it collects some statistics over a source data instance __D__ and produces a data instance __D'__ whose size is the size of __D__ scaled by `s` times and that complies with the statistics measured on __D__.

## Similarity Measures

### Schema Dependencies

The data produced by VIG will satisfy the schema dependencies (primary and foreign keys) of the source database instance. VIG supports multi-attribute primary keys, but it does not currently support multi-attribute foreign keys.

### Column-based Duplicates and NULL Ratios. 

They respectively measure the ratio of duplicates and of nulls in a given column, and are common parameters for the cost estimation performed by query planners in databases. By default, VIG maintains them
in the generated database to preserve the cost of joining columns in a key-foreign key relationship (e.g.,
the join from the last mapping assertion in the mappings for NPD).

This default behavior, however, is not applied with fixed-domain columns, which are columns whose content
does not depend on the size of the database instance. For instance, the column `state` in the table `exploration_wellbores` is fixed-domain, because it partitions the elements of id into a fixed number of classes 2. Fixed-domain columns can be manually specified, or are automatically detected by VIG through mappings analysis. The analysis search for queries in the mappings of the form

~~~
SELECT col1, ..., coln FROM TABLE WHERE colName='label'
~~~

and marks the column `colName` as fixed domain. Notice that the automatic analysis performed by VIG captures common cases of fixed-domain columns, as the column `state` in table `exploration_table` discussed above. 

To generate values for a fixed-domain column, VIG reuses the values found in the original data instance so as
to prevent empty answers for the SQL queries in the mappings. For instance, a value `suspended` must be generated for the column `state` in order to produce objects for the class `SuspendedWellbore`. 