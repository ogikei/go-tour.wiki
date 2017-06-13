

## Map

mapの基本的な定義方法。
マップのゼロ値はnilとなり、make関数で初期化する必要がある。

```go
type Vertex struct {
	Lat, Long float64
}

var m map[string]Vertex

func main() {
	m = make(map[string]Vertex)
	m["Bell Labs"] = Vertex{
		40.68433, -74.39967,
	}
	fmt.Println(m["Bell Labs"])
}
```

mapリテラルの定義方法。

```go
var m = map[string]Vertex{
	"Bell Labs": Vertex{
		40.68433, -74.39967,
	},
	"Google": Vertex{
		37.42202, -122.08408,
	},
}
```

mapに指定するvalueの部分は型名を省略可能。

```go
var m = map[string]Vertex{
	"Bell Labs": {40.68433, -74.39967},
	"Google":    {37.42202, -122.08408},
}
```

deleteで要素を削除することができる。

```go
func main() {
	m := make(map[string]int)

	m["Answer"] = 42
	fmt.Println("The value:", m["Answer"])

	m["Answer"] = 48
	fmt.Println("The value:", m["Answer"])

	delete(m, "Answer")
	fmt.Println("The value:", m["Answer"])

        // Output => 0 false
	v, ok := m["Answer"]
	fmt.Println("The value:", v, "Present?", ok)
}
```

[Exercise] WordCount

```go
package main

import (
	"golang.org/x/tour/wc"
	"strings"
)

func WordCount(s string) map[string]int {
	ss := strings.Fields(s)
	m := make(map[string]int)
	for _, v := range ss {
		m[v]++
	}
	return m
}

func main() {
	wc.Test(WordCount)
}
```