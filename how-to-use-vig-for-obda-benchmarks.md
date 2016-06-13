*** Attention: Work In Progress. ***

Under the Semantic Web view of OBDA, OBDA systems take as input an OWL 2 QL ontology (TBox), a database instance over some database schema, and a mapping file that relates queries over the database to assertions in the ontology (ABox). 

Benchmarks for OBDA systems should ideally give means to perform scalability analyses w.r.t. each of these measures of the input. The NPD benchmark allows for scalability analyses w.r.t. the size of the data component by using VIG to scale a data instance produced starting from real-world data available in the NPD FactPages.

Althoug VIG is currently being used with the NPD benchmark, it is not NPD-specific. To generate data with VIG, indeed, it suffices to provide it a source data instance, stored in a `mysql` RDBMS, and a mappings file. VIG will then produce data in the form of CSV files, that can be then imported into any RDBMS system. Before including VIG in your benchmark, please check whether the generation strategy and similarity measures guaranteed by it are suitable applicable for your scenario, by referring to the wiki page [VIG Generation Strategy](vig-generation-strategy).