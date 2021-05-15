## What is Resql?

Resql is a SQL database server that uses SQLite as its SQL engine and it provides replication and fail-over capabilities.

### What are we trying to solve?

Resql tries to be a fast and consistent database. 

### Consistency level 
Resql is a strict serializable database. If you're not familiar with distributed systems, basically, Resql reads operations from network, applies them one by one. So, all operations are ordered. No operations overlap with each other.  


Also, Resql provides exactly-once execution. e.g Client sends "update counter=counter+1 where key='mykey'";. If client disconnects from server, 



Raft, performance Consistency, performanced
Consistency 2 cümle
performance -> benchmark bi 

