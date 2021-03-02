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

`client_name` : Unique client name, if not provided a random string will be assigned.  
`cluster_name` : Cluster name must match with configured cluster name on servers. This is just a simple security check to prevent clients from connecting to the wrong cluster.  
`timeout_millis`: Timeout for any operation of the client. This timeout applies to connection/reconnection time and query execution time.  
`urls`: Server urls. It is okay to give just one URL. Client will get other nodes' urls when it's connected to one node.  
`outgoing_addr`: Set outgoing address of the client, null for automatic address selection.  
`outgoing_port`: Set outgoing port of the client, null for automatic port selection.  

```c
int rc;
resql *client;
struct resql_result *rs;
struct resql_column *row;

struct resql_config conf = {
        .client_name = "testclient",
        .cluster_name = "cluster",
        .timeout_millis = 4000,
        .urls = "tcp://127.0.0.1:7600",
};

rc = resql_create(&client, &conf);
if (rc != RESQL_OK) {
    printf("Failed to create client \n");
    exit(1);
}

resql_put_sql(client, "SELECT 'Hello World!';");
resql_exec(client, true, &rs);
row = resql_row(rs);
printf("%s \n", row[0].text);

rc = resql_destroy(client);
if (rc != RESQL_OK) {
    printf("Failed to destory client \n");
    exit(1);
}
```

## Executing Statements
Client has two functions to define operations: `put_prepared()` and `put_sql()`. These methods will put your operations into a buffer, you may call it more than once, then call `resql_exec()`. Basically, `put_**()` will batch your operations, `resql_exec()` will send it to the server and wait for a response.

```c
int rc;
resql *client;
struct resql_result *rs;

rc = resql_create(&client, &(struct resql_config){0});
if (rc != RESQL_OK) {
    printf("Failed to create client \n");
    exit(1);
}

resql_put_sql(client, "CREATE TABLE test (key TEXT, value TEXT);");
rc = resql_exec(client, true, &rs);
if (rc != RESQL_OK) {
    printf("Operation failed : %s \n", resql_errstr(client));
}

// Clean-up
resql_put_sql(client, "DROP TABLE test;");
rc = resql_exec(client, true, &rs);
if (rc != RESQL_OK) {
    printf("Operation failed : %s \n", resql_errstr(client));
}

resql_destroy(client);
```