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

### Pointers and functions

&ではポインタを渡しているので、*が必要となる。

```go
package main

import (
	"fmt"
	"math"
)

type Vertex struct {
	X, Y float64
}

func Abs(v Vertex) float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}

func Scale(v *Vertex, f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
	Scale(&v, 10)
	fmt.Println(Abs(v))
}
```

### Methods and pointer indirection

普通に引数として渡す場合はポインタの定義同士で合わせる必要があるが、
メソッドがポインタレシーバの場合は暗黙的に変換される。

```go
package main

import "fmt"

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Scale(f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func ScaleFunc(v *Vertex, f float64) {
	v.X = v.X * f
	v.Y = v.Y * f
}

func main() {
	v := Vertex{3, 4}
        // vはポインタではないが、(&v).Scale(2)と暗黙的に変換される
	v.Scale(2)
	ScaleFunc(&v, 10)

        // ポインタをpに格納しているが、
	p := &Vertex{4, 3}
	p.Scale(3)
	ScaleFunc(p, 8)

	fmt.Println(v, p)
}
```

## Interfaces

### Interfaces

interface型は、メソッドのシグニチャの集まりで定義する。
そのメソッドの集まりを実装した値を、interface型の変数へ持たせることができる。

```go
package main

import (
	"fmt"
	"math"
)

type Abser interface {
	Abs() float64
}

func main() {
	var a Abser
	f := MyFloat(-math.Sqrt2)
	v := Vertex{3, 4}

	a = f  // a MyFloat implements Abser
	a = &v // a *Vertex implements Abser

	// In the following line, v is a Vertex (not *Vertex)
	// and does NOT implement Abser.
	a = v

	fmt.Println(a.Abs())
}

type MyFloat float64

func (f MyFloat) Abs() float64 {
	if f < 0 {
		return float64(-f)
	}
	return float64(f)
}

type Vertex struct {
	X, Y float64
}

func (v *Vertex) Abs() float64 {
	return math.Sqrt(v.X*v.X + v.Y*v.Y)
}
```

### Interfaces are implemented implicitly

型にメソッドを実装していくことによって、インタフェースを実装する（満たす）。
Goではインタフェースを実装することを明示的に宣言する必要はない（Javaなどのように"implements"キーワードは必要がない）。

ここでは、インターフェースはM()を定義しているので、M()にメソッド(t T)を宣言することで、暗黙的にインターフェースを実装している。

```go
package main

import "fmt"

type I interface {
	M()
}

type T struct {
	S string
}

// This method means type T implements the interface I,
// but we don't need to explicitly declare that it does so.
func (t T) M() {
	fmt.Println(t.S)
}

func main() {
	var i I = T{"hello"}
	i.M()
}
```

### Interface values

インターフェースの値は、値と具体的な型のタプルのように考えることができる。

`(value, type)`

インターフェースの値は、特定の基底になる具体的な型の値を保持する。</br>
インターフェースの値のメソッドを呼び出すと、その基底型の同じ名前のメソッドが実行される。

なので`i = &T{"Hello"}`では`("Hello", struct)`となる。

```go
package main

import (
	"fmt"
	"math"
)

type I interface {
	M()
}

type T struct {
	S string
}

func (t *T) M() {
	fmt.Println(t.S)
}

type F float64

func (f F) M() {
	fmt.Println(f)
}

func main() {
	var i I

	i = &T{"Hello"}
	describe(i)
	i.M()

	i = F(math.Pi)
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
```

### Interface values with nil underlying values

Goではnilをレシーバーとして呼び出されても適切に処理するメソッドを記述するのが一般的(下記のMメソッドのように)。</br>
具体的な値がnilでないインターフェースの値は、それ自体がnilではないことに注意すること。

```go
package main

import "fmt"

type I interface {
	M()
}

type T struct {
	S string
}

func (t *T) M() {
	if t == nil {
		fmt.Println("<nil>")
		return
	}
	fmt.Println(t.S)
}

func main() {
	var i I

	var t *T
	i = t
	describe(i)
	i.M()

	i = &T{"hello"}
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
```

```go
(<nil>, *main.T)
<nil>
(&{hello}, *main.T)
hello
```

### Nil interface values

nilインターフェースの値は、値も具体的な型も保持しない。</br>
呼び出すために必要なメソッドを示す型がインターフェースのタプル内に存在しないため、nilインターフェースのメソッドを呼び出すとランタイムエラーになる。</br>
Printfでは`(<Nil>, <Nil>)`となる。

