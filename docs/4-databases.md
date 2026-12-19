```shell
go get github.com/go-sql-driver/mysql
go get github.com/go-sql-driver/mysql@v1.0.3
go mod verify
go mod download
```

Or if you’ve removed all references to the package in your code, you could run go mod tidy,
which will automatically remove any unused packages from your go.mod and go.sum files.
```shell
go mod tidy -v
```