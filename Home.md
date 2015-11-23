# **esBench** 

### Command line example:
````
esbench collect -es=localhost:9200 -index=board_games -save=workload/gb_histo.json
esbench insert -es=localhost:9200 -index=bg_generated -load=workload/gb_histo.json

esbench insert -conf=conf/bg_config.properties
````