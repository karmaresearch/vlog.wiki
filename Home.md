VLog is a Datalog engine which combines a column-based memory layout with novel optimization methods that avoid redundant inferences at runtime, resulting in high efficiency in terms of memory usage and speed. Compared to traditional row stores, column-based approaches have shown superior performance on analytical workloads,
but are deployed mostly in relational DBMSs, see for instance <a href="https://www.monetdb.org">MonetDB</a>.
For VLog, the vertical storage leads to high memory efficiency and competitive runtimes, but also requires specific implementation strategies and data structures.

Its main features are:

- **Small memory footprint**, which allows the materialisation of large databases using commodity hardware
- Interfaces to **a variety of data sources**, such as relational databases, CSV, SPARQL endpoints, etc.
- Reasoning with **existential rules** (a.k.a. tuple-generating dependencies); [more info](https://github.com/karmaresearch/vlog/wiki/Existential-rules)
- **Java integration** via the [Rulewerk project](https://github.com/knowsys/rulewerk) (formerly: VLog4j), which also adds further import formats (RDF, OWL, Graal) and a convenient knowledge-base syntax
- Experimental implementation of a parallel evaluation of the rules

## Usage

We provide two small tutorials to illustrate how the system can be used. [Click here for more info.](https://github.com/karmaresearch/vlog/wiki/Usage)

We also provide a [detailed documentation](https://github.com/karmaresearch/vlog/wiki/Configuring-Databases) of how **various databases** can be configured.

## Publications

The main publication on VLog is:

* Jacopo Urbani, Ceriel J.H. Jacobs, Markus Krötzsch: **<a href="https://www.aaai.org/ocs/index.php/AAAI/AAAI16/paper/view/12341">Column-oriented Datalog materialization for large knowledge graphs.</a>** In Dale Schuurmans, Michael P. Wellman, eds., _Proceedings of the 30th AAAI Conference on Artificial Intelligence_, 258-264, 2016. AAAI Press. <a href="https://iccl.inf.tu-dresden.de/web/Inproceedings3063/en">PDF + bibtex</a>

The following publications cover specific topics:

* (Existential-rule reasoning in VLog)
Jacopo Urbani, Markus Krötzsch, Ceriel Jacobs, Irina Dragoste, David Carral: 
**[Efficient Model Construction for Horn Logic with VLog](https://iccl.inf.tu-dresden.de/web/Article3046/en)**
In Didier Galmiche, Stephan Schulz, Roberto Sebastiani, eds., _Proceedings of the 8th International Joint Conference on Automated Reasoning_ (IJCAR 2018), volume 10900 of LNCS, 680--688, 2018. Springer. <a href="https://iccl.inf.tu-dresden.de/web/Article3046/en">PDF + bibtex</a>

* (Java integration, SPARQL support)
David Carral, Irina Dragoste, Larry González, Ceriel Jacobs, Markus Krötzsch, Jacopo Urbani:
**[VLog: A Rule Engine for Knowledge Graphs](https://iccl.inf.tu-dresden.de/web/Inproceedings3218/en)**
In Chiara Ghidini, Olaf Hartig, Maria Maleshkova, Vojtěch Svátek, Isabel Cruz, Aidan Hogan, Jie Song, Maxime Lefrançois, Fabien Gandon, eds., _Proceedings of the 18th International Semantic Web Conference_ (ISWC'19), volume 11779 of LNCS, 17--32, 2019. Springer. <a href="https://iccl.inf.tu-dresden.de/web/Inproceedings3218/en">PDF + bibtex</a>

Further publications:

* Varsha Ravichandra Mouli, Unmesh Joshi, Ceriel Jacobs, and Jacopo Urbani:
 **Predicting the cost of online reasoning on knowledge graphs: Some heuristics.**
 In _16th International Semantic Web Conference 2017 - Posters and
  Demos (ISWC2017P&D)_, Vienna, Austria, 2017.
* Jacopo Urbani, Ceriel Jacobs, Markus Krötzsch:
**[VLog: A Column-Oriented Datalog System for Large Knowledge Graphs](https://iccl.inf.tu-dresden.de/web/Inproceedings3104/en)**
In Takahiro Kawamura, Heiko Paulheim, eds., Proceedings of the 15th International Semantic Web Conf. (ISWC'16), Posters and Demos, volume 1690 of CEUR Workshop Proceedings, 2016. CEUR-WS.org.
* Jacopo Urbani, Ceriel J.H. Jacobs, and Markus Krötzsch:
 **VLog: A column-oriented Datalog reasoner.**
 In _The 39th German Conference on Artificial Intelligence
  (KI2016)_, Klagenfurt, Austria, 2016.
