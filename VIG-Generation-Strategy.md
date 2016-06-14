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

VIG is a __data scaler__, that is, it automatically tunes its generation parameters to produce, starting from a source data instance __D__, a data instance __D'__ which is "similar" to __D__ but `s` times its size. Being the goal benchmarking, similarity is defined in terms of measures collected over __D__ which are commonly used by query optimizers in SQL planning. Moreover, OBDA-specific measures are considered to produce data of better quality and that is better suited for the OBDA context. We discuss here discuss the similarity measures used by VIG.

## Similarity Measures

### Schema Dependencies

The data produced by VIG will satisfy the schema dependencies (primary and foreign keys) of the source database instance. VIG supports multi-attribute primary keys, but it does not currently support multi-attribute foreign keys.

### Column-based Duplicates and NULL Ratios. 

They respectively measure the ratio of duplicates and of nulls in a given column, and are common parameters for the cost estimation performed by query planners in databases (e.g., PostgreSQL). By default, VIG maintains them
in the generated database to preserve the cost of joining columns in a key-foreign key relationship (e.g.,
the join from the last mapping assertion in the mappings for NPD).

This default behavior, however, is not applied with fixed-domain columns, which are columns whose content
does not depend on the size of the database instance. For instance, the column `state` in the table `exploration_wellbores` is fixed-domain, because it partitions the elements of `id` into a fixed number of classes (namely, 2). Fixed-domain columns can be manually specified through the `fixed` parameter in the configuration file, or are automatically detected by VIG through mappings analysis. The analysis search in the mappings for SQL queries of the form

~~~
SELECT col1, ..., coln FROM TABLE WHERE colName1='label1', ..., colNameN='labelN'
~~~

and marks the columns `colName1, ..., colNameN` as fixed domain. Notice that the automatic analysis performed by VIG captures common cases of fixed-domain columns, as the column `state` in table `exploration_table` discussed above. 

To generate values for a fixed-domain column, VIG reuses the values found in the original data instance so as
to prevent empty answers for the SQL queries in the mappings. For instance, a value `suspended` must be generated for the column `state` in order to produce objects for the class `SuspendedWellbore`.

In case the automatic analysis deliver columns that one wants not to be fixed-domain, then one can manually configure VIG to enforce these columns not to be recognized as fixed through the `non-fixed` parameter in the configuration file. However, notice that this will likely cause the SQL query in the mapping which caused the detection of the fixed column to deliver empty results.
 
### Joinable Columns Analysis

For this section, consider the following fragment of the source data instance __D__:

| fields.fid | ... |
| ------ | --- |
| 1      | ...  |
| 2      | ...  |
| 3      | ...  |
| .      | ...  |
| .      | ...  |
| .      | ...  |

| exploration_wellbores.id | ... |
| ------ | --- |
| 1      | ...  |
| 3      | ...  |
| 5      | ...  |
| .      | ...  |
| .      | ...  |
| .      | ...  |


| shallow_wellbores.id | ... |
| ------ | --- |
| 2      | ...  |
| 4      | ...  |
| 6      | ...  |
| .      | ...  |
| .      | ...  |
| .      | ...  |

| fields.fid | ... |	| exploration_wellbores.id | ... |	| shallow_wellbores.id | ... |
| ------ | --- |	| ------ | --- |	                | ------ | --- |
| 1      | ...  |	| 1      | ...  |	                | 2      | ...  |
| 2      | ...  |	| 3      | ...  |	                | 4      | ...  |
| 3      | ...  |	| 5      | ...  |	                | 6      | ...  |
| .      | ...  |	| .      | ...  |	                | .      | ...  |
| .      | ...  |	| .      | ...  |	                | .      | ...  |
| .      | ...  |	| .      | ...  |	                | .      | ...  |

By analyzing the mapping file it is possible to deduce what columns can possibly be joined over the database instance. VIG does this by finding mappings constructing individuals out of the same template. We show the concept through an example. 

Consider the following SPARQL query:

~~~
SELECT ?s WHERE {?s a npdv:ExplorationWellbore; a npdv:Field}
~~~

Intuitively, wellbores and fields are two distinct semantic objects and such query should always return empty results. This information is realized in the mapping component by assigning different uri templates to wellbores and fields (npdv:wellbore/{} and npdv:field/{}, respectively). Observe that, whatever the values in `id` and `fid` in tables `exploration_wellbores` and `fields`, the fact that the URI templates are different guarantee that the individuals produced by evaluating the queries in the mappings will never produce the same URI for an exploration wellbore and a field. Therefore, for every database instance, the classes `npdv:ExplorationWellbore` and `npdv:Field` will always remain disjoint.

A different scenario, instead, occurs when dealing with individuals for the classes `ExplorationWellbore` and `ShallowWellbore`, since they are built out of the same template `npdv:wellbore/{}`. Since these two classes should be disjoint, according to the axiom `ExplorationWellbore owl:disjointWith ShallowWellbore` in the NPD ontology, the same URI should never be produced for both. Being the templates the same, this can only be achieved by ensuring that there are no values in common for the columns `id` in tables `exploration_wellbores` and `shallow_wellbores`. VIG is able to guarantee this property on __D'__, if __D__ displays this property. This is done by retrieving all sets of columns that could be possibly joined (i.e., by looking for those columns that occur in the same position of the same URI template), and by evaluating the selectivities of such joins on __D__ so as to reproduce them in __D'__. In our example, the join between `exploration_wellbores` and `shallor_wellbores` over the column `id` is empty in __D__, therefore VIG will generate data so that the same join will be empty in __D'__ as well.


 