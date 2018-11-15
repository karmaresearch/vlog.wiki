VLog supports loading facts from several databases at the same time. It also supports several database technologies. This section explains how a database source can be configured.

Vlog will load the configuration of all used data sources from a given file with **.conf** extension. Each data source will be associated to an EDB predicate. The **.conf** file configures these predicates trough properties dedicated to each such EDB. A list of _n_ datasources will be configured by assigning _n_ sets of properties values, each set of property names identifying its EDB by its prefix. For example, a  **.conf** that configures two EDB predicates P and Q will contain the following lines:
```
EDB0_predname=P
EDB1_predname=Q
```

# In memory database, loaded from file
VLog supports file datasources of type **.csv**, as well as the RDF format N-Triples (**.nt**). Files can also be zipped, with **.gzip** extension. The facts from given file will be dictionary-encoded and stored in memory.
Each such file must be configured using the following setting:
```
EDB0_predname=[predicate_name]
EDB0_type=INMEMORY
EDB0_param0=[path_to_file_parent_dir]
EDB0_param1=[file_name_without_extension]
```
# Trident database
After the computation is terminated, VLog has created a copy of the database at "/data/lubm_1/kb".

```
./vlog load -i /data/lubm_1/ntriples -o /data/lubm_1/kb
```
 After the computation is terminated, VLog has created a copy of the database at "/data/lubm_1/kb".

**.conf** file content, for a Trident database:
```
EDB0_predname=[predicate_name]
EDB0_type=Trident
EDB0_param0=[path_to_trident_database]
```