```go
package main

import "fmt"

type I interface {
	M()
}

func main() {
	var i I
	describe(i)
	i.M()
}

func describe(i I) {
	fmt.Printf("(%v, %T)\n", i, i)
}
```

### The empty interface

0個のメソッドを指定されたインターフェース型は、空のインターフェースと呼ばれる。

`interface{}`

空のインターフェースは、任意の型の値を保持できる（全ての型は、少なくとも0個のメソッドを実装している）。</br>
空のインターフェースは、未知の型の値を扱うコードで使用される。例えば、fmt.Printはinterface{}型の任意の数の引数を受け取る。



```go
package main

import "fmt"

func main() {
	var i interface{}
	describe(i)

	i = 42
	describe(i)

	i = "hello"
	describe(i)
}

func describe(i interface{}) {
	fmt.Printf("(%v, %T)\n", i, i)
}
```

## Type assertions

### Type assertions

型アサーションは、インターフェースの値の基になる具体的な値を利用する手段を提供する。

`t := i.(T)`

この文は、インターフェースの値iが具体的な型Tを保持し、基になるTの値を変数tに代入することを主張する。</br>
iがTを保持していない場合、この文はpanicを引き起こす。

インターフェースの値が特定の型を保持しているかどうかをテストするために、型アサーションは2つの値（基になる値とアサーションが成功したかどうかを報告するブール値）を返すことができる。

`t, ok := i.(T)`

iがTを保持していれば、tは基になる値になり、okは真(true)になる。
下記の例で言うと、

```go
var i interface{} = "hello"
s := i.(string)
```

ここでインターフェースは`("hello", string)`となるので、`i.(string)`でstring型を保持していることは正しいということになる。なので、結果として`(hello, true)`となる。</br>
そうでなければ`(ゼロ値, false)`になり、panicは起きない。

```go
package main

import "fmt"

func main() {
	var i interface{} = "hello"

	s := i.(string)
	fmt.Println(s)

	s, ok := i.(string)
	fmt.Println(s, ok)

	f, ok := i.(float64)
	fmt.Println(f, ok)

	f = i.(float64) // panic
	fmt.Println(f)
}
```

### Type switches

ScalaのCase文に似ている。</br>
型switchの宣言は、型アサーションi.(T)と同じ構文を持つが、特定の型Tはキーワード`type`に置き換えられる。

```go
package main

import "fmt"

func do(i interface{}) {
	switch v := i.(type) {
	case int:
		fmt.Printf("Twice %v is %v\n", v, v*2)
	case string:
		fmt.Printf("%q is %v bytes long\n", v, len(v))
	default:
		fmt.Printf("I don't know about type %T!\n", v)
	}
}

func main() {
	do(21)
	do("hello")
	do(true)
}
```

## Stringers

### Stringers

最もよく使われているinterfaceの1つにfmtパッケージに定義されている`Stringer`がある。

```go
type Stringer interface {
    String() string
}
```

Stringerインタフェースはstringとして表現することができる型で、fmtパッケージ(と、多くのパッケージ)では、変数を文字列で出力するためにこのインタフェースがあることを次のExerciseで確認してみる。

```go
package main

import "fmt"

type Person struct {
	Name string
	Age  int
}

func (p Person) String() string {
	return fmt.Sprintf("%v (%v years)", p.Name, p.Age)
}

func main() {
	a := Person{"Arthur Dent", 42}
	z := Person{"Zaphod Beeblebrox", 9001}
	fmt.Println(a, z)
}
```

### [Exercise] Stringers

IPAddr型の場合に.を連結させるようにする。

```go
package main

import "fmt"

type IPAddr [4]byte

// TODO: Add a "String() string" method to IPAddr.
func (ip IPAddr) String() string {
	return fmt.Sprintf("%v.%v.%v.%v", ip[0], ip[1], ip[2], ip[3])
}

func main() {
	hosts := map[string]IPAddr{
		"loopback":  {127, 0, 0, 1},
		"googleDNS": {8, 8, 8, 8},
	}
	for name, ip := range hosts {
		fmt.Printf("%v: %v\n", name, ip)
	}
}
```

## Errors

Goのプログラムは、エラーの状態を`error変数`で表現する。
error型はfmt.Stringerに似た組み込みのインタフェースとなる。

```go
type error interface {
    Error() string
}
```

