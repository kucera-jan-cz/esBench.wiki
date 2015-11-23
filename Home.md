# **esBench** 

### Command line example:
````
esbench collect -Dhost=localhost:9200 -Dindex=board_games -Dworkload=workloads/gb_histo.json
esbench insert -Dhost=localhost:9200 -Dindex=bg_generated -Dworkload=workloads/gb_histo.json

esbench insert -conf=conf/bg_config.properties
````