## Overview

Resql comes with a benchmark tool : resql_benchmark. It'll be built under bin/ directory when you build the project.

```bash
tezc@sx-a2:~/Desktop/resql/bin$ ./resql-benchmark -h

 resql-benchmark version : 0.1.2-latest 

 -u=<uri>      --uri=<uri>         ex: --uri=tcp://127.0.0.1:7600               
 -b=<count>    --batch=<count>     default is 1, e.g 5 inserts/selects in one op
 -i=<count>    --initial=<count>   initial table size                           
 -n=<name>     --name=<name>       cluster name, default is 'cluster'           
 -c=<count>    --clients=<count>   default is 10                                
 -o=<ops>      --ops=<ops>         default is 10000                             
 -t=<test>     --test=<test>       e.g -t=readonly                              
                                      Valid values are                          
                                        - readonly  : %100                     
                                        - readheavy : %80 select, %20 insert  
                                        - mixed     : %50 select, %50 insert  
                                        - writeonly : %100 insert              
 -h            --help              Print this help and exit  	                
 -v,           --version           Print version and exit   
```

resql_benchmark creates a single table and inserts initial rows into it. 
Rows look like : 

```
resql> SELECT * FROM bench_resql
+-----------+-------+-------+-------+
| id        | col1  | col2  | col3  |
+-----------+-------+-------+-------+
| 100000000 | dummy | dummy | dummy |
+-----------+-------+-------+-------+
| 100000001 | dummy | dummy | dummy |
+-----------+-------+-------+-------+
| 100000002 | dummy | dummy | dummy |
+-----------+-------+-------+-------+
| 100000003 | dummy | dummy | dummy |
+-----------+-------+-------+-------+
| 100000004 | dummy | dummy | dummy |
+-----------+-------+-------+-------+

```

## Machine

Running a single node on a laptop:  
  
CPU  : Intel 9750h  
RAM  : 32 Gb  
OS   : Linux  
Disk : fsync latency ~100 microseconds.

## Notes
**Batch**: You can combine multiple operations into a single batch and then send it to the server with a single round-trip time.  
**Latency**: Latency numbers are end-to-end latencies. A Client sends an operation, receives its response, then calculates the latency of that operation.  
**Configuration**: The server is running with the default configuration. There is only one configuration that may affect benchmark results: fsync. It's tested in test cases 5 and 6.  

## Testcase-1 (10 clients)

```bash
tezc@sx-a2:~/Desktop/resql/bin$ ./resql-benchmark -u=tcp://127.0.0.1:7600 -o=100000

-----------------------------------------------------

Cluster name       : cluster 
Client count       : 10 
Initial table size : 10000 
Url                : tcp://127.0.0.1:7600 
Operations         : 100000 
Batch              : 1 
Test               : readheavy (%80 SELECT, %20 INSERT) 
CREATE SQL         : CREATE TABLE bench_resql (id INTEGER PRIMARY KEY, col1 TEXT, col2 TEXT, col3 TEXT); 
SELECT SQL         : SELECT * FROM bench_resql WHERE id = ?; 
INSERT SQL         : INSERT INTO bench_resql VALUES (?, ?, ?, ?); 


Step-1 : Loading table .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

Step-2 : Executing statements .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

+-------+------------------+--------------+
| name  | fsync_average_ms | fsync_max_ms |
+-------+------------------+--------------+
| node0 | 0.103190         | 1.905285     |
+-------+------------------+--------------+

latency (milliseconds): 

p0.00  : 0.009 ms
p0.50  : 0.164 ms
p0.90  : 0.303 ms
p0.95  : 0.326 ms
p0.99  : 0.374 ms
p0.999 : 0.735 ms


Total time  :  1.795 seconds.
Avg latency :  0.173 milliseconds.
Throughput  :  55718.675 operations per second.

```
### Testcase-2 (100 clients)

```bash
tezc@sx-a2:~/Desktop/resql/bin$ ./resql-benchmark -u=tcp://127.0.0.1:7600 -o=100000 -c=100

-----------------------------------------------------

Cluster name       : cluster 
Client count       : 100 
Initial table size : 10000 
Url                : tcp://127.0.0.1:7600 
Operations         : 100000 
Batch              : 1 
Test               : readheavy (%80 SELECT, %20 INSERT) 
CREATE SQL         : CREATE TABLE bench_resql (id INTEGER PRIMARY KEY, col1 TEXT, col2 TEXT, col3 TEXT); 
SELECT SQL         : SELECT * FROM bench_resql WHERE id = ?; 
INSERT SQL         : INSERT INTO bench_resql VALUES (?, ?, ?, ?); 


Step-1 : Loading table .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

Step-2 : Executing statements .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

+-------+------------------+--------------+
| name  | fsync_average_ms | fsync_max_ms |
+-------+------------------+--------------+
| node0 | 0.103207         | 1.905285     |
+-------+------------------+--------------+

latency (milliseconds): 

p0.00  : 0.143 ms
p0.50  : 0.906 ms
p0.90  : 1.164 ms
p0.95  : 1.254 ms
p0.99  : 1.387 ms
p0.999 : 1.755 ms


Total time  :  0.918 seconds.
Avg latency :  0.915 milliseconds.
Throughput  :  108960.885 operations per second.
```

## Testcase-3 (10 clients, 10 batch)