（fmt.Stringerと同様に、fmtパッケージは、`変数を文字列で出力する際にerrorインタフェースを確認`する。）

よく関数は`error変数`を返し、呼び出し元はエラーが`nil`かどうかを確認することでエラーをハンドル(取り扱い)する。

```go
i, err := strconv.Atoi("42")
// このようにエラーハンドリングする
if err != nil {
    fmt.Printf("couldn't convert number: %v\n", err)
    return
}
fmt.Println("Converted integer:", i)
```

`nilのerrorは成功したこと`を示し、`nilではないerrorは失敗`したことを示します。

### Errors

```go
package main

import (
	"fmt"
	"time"
)

type MyError struct {
	When time.Time
	What string
}

// このメソッドでMyErrorが返すerrorのフォーマットを変更している。
func (e *MyError) Error() string {
	return fmt.Sprintf("at %v, %s",
		e.When, e.What)
}

func run() error {
	return &MyError{
		time.Now(),
		"it didn't work",
	}
}

func main() {
	if err := run(); err != nil {
		fmt.Println(err)
	}
}
```

### [Exercise] Errors

なぜfloat64にキャストしないと無限ループになるのか？

```txt
fmt.Sprint(e) will call e.Error() to convert the value e to a string. If the Error() method calls fmt.Sprint(e), then the program recurses until out of memory.

You can break the recursion by converting the e to a value without a String or Error method
```

要するに、</br>
`fmt.Spring(e)`はvalue eをstringに変換するために`e.Error()`を呼ぶ。</br>
そうなるとプログラムはOut of memoryになるまで再帰的に実行されてしまう。それを防ぐためにeをstring, error method以外の値に変換する必要がある。

```go
package main

import (
	"fmt"
	"math"
)

type ErrNegativeSqrt float64

func (e ErrNegativeSqrt) Error() string {
	return fmt.Sprintf("cannot Sqrt negative number: ", float64(e))
}

func Sqrt(x float64) (float64, error) {
	if x < 0 {
		// error型を返すようになっているので、ErrNegativeSqrt(x)でキャストされ、
		// ErrNegativeSqrt型のError処理が呼ばれる。
		// x.Error() -> e.Error()
		// ここでe ErrNegativeSqrtなので、e.Error()が再度呼ばれ、無限ループになってしまう。
                // 要するにfunc (e ErrNegativeSqrt) Error() stringが延々と繰り返されてしまう。
		return 0, ErrNegativeSqrt(x)
	}
	z := 1.0
	for i := 0; i < 10; i++ {
		z = z - (math.Pow(z, 2)-x)/(2*z)
		fmt.Println(z)
	}
	return z, nil
}

func main() {
	fmt.Println(Sqrt(2))
	fmt.Println(Sqrt(-2))
}
```

## Readers

### Readers

`ioパッケージ`は、データストリームを読むことを表現する`io.Readerインタフェース`を規定している。</br>
Goの標準ライブラリには、`インタフェース、ファイル、ネットワーク接続、圧縮、暗号化、など`で多くの実装がある。

io.Readerインタフェースは`Readメソッド`を持つ。

```go
func (T) Read(b []byte) (n int, err error)
```

Readは、データを与えられたバイトスライスへデータを入れ、入れたバイトのサイズとエラーの値を返す。ストリームの終端は、io.EOFのエラーで返す。

下記のコードは、strings.Readerを作成し、8byte毎に読み出している。

```go
package main

import (
	"fmt"
	"io"
	"strings"
)

func main() {
        // Reader作成
	r := strings.NewReader("Hello, Reader!")

	b := make([]byte, 8)
	for {
                // 8byteずつ格納していく
		n, err := r.Read(b)
		fmt.Printf("n = %v err = %v b = %v\n", n, err, b)
		fmt.Printf("b[:n] = %q\n", b[:n]
                // ここで終了制御
		if err == io.EOF {
			break
		}
	}
}
```

```txt
n = 8 err = <nil> b = [72 101 108 108 111 44 32 82]
b[:n] = "Hello, R"
n = 6 err = <nil> b = [101 97 100 101 114 33 32 82]
b[:n] = "eader!"
n = 0 err = EOF b = [101 97 100 101 114 33 32 82]
b[:n] = ""
```

### [Exercise] Readers

この2つを参照。

