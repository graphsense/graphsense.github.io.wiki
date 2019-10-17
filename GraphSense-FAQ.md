# How can I set up GraphSense?

GraphSense is built on scalable and distributed cluster technology and therefore requires a number of software components. They must be setup and/or executed in the following order (see the corresponding README files):

* [btc-client](https://github.com/graphsense/btc-client), [bch-client](https://github.com/graphsense/bch-client), [ltc-client](https://github.com/graphsense/ltc-client), [zec-client](https://github.com/graphsense/zec-client): docker containers encapsulating the most-recent cryptocurrency client versions

* [graphsense-blocksci](https://github.com/graphsense/graphsense-blocksci): a dockerized component to synchronize BlockSci data to Apache Cassandra

* [graphsense-tagpacks](https://github.com/graphsense/graphsense-tagpacks): a data structure for collecting cryptocurrency attribution tags with associated provenance and categorization metadata

* [graphsense-clustering](https://github.com/graphsense/graphsense-clustering): a library implementing cryptocurrency clustering heuristics

* [graphsense-transformation](https://github.com/graphsense/graphsense-transformation): an Apache Spark ETL pipeline for computing statistics and network representations from raw blockchain data stored in Cassandra

* [graphsense-REST](https://github.com/graphsense/graphsense-rest): an API for retrieving data from the underlying Cassandra store

* [graphsense-dashboard](https://github.com/graphsense/graphsense-dashboard): a user-interface allowing search, inspection, and traversal of cryptocurrency entities

# What are the hardware requirements for GraphSense?

In our production environment we use a Apache Spark/Cassandra cluster with the following Hardware components:
* master node: DELL PowerEdge R740, 2×Intel Xeon 2.60GHz (14 cores), 320 GB RAM, 3×4TB HDD (Raid 5), 2×512GB SSD (Raid 0)
* 8 worker nodes: Supermicro 815TQC-R501WB, 2×Intel Xeon 1.7 GHz (6 cores), 256GB RAM, 4TB HDD, 2×2TB SSD

All nodes are connected via 10Gbit ethernet interfaces and a corresponding switch.

With this setup the computation time to create the address and entity graph using the [transformation component](https://github.com/graphsense/graphsense-transformation) is currently ~13h for Bitcoin.

In our previous setup we used just four worker nodes, which can be seen as minimal requirement to run the transformation pipeline for larger blockchains like Bitcoin.