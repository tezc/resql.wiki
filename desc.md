![Status](https://img.shields.io/badge/status-beta-blue)
[![License: BSD](https://img.shields.io/badge/License-BSD-blue.svg)](https://opensource.org/licenses/BSD-3-Clause)

### What is Resql?

Resql is a SQL database server that uses SQLite as its SQL engine and it provides replication and automatic failover capabilities.

### Why ?

It's mostly about performance and consistency. Resql tries to be as fast as possible without giving up on consistency :

- **Performance** : A quick benchmark in wiki : [Benchmark](https://github.com/tezc/resql/wiki/Benchmark)
- **Consistency** : Resql implements RAFT consensus algorithm and provides exactly-once execution of operations. If you're not familiar with distributed systems, basically Resql executes client operations one by one. If configured multiple nodes, it replicates your operations to each node. Once you get an answer from the server for an operation, you can be sure your operation is persisted. If the client retries an operation on a server crash/network issue etc, it's guaranteed that the operation will be executed exactly once. 

### Features
* Can be used as a single node persistent database or in a cluster with replication and failover.
* Light on resources: ~1 MB executable size, can start with a few MB of RAM. Currently, it uses 2 threads only, it'll occupy 2 cores on your machine at most.
* C, Java and Go clients are available.
* JSON, Full-Text Search, RTree and Geopoly SQLite extensions are included.
* Each operation is atomic. Operations can be batched together and sent to the server in one round-trip and executed atomically.
* Read and write operations can be combined together. e.g. SELECT and INSERT in a single batch.

### Cons
* Explicit transactions are not supported. e.g. No BEGIN, COMMIT or ROLLBACK. Instead of explicit transactions, you can batch your operations and send them in one go. A batch is executed atomically.
* Not suitable for long-running analytical queries. e.g. Queries that last tens of seconds.

## Build

Resql can be compiled on Linux, MacOS and FreeBSD. CI runs on multiple architectures. Big-little endian systems and 32 bit CPUs are supported.


#### Requirements
CMake, GCC or Clang.

These can be installed via package manager of your OS.  
```
Ubuntu : apt install gcc cmake  
MacOS  : brew install clang cmake
```
#### Compile
```
git clone https://github.com/tezc/resql.git
cd resql
./build.sh
```
Build takes ~ 1 minute. It will just compile `server`, `cli` and `benchmark` executable along with example config file under bin/ directory of current directory.

After build is completed : 
```
cd bin
./resql
```
Start command-line interface (CLI) to connect to server
```
./resql-cli
```

### Internals
* Resql implements RAFT. SQLite statements are replicated among cluster nodes to keep an identical copy of the data on each node. This enables Resql to provide automatic failover capability.
* Resql reads operations from the network and execute them one by one. This provides order and atomic execution of operations.
* Ensuring that retried operations executed exactly once even in the following scenario:
  - Client sends a write operation e.g. `UPDATE my_table SET counter=counter+1 WHERE key='my_key';`
  - Disconnects from the server before receiving the acknowledge due to a network issue.
  - Client retries the same operation after reconnecting to the server.
  - Resql server guarantees that retried operation is executed once and `counter` is incremented by one.