```bash
tezc@sx-a2:~/Desktop/resql/bin$ ./resql-benchmark -u=tcp://127.0.0.1:7600 -o=1000000 -b=10

-----------------------------------------------------

Cluster name       : cluster 
Client count       : 10 
Initial table size : 10000 
Url                : tcp://127.0.0.1:7600 
Operations         : 1000000 
Batch              : 10 
Test               : readheavy (%80 SELECT, %20 INSERT) 
CREATE SQL         : CREATE TABLE bench_resql (id INTEGER PRIMARY KEY, col1 TEXT, col2 TEXT, col3 TEXT); 
SELECT SQL         : SELECT * FROM bench_resql WHERE id = ?; 
INSERT SQL         : INSERT INTO bench_resql VALUES (?, ?, ?, ?); 


Step-1 : Loading table .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

Step-2 : Executing statements .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

+-------+------------------+--------------+
| name  | fsync_average_ms | fsync_max_ms |
+-------+------------------+--------------+
| node0 | 0.103219         | 1.905285     |
+-------+------------------+--------------+

latency (milliseconds): 

p0.00  : 0.011 ms
p0.50  : 0.202 ms
p0.90  : 0.298 ms
p0.95  : 0.393 ms
p0.99  : 0.434 ms
p0.999 : 0.499 ms


Total time  :  2.159 seconds.
Avg latency :  0.209 milliseconds.
Throughput  :  463212.407 operations per second.
```

### Testcase-4 (100 clients, 100 batch)

```bash
tezc@sx-a2:~/Desktop/resql/bin$ ./resql-benchmark -u=tcp://127.0.0.1:7600 -o=1000000 -b=100 -c=100

-----------------------------------------------------

Cluster name       : cluster 
Client count       : 100 
Initial table size : 10000 
Url                : tcp://127.0.0.1:7600 
Operations         : 1000000 
Batch              : 100 
Test               : readheavy (%80 SELECT, %20 INSERT) 
CREATE SQL         : CREATE TABLE bench_resql (id INTEGER PRIMARY KEY, col1 TEXT, col2 TEXT, col3 TEXT); 
SELECT SQL         : SELECT * FROM bench_resql WHERE id = ?; 
INSERT SQL         : INSERT INTO bench_resql VALUES (?, ?, ?, ?); 


Step-1 : Loading table .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

Step-2 : Executing statements .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

+-------+------------------+--------------+
| name  | fsync_average_ms | fsync_max_ms |
+-------+------------------+--------------+
| node0 | 0.103196         | 1.905285     |
+-------+------------------+--------------+

latency (milliseconds): 

p0.00  : 0.037 ms
p0.50  : 4.679 ms
p0.90  : 6.863 ms
p0.95  : 7.279 ms
p0.99  : 10.007 ms
p0.999 : 14.599 ms


Total time  :  0.486 seconds.
Avg latency :  4.787 milliseconds.
Throughput  :  2057058.165 operations per second.
```

### Testcase-5 (fsync=off, 10 clients)
```bash
tezc@sx-a2:~/Desktop/resql/bin$ ./resql-benchmark -u=tcp://127.0.0.1:7600 -o=100000 -c=10
-----------------------------------------------------

Cluster name       : cluster 
Client count       : 10 
Initial table size : 10000 
Url                : tcp://127.0.0.1:7600 
Operations         : 100000 
Batch              : 1 
Test               : readheavy (%80 SELECT, %20 INSERT) 
CREATE SQL         : CREATE TABLE bench_resql (id INTEGER PRIMARY KEY, col1 TEXT, col2 TEXT, col3 TEXT); 
SELECT SQL         : SELECT * FROM bench_resql WHERE id = ?; 
INSERT SQL         : INSERT INTO bench_resql VALUES (?, ?, ?, ?); 


Step-1 : Loading table .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

Step-2 : Executing statements .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

+-------+------------------+--------------+
| name  | fsync_average_ms | fsync_max_ms |
+-------+------------------+--------------+
| node0 | 0.000000         | 0.000000     |
+-------+------------------+--------------+

latency (milliseconds): 

p0.00  : 0.009 ms
p0.50  : 0.059 ms
p0.90  : 0.101 ms
p0.95  : 0.114 ms
p0.99  : 0.135 ms
p0.999 : 0.173 ms


Total time  :  0.666 seconds.
Avg latency :  0.064 milliseconds.
Throughput  :  150128.069 operations per second.


```

## Testcase-6 (fsync=off, clients=10, batch=20)
```
ra@ra-G3-3590:~/Desktop/resql/bin$ ./resql-benchmark -u=tcp://127.0.0.1:7600 -o=1000000 -c=10 -b=20

-----------------------------------------------------

Cluster name       : cluster 
Client count       : 10 
Initial table size : 10000 
Url                : tcp://127.0.0.1:7600 
Operations         : 1000000 
Batch              : 20 
Test               : readheavy (%80 SELECT, %20 INSERT) 
CREATE SQL         : CREATE TABLE bench_resql (id INTEGER PRIMARY KEY, col1 TEXT, col2 TEXT, col3 TEXT); 
SELECT SQL         : SELECT * FROM bench_resql WHERE id = ?; 
INSERT SQL         : INSERT INTO bench_resql VALUES (?, ?, ?, ?); 


Step-1 : Loading table .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

Step-2 : Executing statements .... 
100.00% [||||||||||||||||||||||||||||||||||||||||||||||||||]

+-------+------------------+--------------+
| name  | fsync_average_ms | fsync_max_ms |
+-------+------------------+--------------+
| node0 | 0.000000         | 0.000000     |
+-------+------------------+--------------+

latency (milliseconds): 

p0.00  : 0.015 ms
p0.50  : 0.144 ms
p0.90  : 0.245 ms
p0.95  : 0.281 ms
p0.99  : 0.329 ms
p0.999 : 0.407 ms

Total time  :  0.811 seconds.
Avg latency :  0.155 milliseconds.
Throughput  :  1232713.988 operations per second.
```