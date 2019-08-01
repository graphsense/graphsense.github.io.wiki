# How can I set up GraphSense?


# What are the hardware requirements for GraphSense?

In production environment we use a Apache Spark/Cassandra cluster with the following Hardware components:
* master node: DELL PowerEdge R740, 2×Intel Xeon 2.60GHz (14 cores), 320 GB RAM, 3×4TB HDD (Raid 5), 2×512GB SSD (Raid 0)
* 8 worker nodes: Supermicro 815TQC-R501WB, 2×Intel Xeon 1.7 GHz (6 cores), 256GB RAM, 4TB HDD, 2×2TB SSD

With this setup the computation time to create the address and entity graph using the [transformation component](https://github.com/graphsense/graphsense-transformation) is currently ~13h for Bitcoin.

In our previous setup we used just four worker nodes, which can be seen as minimal requirement to run the transformation pipeline for larger blockchains like Bitcoin.