
##Example format of configuration
```
{
    "version" : "0.1",
    //Defaults works as templating for fields to minimize verbosity of configuration
    "defaults" : {
        "BOOLEAN":{"type":"BOOLEAN", "array":1, "strategy":"SEQUENCE", "tokens":"TICK_TOCK"},
        "STRING":{"type":"STRING", "array":1, "words":1, "strategy":"SEQUENCE", "tokens": 0},
        "INTEGER":{"type":"INTEGER", "array":1, "strategy":"SEQUENCE", "from": 1, "step": 1, "to":100},
    },
    "histogram" : [ {
      "index" : "board_games",
      "type" : "game",
      "fields" : {
        "name" : {"type":"STRING", "words" : 2, "tokens" : 1},
        "maxPlayers":{"type":"LONG", "to":2000},
        "minPlayers":{"type":"LONG"},
        "categories":{"type":"STRING", "words":2, "tokens": 2},
        "created":{"type":"DATE", "from":"1980-01-01T00:00:00", "step":5, "to":"2015-12-31T23:59:59", "unit":"DAYS", "pattern"="yyyy-MM-dd"}
      }
    } ],
    "token_references":[ {
        "@id":0,
        "tokens":[ ]
     }, {
        "@id":1,
        "tokens": ["Risk", "Cluedo", "Arkham", "Horror", "Scrabble"]
     }, {
        "@id":2,
        "tokens": [ "Abstract Strategy", "Action / Dexterity", "Adventure", "Age of Reason", "American Civil War"]
     }
}
```
### Step 2.A Workload field explanation
Each field contains several attributes:

Name | Supported | Info | Values
--- | --- | --- | ---
"type" | ALL | What type field is | STRING, BYTE, SHORT, INTEGER, LONG, FLOAT, DOUBLE, BOOLEAN, DATE, IP, OBJECT, MULTI
"array" | ALL | Field is single-value or array | 1...N
"strategy" | ALL | Strategy how field values are generated | SEQUENCE, RANDOM
"tokens" | STRING | Rererence id to "token_references.tokens" array of tokens from which field value is generated | 0...N
"words" | STRING | How many tokens will be used for creating one String field value | 1...N
"from" | NUMERIC and DATE | Lowest number or date in range | 1...N or date in format yyyy-MM-dd'T'HH:mm:ss
"to" | NUMERIC and DATE | Highest number or date in range | 1...N or date in format yyyy-MM-dd'T'HH:mm:ss
"step" | NUMERIC and DATE | Number representing how much will be added | 1..N
"unit" | DATE | Enum represeting time/date unit for "step" | [Java 8 ChronoUnit](https://docs.oracle.com/javase/8/docs/api/java/time/temporal/ChronoUnit.html)
"pattern" | DATE | Format for displaying date to JSON | [Date format in String](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html)
"cidrAddress" | IP | CIDR address for defining range of unique addresses | "IP::MASK" like 127.0.0.0::24
