Resql provides minimal API for clients. A quick example:

```go
s, _ := Create(&Config{})
s.PutStatement("SELECT 'Hello World!';")
rs, err := s.Execute(true)

var col NullString
rs.Row().Read(&col)
fmt.Println(col.String)

s.Shutdown()
```

## Configuration

`ClientName` : Unique client name, if not provided a random string will be assigned.  
`ClusterName` : Cluster name must match with configured cluster name on servers. This is just a simple security check to prevent clients from connecting to the wrong cluster.  
`TimeoutMillis` : Timeout for any operation of the client. This timeout applies to connection/reconnection time and query execution time.  
`Urls`: Server urls. It is okay to give just one URL. Client will get other nodes' urls when it's connected to one node.  
`OutgoingAddr`: Set outgoing address of the client, null for automatic address selection.  
`OutgoingPort`: Set outgoing port of the client, null for automatic port selection.  