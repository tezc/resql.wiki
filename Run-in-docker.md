## Docker

### Debian based container
If you want to use resql in a docker container :  
- Debian container :   
`docker run -t -d -p 7600:7600 tezc/resql`  
- Alpine container :   
`docker run -t -d -p 7600:7600 tezc/resql:alpine`

The server will listen on port 7600.