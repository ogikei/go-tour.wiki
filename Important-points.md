## interfaceとnil

interfaceはデータへの参照ではなく、`型情報と参照のペア`となる。

```go
package main

import "fmt"

type myError struct {
    message string
}

func (e *myError) Error() string {
    if e == nil {
        return "myError: <nil>"
    }
    return "myError: " + e.message
}

func myFunc(x int) error {
    var err *myError
    if x < 0 {
        err = &myError{
            message: "x should be positive or zero.",
        }
    }
    return err
}

func main() {
    err := myFunc(10)
    fmt.Println(err)
    if err != nil {
        fmt.Println("err is NOT nil.")
    } else {
        fmt.Println("err is nil.")
    }
}
```

```go
myError: <nil>
err is NOT nil.
```

この場合、`err is nil.`が出力されそうだが、実際には`err is NOT nil.`が出力される。</br>
なぜなら、interfaceは型情報と参照のペアなので、参照先はnilでも型情報は`*main.myError`となるためである。
要するに、型を持っているinterfaceはValueがnilでもnilではないことになる。

```go
func (e *myError) Error() string {
    if e == nil {
        return "myError: <nil>"
    }
    return "myError: " + e.message
}
```

この部分ではinterface自体ではなく`値をnilかどうか判別している`ため、`myError: <nil>`が出力される。</br>
なので、interfaceを判定する際は注意が必要である。

```go
---- err ----
is nil: false
Type: *main.myError
Value: <nil>
---- trueNil ----
is nil: true
Type: <nil>
Value: <invalid reflect.Value>
```

## メソッド内でレシーバ（this, self）がnilでないことをチェックすることに意味がある

多言語の場合、例えば`person.sayHello()`を実行した際にpersonがnullの場合はExceptionが発生する。</br>
しかし、goではpersonが`structのポインタであれば`nilの場合でも問題なくメソッドを呼び出すことができる。</br>
また、personインターフェースの型情報がstructのポインタであり、参照がnilの場合でもメソッドを呼び出すことができる。

```go
package main

import "fmt"

type hello interface {
	sayHello()
}

type Person struct {
	name string
}

// nilの判定はメソッド内に記述しておくこと
func (p *Person) sayHello() {
	if p == nil {
		fmt.Println("Hello, I'm <nil>")
	} else {
		fmt.Println("Hello, I'm ", p.name)
	}
}

func main() {
	var p *Person
        // pがnilでもメソッドは実行可能
	p.sayHello() // I'm <nil>.

        // interfaceそのものから呼び出すとエラー
	var h hello
	// h.sayHello() // panic: runtime error

	h = p
        // interface hはnilだが、struct pへの参照をもたせることにより実行可能となる（型情報があり、Valueがnil）。
	// p is nil. But h is not nil (h has type information).
	h.sayHello() // I'm <nil>
}
```

```go
Hello, I'm <nil>
Hello, I'm <nil>
```