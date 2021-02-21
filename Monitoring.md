# Overview

Resql provides three readonly tables for monitoring : 

## resql_sessions
This table shows connected clients. 

| Field        | Description |
| ------------ | ----------- |
| client_name  | Client's name, if client does not specify one, a random values is assigned. |
| client_id    | Internal client id. |
| sequence     | Internal to implementation.|
| local        | Shows which port client connected to. (Server may listen on multiple ports). |
| remote       | Shows client's IP and port.  |
| connect_time | Shows client's connection time. |

```
resql> SELECT * FROM resql_sessions
+-------------+-----------+----------+----------------+-----------------+--------------------------+------+
| client_name | client_id | sequence | local          | remote          | connect_time             | resp |
+-------------+-----------+----------+----------------+-----------------+--------------------------+------+
| cli         | 414       | 0        | 127.0.0.1:7600 | 127.0.0.1:43932 | Sun Feb 21 08:26:41 2021 | null |
+-------------+-----------+----------+----------------+-----------------+--------------------------+------+

```

## resql_statements

Prepared statement info.

| Field        | Description |
| ------------ | ----------- |
| id           | Internal prepared statement id. |
| client_id    | Internal client id. |
| client_name  | Client name.  |
| sql          | Prepared statement sql |

```
resql> SELECT * FROM resql_statements
+----+-----------+-------------+-------------------------------------+
| id | client_id | client_name | sql                                 |
+----+-----------+-------------+-------------------------------------+
| 41 | 39        | myclient    | INSERT INTO test VALUES(?,?)        |
+----+-----------+-------------+-------------------------------------+
| 42 | 39        | myclient    | SELECT * FROM test WHERE name=:name |
+----+-----------+-------------+-------------------------------------+

```

## resql_info
This table contains info about cluster nodes.

```
resql> select * from resql_info

Row number          : 0 

name                : node0 
connected           : true 
role                : leader 
urls                : tcp://node0@127.0.0.1:7600 
version             : 1.0 
git_branch          : master 
git_commit          : 06515e8 
machine             : Linux 5.4.0-65-generic x86_64 
arch                : 64 
pid                 : 142468 
current_time        : 21-02-2021 08:56 
start_date          : 21-02-2021 08:51 
start_time          : 1613886680051 
uptime_seconds      : 293 
uptime_days         : 0 
cpu_sys             : 0.635556 
cpu_user            : 0.788025 
network_recv_bytes  : 8210 
network_send_bytes  : 5790 
network_recv        : 8.02 KB 
network_send        : 5.65 KB 
total_memory_bytes  : 33508634624 
total_memory        : 31.21 GB 
used_memory_bytes   : 2375680 
used_memory         : 2.27 MB 
fsync_max_ms        : 25.823576 
fsync_average_ms    : 10.739568 
snapshot_success    : true 
snapshot_size_bytes : 36864 
snapshot_size       : 36.00 KB 
snapshot_max_ms     : 0.001000 
snapshot_average_ms : 0.001000 
dir                 : /tmp/node0 
disk_used_bytes     : 201503148 
disk_used           : 192.17 MB 
disk_free_bytes     : 22406426624 
disk_free           : 20.87 GB 
--------------------------


```