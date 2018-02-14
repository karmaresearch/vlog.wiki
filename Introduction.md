# VLog

VLog (Vertical Datalog) is a Datalog processing engine, featuring a column-based ("vertical")
approach for storing inferred facts. Compared to traditional row stores,
column-based approaches have shown superior performance on analytical workloads,
but are deployed mostly in relational DBMSs, see for instance <a href="https://www.monetdb.org">MonetDB</a>.
For VLog, the vertical storage leads to high memory efficiency and competitive
runtimes, but also requires specific implementation strategies and data structures.

## Work

VLog is "work in progress". Recently, we have extended VLog with a column-oriented implementation of the _skolem_ and the _restricted chase_, two variants of a sound and complete algorithm used for model construction over theories of existential rules.
Currently, we are contemplating and/or implementing
- a Java API
- parallelism, both intra-rule and inter-rule
- add support for EGD rules
- improving heuristics for on-the-fly reasoning in query-answering, whether to use top-down or bottom-up
- actually write some documentation
