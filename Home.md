# **esBench** 

### Command line example:
````
esbench collect -host=localhost:9200 -index=board_games -workload=workloads/gb_histo.json
esbench insert -host=localhost:9200 -index=bg_generated -workload=workloads/gb_histo.json

esbench insert -conf=conf/bg_config.properties
````