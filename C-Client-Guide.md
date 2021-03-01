Resql provides minimal API for clients. A quick example:

```c
resql *client;
struct resql_result *rs;
struct resql_column *row;

resql_create(&client, &(struct resql_config){0});
    
resql_put_sql(client, "SELECT 'Hello World!';");
resql_exec(client, true, &rs);
row = resql_row(rs);

printf("%s \n", row[0].text);
    
resql_destroy(client);
```

## Configuration 

client_name : Unique client name, if not provided a random string will be assigned.
cluster_name : Cluster name must match with configured cluster name on servers. This is just a simple security check to prevent clients from connecting to the wrong cluster.
timeout_millis: Timeout for any operation of the client. This timeout applies to connection/reconnection time and query execution time.
urls: Server urls. It is okay to give just one URL. Client will get other nodes' urls when it's connected to one node.
outgoing_addr: Set outgoing address of the client, null for automatic address selection.
outgoing_port: Set outgoing port of the client, null for automatic port selection.