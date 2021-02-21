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