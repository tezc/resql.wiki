# Overview

CLI is automatically built when you run ./build.sh in the source tree. It'll be placed under /bin directory after the build.

To run it,

```
./resql-cli --help

 Resql CLI version : 1 

 -u=<uri>          --uri=<uri>              ex: --uri=127.0.0.1:7600 
 -c=<command>      --command=<command>      ex: ./resql-cli -c="SELECT * FROM resql_sessions"
 -h                --help                   Print this help and exit 
 -v,               --version                Print version and exit  

```

Inside the shell, you can use `.help` for some helper functionality.

```
./resql-cli 
Trying to connect to server at tcp://127.0.0.1:7600 
Connected 

Type .help for usage. 

resql> .help

You can type SQL queries. Commands starts with '.' 
character, they are not interpreted as SQL. 

 .tables                 Print user tables only                  
 .indexes                Print user indexes only                 
 .schema <table>         Print table schema                      
 .alltables              Print all tables                        
 .allindexes             Print all indexes                       
 .vertical               Flip vertical table print flag, default 
                         is automatic, if table does not fit the 
                         screen, it will be printed vertical 
 .help                   Print help screen 

```