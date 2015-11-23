# **esBench** 

### Command line example:
````
esbench collect -db=localhost:9200 -index=board_games -save=workload/gb_histo.json
esbench insert -db=localhost:9200 -index=bg_generated -load=workload/gb_histo.json

esbench insert -conf=conf/bg_config.properties
````