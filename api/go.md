# Go

A cgo wrapper over the C ABI. Construct a `Shazam` from a JSON spec, then drive it
with `Command(json) -> json` — `index` first, then `match`.

```bash
go get github.com/wickra-lib/wickra-shazam-go
```

```go
package main

import (
	"fmt"

	wickra "github.com/wickra-lib/wickra-shazam-go"
)

func main() {
	spec := `{"features":[{"kind":"price","field":"close"}],
	  "window":1,"metric":"euclid"}`

	shazam, err := wickra.New(spec)
	if err != nil {
		panic(err)
	}
	defer shazam.Close()

	if _, err := shazam.Command(`{"cmd":"index","history":[
	  {"time":1,"open":100,"high":100,"low":100,"close":100,"volume":1},
	  {"time":2,"open":70,"high":70,"low":70,"close":70,"volume":1},
	  {"time":3,"open":90,"high":90,"low":90,"close":90,"volume":1}]}`); err != nil {
		panic(err)
	}
	report, err := shazam.Command(`{"cmd":"match","k":1,"current":[
	  {"time":4,"open":71,"high":71,"low":71,"close":71,"volume":1}]}`)
	if err != nil {
		panic(err)
	}
	fmt.Println("wickra-shazam", wickra.Version())
	fmt.Println(report)
}
```

## More

- [Go module (pkg.go.dev)](https://pkg.go.dev/github.com/wickra-lib/wickra-shazam-go)
- [Source & examples](https://github.com/wickra-lib/wickra-shazam/tree/main/examples/go)
