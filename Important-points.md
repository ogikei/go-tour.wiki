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

この場合、`err is NOT nil.`が出力されそうだが、実際には`err is nil.`が出力される。</br>
なぜなら、interfaceは型情報と参照のペアなので、参照先はnilでも型情報は`*main.myError`となるためである。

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

