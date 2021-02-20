## Java Client Guide

Resql provides a minimal API for clients.

1. Configuration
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
```
2. Connecting / disconnecting to cluster

```java
        Config c = new Config().setClientName("test-client")
                               .setClusterName("cluster")
                               .setTimeoutMillis(10000)
                               .setUrls(Arrays.asList("tcp://127.0.0.1:7600",
                                                      "tcp://127.0.0.1:7601"));

        try {
            Resql client = ResqlClient.create(c);
        } catch (ResqlException e) {
            System.out.println("Failed to connect ! " + e);
        }

```


2. Executing queries. 
3. Prepared statements.