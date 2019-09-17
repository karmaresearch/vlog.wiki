VLog is a Datalog engine which combines a column-based memory layout with novel optimization methods that avoid redundant inferences at runtime, resulting in high efficiency in terms of memory usage and speed. Compared to traditional row stores, column-based approaches have shown superior performance on analytical workloads,
but are deployed mostly in relational DBMSs, see for instance <a href="https://www.monetdb.org">MonetDB</a>.
For VLog, the vertical storage leads to high memory efficiency and competitive runtimes, but also requires specific implementation strategies and data structures.

Its main features are:

- **Small memory footprint**, which allows the materialisation of large databases using commodity hardware
- Interfaces to **a variety of data sources**, such as relational databases, CSV, SPARQL endpoints, etc.
- Reasoning with **existential rules** (a.k.a. tuple-generating dependencies); [more info](https://github.com/karmaresearch/vlog/wiki/Existential-rules)
- **Java integration** via the [VLog4j project](https://github.com/knowsys/vlog4j), which also adds further import formats (RDF, OWL, Graal) and a convenient knowledge-base syntax
- Experimental implementation of a parallel evaluation of the rules

## Usage

We provide two small tutorials to illustrate how the system can be used. [Click here for more info.](https://github.com/karmaresearch/vlog/wiki/Usage)

We also provide a [detailed documentation](https://github.com/karmaresearch/vlog/wiki/Configuring-Databases) of how **various databases** can be configured.

## Publications

Below is a list of publications concerning VLog. If you need to cite our work, please cite the AAAI publication.

Varsha Ravichandra Mouli, Unmesh Joshi, Ceriel Jacobs, and Jacopo Urbani.
 Predicting the cost of online reasoning on knowledge graphs: Some
  heuristics.
 In _16th International Semantic Web Conference 2017 - Posters and
  Demos (ISWC2017P&D)_, Vienna, Austria, 2017.

Jacopo Urbani, Ceriel J.H. Jacobs, and Markus Krötzsch.
 Column-oriented Datalog materialization for large knowledge graphs.
 In _Proceedings of the Thirtieth AAAI Conference on Artificial
  Intelligence_, February 12-17, 2016, Phoenix, Arizona, USA., pages
  258--264, 2016, <a href="http://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/view/12341">http</a>.

Jacopo Urbani, Ceriel J.H. Jacobs, and Markus Krötzsch.
 VLog: A column-oriented Datalog reasoner.
 In _The 39th German Conference on Artificial Intelligence
  (KI2016)_, Klagenfurt, Austria, 2016.

Jacopo Urbani, Ceriel J.H. Jacobs, and Markus Krötzsch.
 VLog: A column-oriented datalog system for large knowledge graphs.
 In <em>5th International Semantic Web Conference 2016 - Posters and
  Demos (ISWC2016P&amp;D)</em>, Kobe, Japan, 2016.




