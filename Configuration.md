## Configuration
For configuration take a look at the self-documented config file:
https://github.com/tezc/resql/blob/master/bin/resql.ini  

Any configuration in the resql.ini can be given via the command line. Command-line arguments have higher precedence. If an option exists in the file and also given via command line, command line value will be used.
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