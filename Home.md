# **esBench** 
There are 3 usual steps to running esBench:

* [Step 1. Collect workload from existing index]()
* [Step 2. Evaluate/Modify workload]()
* [Step 3. Insert workload to existing/new index]()


* [Examples]()

## Step 1. Collect workload from existing index
First step is to choose existing index from which esBench creates workload. Workload in esBench notation represents metadata information about index. Workload contains info about index types and fields with prescription how to generate field values.

### Step 1.A Properties and configuration
esBech contains many properties, all defined with defaults however some of the will need to be changed for every user. Such properties are f.e ElasticSearch **_host_, _cluster.name_, _index_, _type_** since they will vary. For that purpose esBench support multi-tier property handling which is evaluated in this order
* 1. Use defaults - explanation and default values can be visited at [default.properties](https://github.com/kucera-jan-cz/esBench/blob/master/elastic-module/src/main/resources/default.properties)
* 2. Properties from configuration file defined by --conf=my_conf_file
* 3. Command line parameters - esBench accepts parameters with '--', f.e --index=my_index


### Command line example:
````
esbench collect --host=localhost --index=board_games --type=game --workload=workloads/gb_histo.json
esbench collect --conf=conf/bg_config.properties

````


## Step 2. Evaluate/Modify workload [OPTIONAL]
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
        "created":{"type":"DATE", "from":"1980-01-01T00:00:00", "step":5, "to":"2015-12-31T23:59:59", "unit":"DAYS", "pattern"="yyyy-MM-dd"}
      }
    } ]
}
```
### Step 2.A Workload field explanation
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
"pattern" | DATE | Format for displaying date to JSON | [Date format in String](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html)
"cidrAddress" | IP | CIDR address for defining range of unique addresses | "IP::MASK" like 127.0.0.0::24

## Step 3. Insert workload to existing/new index
The last step is to actually generate and send those generated documents to Elasticsearch. esBench will take workload and start creating documents and field values based on workload's field definition shown in [Step 2. Evaluate/Modify workload]().

Now it's good time to explain how field values are created, let's take String for example:
We have ```"name" : {"type":"STRING", "words" : 2, "tokens" : ["A", "B", "C"]```
esBench will start to create fields for "name" which has two "words" out of "tokens" array like this:
```
//First document
"name": "A B"
//Second doc
"name" : "C A"
//Third doc
"name" : "B C"
```
In a nutshell, esBench us using modulo for creating field values and entire documents by combining tokens based on workload prescription. The same goes for NUMERIC or DATE types.

## Examples
Example 01: Collect workload from localhost cluster named **elasticsearch** of index **Games** and type **board_game** and send it to remote Elastic cluster named **production** to index **board_game** and type **game**
````
esbench collect --index=Games --type=board_game --workload=workloads/workload.json
esbench insert --cluster.name=production --host=192.168.1.101 --index=board_game --type=game --workload=workloads/workload.json
````

Example 02: Collect workload from localhost cluster named **elasticsearch** of index **Games** for all types and send 1000 documents to the same index but of one type **game** and send it to new type **raw**
````
esbench collect --index=Games
esbench insert --type=game --workload.type=raw
````