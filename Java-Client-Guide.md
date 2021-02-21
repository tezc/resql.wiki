# Java Client Guide

Resql provides a minimal API for clients.

## Configuration and connecting to cluster

Configuration has 4 parameters :  

  **client name  :** Unique client name, if not provided an UUID will be assigned.  
  **cluster name :** Cluster name must match with configured cluster name on servers. This is just a simple security check to prevent clients connecting to wrong cluster.  
**timeoutMillis:** Timeout for any operation of the client. This timeout applies to connection/reconnection time and query execution time.  
**urls:** Server urls. It is okay to give just one URL. Client will get other nodes' urls when it's connected to one node.


```java

Config c = new Config().setClientName("test-client")
                       .setClusterName("cluster")
                       .setTimeoutMillis(10000)
                       .setUrls(Arrays.asList("tcp://127.0.0.1:7600",
                                              "tcp://127.0.0.1:7601"));
Resql client = null;

try {
    client = ResqlClient.create(c);
} catch (ResqlException e) {
    System.out.println("Failed to connect to server : " + e);
} finally {
    try {
        if (client != null) {
            client.shutdown();
        }
    } catch (ResqlException e) {
        System.out.println("Graceful shutdown failed : " + e);
    }
}
```


## Executing queries

Client has one method to define operations : put(). You put your operations, you may call more than once, then call execute(). Basically, put() will batch your operations, execute() will send it to server and wait for response. 

```java

Resql client = null;

try {
    client = ResqlClient.create(new Config()); // connect to cluster
    client.put("CREATE TABLE test1 (key TEXT, value TEXT);");
    client.execute(false);

} catch (ResqlException e) {
    try {
        if (client != null) {
            client.shutdown();
        }
    } catch (ResqlException e) {
        System.out.println("Graceful shutdown failed : " + e);
    }
}

```
As you can see, execute has a boolean parameter : `execute(boolean readonly)`  
If your operation is readonly, e.g SELECT, set this parameter to true. This is an optimization. Readonly operations don't change the state of the database, so no need to write these operations to WAL file. If you set readonly to true even your operation is not, server will reject your operation and you'll catch that error while developing your application.

## Binding parameters

```java

Resql client = null;

try {
    client = ResqlClient.create(new Config()); // connect to cluster
    client.put("CREATE TABLE test1 (key TEXT, value TEXT);");
    client.execute(false);

    // Option 1, with parameter names
    client.put("INSERT INTO test VALUES(:name,:lastname);");
    client.bind(":name", "jane");
    client.bind(":lastname", "doe");
    client.execute(false);

    // Option 2, with parameter index
    client.put("INSERT INTO test VALUES(?, ?)");
    client.bind(0, "jack");
    client.bind(1, "does");
    client.execute(false);

} catch (ResqlException e) {
    try {
        if (client != null) {
            client.shutdown();
        }
    } catch (ResqlException e) {
        System.out.println("Graceful shutdown failed : " + e);
    }
}
```

