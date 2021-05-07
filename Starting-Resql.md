## Supported environments
```
Operating systems : linux, macOS, freeBSD
Architectures     : x86, x86_64, s390x, ppcle64, armv7, armv8
```

## Building from source

Requirements : CMake, GCC or clang

```
git clone https://github.com/tezc/resql.git
cd resql
./build.sh
```
Build takes ~1 minute. After the build is complete, you can find the executable under the `./bin` directory :

```
ra@ra-G3-3590:~/Desktop/resql$ cd bin
ra@ra-G3-3590:~/Desktop/resql/bin$ ll -A
-rwxr-xr-x  1 ra ra  1514872 May  7 22:44 resql*
-rwxr-xr-x  1 ra ra    90776 May  7 22:44 resql-benchmark*
-rwxr-xr-x  1 ra ra    81912 May  7 22:44 resql-cli*
-rw-rw-r--  1 ra ra      471 May  4 18:23 resql.ini
```

To start server: `./resql`  
  
In another tab, you can start `./resql-cli` to connect to the server via command-line interface

## Docker

### Debian based container
If you want to use resql in a docker container :  
- Debian container :   
`docker run -t -d -p 7600:7600 tezc/resql`  
- Alpine container :   
`docker run -t -d -p 7600:7600 tezc/resql:alpine`

The server will listen on port 7600.

## Using as systemd service

- Follow the steps in the first section and build Resql from the source.
- Copy required files :
   ```
   sudo cp bin/resql /usr/local/bin/resql
   sudo cp bin/resql.ini /etc/resql.ini
   sudo cp util/daemon/resql.service /etc/systemd/system/resql.service
   ```  
- Please take a look at `/etc/systemd/system/resql.service` file. It just provides an example configuration. WorkingDirectory points to /tmp, you may want to change that. Also, you should configure the server via /etc/resql.ini configuration file.

- After you configure systemd and Resql, to reload systemd with this new service unit file, run:
   `systemctl daemon-reload`
- To start resql :
   `systemctl start resql`
- If you want to start resql on boot:
   `systemctl enable resql.service`

- If you want to uninstall Resql from your system and systemd configuration : 
   ```
   systemctl stop resql
   systemctl disable resql

   rm -rf /usr/local/bin/resql 
   rm -rf /etc/resql.ini
   rm -rf /etc/systemd/system/resql.service 

   systemctl daemon-reload
   systemctl reset-failed
```

