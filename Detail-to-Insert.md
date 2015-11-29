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