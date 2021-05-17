## Configuration
For configuration take a look at the self-documented config file:  
https://github.com/tezc/resql/blob/master/bin/resql.ini  

Any configuration in the resql.ini can be given via the command line. Command-line arguments have higher precedence. If an option exists in the file and also given via the command line, the command line value will be used.
```
e.g 
-----
[node]
name = node0

[advanced]
fsync = true
-----

./resql --node-name=localnode0 --advanced-fsync=false
```

## Management

Resql provides a configuration function, resql() which can be executed either from a client or cli.

- To add a node, after you start the new node, you should add it to the cluster :
  ```
  SELECT resql('add-node','node3@127.0.0.1:7603');
  ```
- To remove a node :
  ```
  SELECT resql('remove-node','node3');
  ```
- Shutdown a node gracefully : 
  ```
  SELECT resql('shutdown', 'node0');
  ```
- Shutdown all nodes gracefully : 
  ```
  SELECT resql('shutdown', '*');
  ```
- Set max database size, e.g ~500 mb :   
  ```
  SELECT resql('max-size', 500000000);
  ```   
  max-size option accepts bytes. When database size reaches this value, write operations will fail until you delete some data and make database size less than max-size bytes.
 