[reader.Validate](https://github.com/golang/tour/blob/master/reader/validate.go)

[io.Reader](https://github.com/golang/go/blob/master/src/io/io.go)

```go
type Reader interface {
	Read(p []byte) (n int, err error)
}
```

ここのinterfaceにstruct型のMyReaderを入れている。

```go
// io.ReaderインターフェースにMyReaderを入れている。
func Validate(r io.Reader) {
	b := make([]byte, 1024, 2048)
	i, o := 0, 0
	for ; i < 1<<20 && o < 1<<20; i++ { // test 1mb
		n, err := r.Read(b)
...
```

ここで以前学んだ`(value, type)`になぞって`(<nil>, MyReader)`となる。</br>
なので、`r.Read(b)`は下記のコードのReadを呼ぶことになる。

```go
package main

import "golang.org/x/tour/reader"

type MyReader struct{}

// TODO: Add a Read([]byte) (int, error) method to MyReader.
func (reader MyReader) Read(bs []byte) (int, error) {
	for i := range bs {
		bs[i] = 65
	}
	return len(bs), nil
}

func main() {
	reader.Validate(MyReader{})
}
```

### [Exercise] rot13Reader

```go
package main

import (
	"fmt"
	"io"
	"os"
	"strings"
)

type rot13Reader struct {
	r io.Reader
}

func (r13 rot13Reader) Read(bs []byte) (int, error) {
	n, err := r13.r.Read(bs)
	if err != nil {
		return 0, fmt.Errorf("failed read!!")
	}
	result := CalcRot13(n, bs)
	return len(result), err
}

func CalcRot13(n int, bs []byte) []byte {
	fmt.Println(n)
	for i := 0; i < n; i++ {
		switch {
		case (bs[i] >= byte('a') && bs[i] <= byte('m')) || (bs[i] >= byte('A') && bs[i] <= byte('M')):
			bs[i] += 13
		case (bs[i] >= byte('n') && bs[i] <= byte('z')) || (bs[i] >= byte('N') && bs[i] <= byte('Z')):
			bs[i] -= 13
		}
	}
	return bs
}

func main() {
	s := strings.NewReader("Lbh penpxrq gur pbqr!")
	r := rot13Reader{s}
	io.Copy(os.Stdout, &r)
}
```

## Images

### Images

imageパッケージは、以下のImageインタフェースを定義している。

```go
package image

type Image interface {
    ColorModel() color.Model
    Bounds() Rectangle
    At(x, y int) color.Color
}
```

**Note:** Boundsメソッドの戻り値である`Rectangle`は、imageパッケージの`image.Rectangle`に定義がある。

color.Colorとcolor.Modelは共にインタフェースだが、定義済みのcolor.RGBAとcolor.RGBAModelを使うことで、このインタフェースを無視できる。これらのインタフェースは、[image/colorパッケージ](https://golang.org/pkg/image/color/)で定義されている。

```go
package main

import (
	"fmt"
	"image"
)

func main() {
	m := image.NewRGBA(image.Rect(0, 0, 100, 100))
	fmt.Println(m.Bounds())
	fmt.Println(m.At(0, 0).RGBA())
}
```

### [Exercise] Images

`color.Colorインターフェース`は次のようになっている。

```go
package color

type Color interface {
        RGBA() (r, g, b, a uint32)
}
```

なので、`color.Colorインターフェース`にはRGBAメソッドを実装している値を入れることができる。</br>
https://golang.org/pkg/image/color/#Color

なので、上記ドキュメントにある次のような構造体を用いることができる。

```go
type RGBA struct {
        R, G, B, A uint8
}

func (c RGBA) RGBA() (r, g, b, a uint32)
```

構造体`RGBA`は`(c RGBA) RGBA()`メソッドを実装しているので、color.Colorに格納することができる。

```go
package main

import (
	"golang.org/x/tour/pic"
	"image"
	"image/color"
)

type Image struct {
	Width  int
	Height int
}

func (img Image) ColorModel() color.Model {
        // color.Modelインターフェースは既に定義済みのcolor.RGBAModelを使用可能。
	return color.RGBAModel
}

func (img Image) Bounds() image.Rectangle {
	return image.Rect(0, 0, img.Width, img.Height)
}

func (img Image) At(x, y int) color.Color {
        // 構造体RGBAはRGBA()メソッドを実装しているので、color.Colorとして返すことができる。
	return color.RGBA{uint8(x % 256), uint8(y % 256), 255, 255}
}

func main() {
	m := Image{1024, 256}
	pic.ShowImage(m)
}
```