# performance


![Status](https://img.shields.io/badge/status-beta-blue)

## What is Resql?

Resql is a SQL database server that uses SQLite as its SQL engine and it provides replication and automatic failover capabilities.

A database system should be fast replicated and consistent. Resql is an attempt to implement a better database than current existing databases in these aspects.

### Consistency
Resql provides the maximum consistency level a database system can provide:

1. Implements RAFT consensus algorithm
2. Provides exactly-once execution
3. Provides strict serializable consistency level

### Internals
* Implementing RAFT, SQLite statements are replicated among cluster nodes to keep identical copy of the data on each node. This enables Resql to provide automatic failover capability.
* Reading operations from the network and executing them one by one. This provides order and atomic execution of operations.
* Ensuring that retried operations executed exactly-once even in the following scenario:
  - Client sends a write operation e.g. `UPDATE my_table SET counter=counter+1 WHERE key='my_key';`
  - Disconnects from server before receiving the acknowledge due to a network issue
  - Retries the same operation after reconnecting to the server
  - Resql server guarantees that retried operation is executed once and counter is incremented by one

### Pros
* Can be used as a single node persistent database
* Can bu used as a cluster with replication and failover mechanisms
* Simple and easy to be used with minimum configuration, minimum API
* C, Java and Go clients are available
* JSON, Full-Text Search(FST5), RTree and Geopoly SQLite extensions are included
* Each operation is atomic
* Operations can be batched together, even read and write operations can be combined together. e.g. SELECT and INSERT in a single batch
* A batch operation is executed in a single implicit transaction; either all succeed or fail

### Cons
* Explicit transactions are not supported. e.g. No BEGIN, COMMIT or ROLLBACK
* Not suitable for long running analytical queries. e.g. Queries takes tens of seconds











