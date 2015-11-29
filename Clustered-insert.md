Aside from standard inserting workload through ```esbench insert``` **esBech** offers to perform multi-node insertion.
Common workflow works by defining **_master node_** and choose total number of nodes in cluster:

``` esbench insert-master --insert.cluster.nodes=5 --conf=conf/conf.properties --workload=workloads/workload.json```

once master node is established, you can start **_slave nodes_** pointing to master by using:

``` esbench insert-slave --insert.cluster.master=192.168.1.101 ```

The benefits of this approach is that all configuration is defined on **_master node_** and is passed to all **_slave nodes_**. Properties for clustered insert are exactly same as for standard insert, they are just multiplied by number of nodes.

For example: ``` esbench insert-master --insert.cluster.nodes=5 --insert.docs=100 --insert.iterations=10 ```

will create 5000 documents => every node will create 1000 documents therefore 5 * 1000