## Performance (single thread)
|type	| 100 byte(string upper) | 1k byte (string upper)|
|-------| ----------------------| --------------------- |
|jython	                        | 2862	| 2452 |
|jep (SubInterpreter)	        | 60w	| 30w  |
|jep (SharedInterpreter)        | 60w   | 30w  |
|pemja (sub-interpreter)	| 105w	| 41w  |
|pemja (multi-thread)	        | 105w	| 39w  |
|java	| 320w	| 33w  |
