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

```go
s, err = Create(&Config{
	ClusterName: "cluster",
	ClientName: "goclient",
	TimeoutMillis: 5000,
	Urls: []string{"tcp://127.0.0.1:7600"},
})

if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

s.PutStatement("SELECT 'Hello World!';")
_, err = s.Execute(false)
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

var column NullString
rs.Row().Read(&column)
fmt.Println(col.String)

err = s.Shutdown()
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}
```

## Executing Statements

Client has one method to define operations: `put()`. This method will put your operations into a buffer, you may call it more than once, then call `execute()`. Basically, `put()` will batch your operations, `execute()` will send it to the server and wait for a response. 

```go
s, err := Create(&Config{})
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

s.PutStatement("CREATE TABLE test1 (key TEXT, value TEXT);")
_, err = s.Execute(false)
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

// Cleanup
s.PutStatement("DROP TABLE test1;")
_, err = s.Execute(false)
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

err = s.Shutdown()
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}
```

As you can see, execute has a boolean parameter: `Execute(readonly bool)`  
If your operation is read-only, e.g SELECT, set this parameter to true. This is an optimization. Readonly operations don't change the state of the database, so no need to write these operations to WAL file. If you set read-only to true even your operation is not, the server will reject your operation and you'll catch that error while developing your application.

## Binding parameters

```go
s, err := Create(&Config{})
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

s.PutStatement("CREATE TABLE test1 (key TEXT, value TEXT);")
_, err = s.Execute(false)
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

// Option - 1, with parameter name
s.PutStatement("INSERT INTO test VALUES(:name,:lastname);")
s.BindParam(":name", "jane")
s.BindParam(":lastname", "doe")

_, err = s.Execute(false)
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

// Option - 2, with index
s.PutStatement("INSERT INTO test VALUES(?,?);")
s.BindIndex(0, "jane")
s.BindIndex(1, "doe")

_, err = s.Execute(false)
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}

// Cleanup
s.PutStatement("DROP TABLE test1;")
_, _ = s.Execute(false)

err = s.Shutdown()
if err != nil {
	fmt.Println(err)
	os.Exit(-1)
}
```