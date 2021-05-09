--
## Supported environments
```
Operating systems : linux, macOS, freeBSD
Architectures     : x86, x86_64, s390x, ppcle64, armv7, armv8
```

## Building from source

- Requirements : CMake, GCC or clang

   ```
   git clone https://github.com/tezc/resql.git
   cd resql
   ./build.sh
   ```
- Build takes ~1 minute. After the build is complete, you can find the executable under the `./bin` directory :
- To start server: `./resql`  
- In another tab, you can start `./resql-cli` to connect to the server via command-line interface

## Get Started
  - [Build from source](https://github.com/tezc/resql/wiki/Build-From-Source)
  - [Using as a docker container](https://github.com/tezc/resql/wiki/Using-as-a-docker-container) 
  - [Using as a systemd service](https://github.com/tezc/resql/wiki/Using-as-a-systemd-service)
## Administration
  - [Configuration](https://github.com/tezc/resql/wiki/Configuration)
  - [Monitoring](https://github.com/tezc/resql/wiki/Monitoring)
## Clients
  - [Java client](https://github.com/tezc/resql/wiki/Java-Client)
  - [Go client](https://github.com/tezc/resql/wiki/Go-Client)
  - [C client](https://github.com/tezc/resql/wiki/C-Client)
