# **esBench** 
There are 3 usual steps to running esBench:

1. [Step 1. Collect workload from existing index]()
2. [Step 2. Evaluate/Modify workload]()
3. [Step 3. Insert workload to existing/new index]()

# Step 1. Collect workload from existing index
First step is to choose existing index from which esBench creates workload. Workload in esBench notation represents metadata information about index. Workload contains info about index types and fields with prescription how to generate field values.

# Step 2. Evaluate/Modify workload [OPTIONAL]
Once esBench finish collection, user can check out/evaluate results. Workload file is written in JSON format, the core information is at "histogram/fields" element where all Elasticsearch fields are listed.
User can simply add/edit/remove values to make document generation more precise. 
This step is ideal with customer issues, where developer can ask customer for workload collection and customer can evaluate and remove any sensitive tokens/information from workload. Developer afterwards can generate documents in his development environment.

##Example format of configuration
```
{
    "version" : "0.1",
    //Defaults works as templating for fields to minimize verbosity of configuration
    "defaults" : {
        "BOOLEAN":{"type":"BOOLEAN", "array":1, "strategy":"SEQUENCE", "tokens":"TICK_TOCK"},
        "STRING":{"type":"STRING", "array":1, "words":1, "strategy":"SEQUENCE", "tokens":[ ]},
        "INTEGER":{"type":"INTEGER", "array":1, "strategy":"SEQUENCE", "from": 1, "step": 1, "to":100},
    },
    "histogram" : [ {
      "index" : "board_games",
      "type" : "game",
      "fields" : {
        "name" : {"type":"STRING", "words" : 2, "tokens" : ["Risk", "Cluedo", "Arkham", "Horror", "Scrabble"]},
        "maxPlayers":{"type":"LONG", "to":2000},
        "minPlayers":{"type":"LONG"},
        "categories":{"type":"STRING", "words":2, "tokens":[ "Abstract Strategy", "Action / Dexterity", "Adventure", "Age of Reason", "American Civil War"]
        "created":{"type":"DATE", "from":"1980-01-01T00:00:00", "step":5, "to":"2015-12-31T23:59:59", "unit":"DAYS"}
      }
    } ]
}
```
## Step 2.A Workload field explanation
Each field contains several attributes:

Name | Supported | Info | Values
--- | --- | --- | ---
"type" | ALL | What type field is | STRING, BYTE, SHORT, INTEGER, LONG, FLOAT, DOUBLE, BOOLEAN, DATE, IP, OBJECT, MULTI
"array" | ALL | Field is single-value or array | 1...N
"strategy" | ALL | Strategy how field values are generated | SEQUENCE, RANDOM
"tokens" | STRING | Form array of tokens from which field value is generated | any string
"words" | STRING | How many tokens will be used for creating one String field value | 1...N
"from" | NUMERIC and DATE | Lowest number or date in range | 1...N or date in format yyyy-MM-dd'T'HH:mm:ss
"to" | NUMERIC and DATE | Highest number or date in range | 1...N or date in format yyyy-MM-dd'T'HH:mm:ss
"step" | NUMERIC and DATE | Number representing how much will be added | 1..N
"unit" | DATE | Enum represeting time/date unit for "step" | [Java 8 ChronoUnit](https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoUnit.html)
"cidrAddress" | IP | CIDR address for defining range of unique addresses | "IP::MASK" like 127.0.0.0::24

### Command line example:
````
esbench collect --host=localhost:9200 --index=board_games --workload=workloads/gb_histo.json
esbench insert --host=localhost:9200 --index=bg_generated --type=game --workload=workloads/gb_histo.json

esbench insert --conf=conf/bg_config.properties
````
# Step 3. Insert workload to existing/new index