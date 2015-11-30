

## All supported insert-related properties
Name | Type | Information
--- | --- | ---
insert.docs | integer | Number of documents which esBench will generate per one iteration
insert.iterations | integer | Number of inserting iterations which esBench will execute sending insert.docs per each iteration
insert.threads | integer | Number of threads performing document generation, **NOTE:** value does not affect total number of created documents
workload.index | string | Define which index should be loaded from workload file. **NOTE:** In case only one is index and type is presented in workload, this value can be empty
workload.type | string | Define which type should be loaded from workload file. **NOTE:** In case only one is index and type is presented in workload, this value can be empty
insert.bulk.threads | integer | Number of bulk threads per 1 insertion thread -> when insert.threads = 5, then insert.bulk.threads=1 will create 5 bulk threads, one for each inser.thread 
insert.bulk.actions | integer | Number of documents send per one bulk

##Field generation in detail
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

For array values the principle is the same just creating more values per one field:

We have ```"name" : {"type":"STRING", "array" : 2, "words" : 2, "tokens" : ["A", "B", "C"]```
```
//First document
"name": ["A B", "C A"]
//Second doc
"name" : ["B C", "A B"]
```