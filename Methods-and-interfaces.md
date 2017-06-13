## Methods

### Methods

Goはクラスという概念がないが、型にメソッドを定義できる。
メソッドは特別なレシーバ引数をとる。
メソッドはレシーバ引数というものを関数に取る。

```go
package main

import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

// メソッド
func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func main() {
	v := Vertex{3, 4}
	fmt.Println(v.Abs())
}
```

### Methods continued

struct型だけでなく、任意の型（type）にもメソッドを宣言できる。
レシーバを伴うメソッドの宣言は、レシーバ型が同じパッケージにある必要がある。
他のパッケージに定義している型に対して、レシーバを伴うメソッドを宣言できない（組み込みのintなどの型も同様）。

```go
package main

import (
	"fmt"
	"math"
)

type MyFloat float64

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

func main() {
	f := MyFloat(-math.Sqrt2)
	fmt.Println(f.Abs())
}
```

### Pointer receivers

レシーバをポインタにすることで、ポインタレシーバを持たせることができる。
参照なので、構造体の値を変更することができる。
*がない場合は値が変更されない。

```go
package main

import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func (v Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
	v.Scale(10)
	fmt.Println(v.Abs())
}

// *の場合25
// *がない場合5
```