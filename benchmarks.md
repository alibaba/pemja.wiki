# Performance
## single thread
|type	| 100 bytes QPS | 100 bytes memory | 1k bytes QPS | 1k bytes memory
|-------| ----------------------| --------------------- | --------------------- | --------------------- |
|jython	                        | 2862	| 1.5G | 2452 | 1.5G |
|jep (SubInterpreter)	        | 60w	| 100M | 30w  | 300M |
|jep (SharedInterpreter)        | 60w   | 100M | 30w  | 300M |
|pemja (sub-interpreter)	| 105w	| 90M  | 41w  | 90M  |
|pemja (multi-thread)	        | 105w	| 90M  | 39w  | 90M  |
|java	| 320w	| 270M | 33w  | 270M |


## three threads
|type	| 100 bytes QPS(single thread) | 100 bytes memory | 1k bytes QPS (single thread) | 1k bytes memory
|-------| ----------------------| --------------------- | --------------------- | --------------------- |
|jython	                        | 1412	| 1.5G | 1475  | 1.5G |
|jep (SubInterpreter)	        | 7w	| 100M | 6.6w  | 300M |
|jep (SharedInterpreter)        | 7w    | 100M | 6.6w  | 300M |
|pemja (sub-interpreter)	| 9w	| 90M  | 9w    | 90M  |
|pemja (multi-thread)	        | 9w	| 90M  | 9w    | 90M  |
|java	| 320w	| 850M | 33w  | 850M |