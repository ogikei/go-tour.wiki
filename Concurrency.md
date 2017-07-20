## Goroutines

### Goroutines

`goroutine`(ゴルーチン)は、Goのランタイムに管理される軽量なスレッド。

`go f(x, y, z)`と書けば、新しいgoroutineが実行される。

`f(x, y, z)`, `f , x , y , z`の評価は`実行元(current)のgoroutine`で実行され、fの実行は、`新しいgoroutine`で実行される。

goroutineは、`同じアドレス空間で実行される`ため、共有メモリへのアクセスは必ず`同期`する必要がある。syncパッケージは同期する際に役に立つ方法を提供しているが、`別の方法があるためそれほど必要ない`。

```go
package main

import (
	"fmt"
	"time"
)

func say(s string) {
	for i := 0; i < 5; i++ {
		time.Sleep(100 * time.Millisecond)
		fmt.Println(s)
	}
}

func main() {
	go say("world")
	say("hello")
}
```

### Channels

チャネル（Channel）型は、チャネルオペレータの`<-`を用いて値の送受信ができる通り道。

```go
ch <- v    // vをチャネルchへ送信する
v := <-ch  // chから受信した変数をvへ割り当てる
（データは矢印の方向に流れる）
```

マップとスライスのように、チャネルは使う前に以下のように生成する。

```go
ch := make(chan int)
```

通常、片方が準備できるまで送受信はブロックされる。これにより明確なロックや条件変数がなくても、goroutineの同期を可能にする。

サンプルコードはスライス内の数値を合算し、2つのgoroutine間で作業を分配する。両方のgoroutineで計算が完了すると最終結果が計算される。

```go
package main

import "fmt"

func sum(s []int, c chan int) {
	sum := 0
	for _, v := range s {
		sum += v
	}
	c <- sum // send sum to c
}

func main() {
	s := []int{7, 2, 8, -9, 4, 0}

	c := make(chan int)
	go sum(s[:len(s)/2], c)
	go sum(s[len(s)/2:], c)
	x, y := <-c, <-c // receive from c

	fmt.Println(x, y, x+y)
}
```

### Buffered Channels

チャネルはバッファ（buffer）として使える。バッファを持つチャネルを初期化するには、`makeの２つ目の引数`にバッファの長さを与える。

```go
ch := make(chan int, 100)
```

バッファが詰まった時は、チャネルへの送信はブロックされ、バッファが空の時にはチャネルからの受信をブロックする。
バッファが詰まるようにサンプルコードを変更し、何が起きるのかを見てみる。

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	ch <- 1
	ch <- 2
	ch <- 3
	fmt.Println(<-ch)
	fmt.Println(<-ch)
	fmt.Println(<-ch)
	fmt.Println(<-ch)
}

/*
1
2
3
fatal error: all goroutines are asleep - deadlock!

goroutine 1 [chan receive]:
main.main()
	/tmp/sandbox808017865/main.go:13 +0x320
*/
```

### Range and Close

送り手はこれ以上の送信する値がないことを示すため、チャネルをcloseできる。受け手は受信の式に2つ目のパラメータを割り当てることで、そのチャネルがcloseされているかどうかを確認できる。

```go
v, ok := <-ch
```

受信する値がないかつ、チャネルが閉じているならokの変数は`false`になる。

ループの`fori := range c`は、チャネルが閉じられるまでチャネルから値を繰り返し受信し続ける。

**注意:** `送り手のチャネルだけ`をcloseしてください。受け手はcloseしてはいけない。もしcloseしたチャネルへ送信するとパニック（panic）する。

**もう一つ注意:** チャネルはファイルとは異なり、通常はcloseする必要はない。closeするのは`これ以上値が来ないことを受け手が知る必要があるときにだけ`。例えばrangeループを終了するという場合など。

```go
package main

import (
	"fmt"
)

func fibonacci(n int, c chan int) {
	x, y := 0, 1
	for i := 0; i < n; i++ {
		c <- x
		x, y = y, x+y
	}
	close(c)
}

func main() {
	c := make(chan int, 10)
	go fibonacci(cap(c), c)
        // close(c)していないとすべての結果を出力した後にdead lockを起こす。
	for i := range c {
		fmt.Println(i)
	}
}
```

### Select

selectステートメントは、goroutineを複数の通信操作で待たせる。

selectは複数あるcaseのいずれかが準備できるようになるまでブロックし、準備ができたcaseを実行する。もし、複数のcaseの準備ができている場合、caseはランダムに選択される。

```go
package main

import "fmt"

func fibonacci(c, quit chan int) {
	x, y := 0, 1
	for {
		select {
		case c <- x:
			x, y = y, x+y
		case <-quit:
			fmt.Println("quit")
			return
		}
	}
}

func main() {
	c := make(chan int)
	quit := make(chan int)
	go func() {
		for i := 0; i < 10; i++ {
			fmt.Println(<-c)
		}
		quit <- 0
	}()
	fibonacci(c, quit)
}
```

### Default Selection

どのcaseも準備ができていないのであれば、selectの中のdefaultが実行される。
ブロックせずに送受信するならdefaultのcaseを使うこと。

```go
select {
case i := <-c:
    // use i
default:
    // receiving from c would block
}
```

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	tick := time.Tick(100 * time.Millisecond)
	boom := time.After(500 * time.Millisecond)
	for {
		select {
		case <-tick:
			fmt.Println("tick.")
		case <-boom:
			fmt.Println("BOOM!")
			return
		default:
			fmt.Println("    .")
			time.Sleep(50 * time.Millisecond)
		}
	}
}
```

### [Exercise] Equivalent Binary Trees

```go
package main

import (
	"fmt"
	"golang.org/x/tour/tree"
)

// Walk walks the tree t sending all values
// from the tree to the channel ch.
func Walk(t *tree.Tree, ch chan int) {
	_walk(t, ch)
	close(ch)
}

func _walk(t *tree.Tree, ch chan int) {
	if t != nil {
		_walk(t.Left, ch)
		ch <- t.Value
		_walk(t.Right, ch)
	}
}

// Same determines whether the trees
// t1 and t2 contain the same values.
func Same(t1, t2 *tree.Tree) bool {
	ch1 := make(chan int)
	ch2 := make(chan int)
	go Walk(t1, ch1)
	go Walk(t2, ch2)
	for c := range ch1 {
		if c != <-ch2 {
			return false
		}
	}
	return true
}

func main() {
	ch := make(chan int)
	t := tree.New(1)
	go Walk(t, ch)
	for c := range ch {
		fmt.Println(c)
	}

	result1 := Same(tree.New(2), tree.New(2))
	fmt.Println(result1)
	result2 := Same(tree.New(2), tree.New(3))
	fmt.Println(result2)
}
```

## Mutex

### sync.Mutex

これまでチャネルがgoroutineとコミュニケーションするための素晴らしい方法であることを見てきた。

しかし、コミュニケーションが必要ない場合はどうだろう？あるgoroutineが変数へのコンフリクトを避けるためだけに、一時的に変数へアクセスできるようにしたい場合はどうしたらいいだろう。

このコンセプトは、`排他制御(mutual exclusion)`と呼ばれ、このデータ構造を指す一般的な名前は`mutex(ミューテックス)`と呼ばれる。
Goの標準ライブラリは排他制御を`sync.Mutex`と次の二つのメソッドで提供する。

```go
Lock
Unlock
```

Incメソッドにあるように`Lock`と`Unlock`で囲むことで排他制御で実行するコードを定義することができる。</br>
ValueメソッドのようにmutexがUnlockされることを保証するために`defer`を使うこともできる。

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

// SafeCounter is safe to use concurrently.
type SafeCounter struct {
	v   map[string]int
	mux sync.Mutex
}

// Inc increments the counter for the given key.
func (c *SafeCounter) Inc(key string) {
	c.mux.Lock()
	// Lock so only one goroutine at a time can access the map c.v.
	// v["somekey"] -> 1..1000
	c.v[key]++
	c.mux.Unlock()
}

// Value returns the current value of the counter for the given key.
func (c *SafeCounter) Value(key string) int {
	c.mux.Lock()
	// Lock so only one goroutine at a time can access the map c.v.
	defer c.mux.Unlock()
	// rerutn -> deferの順で実行される
	// なので、returnが実行されるまでunlockは解除しないということになる
	return c.v[key]
}

func main() {
	c := SafeCounter{v: make(map[string]int)}
	for i := 0; i < 1000; i++ {
		go c.Inc("somekey")
	}

	time.Sleep(time.Second)
	fmt.Println(c.Value("somekey"))
}
```

## [Exercise] Web Crawler

```go
package main

import (
	"fmt"
)

type Fetcher interface {
	// Fetch returns the body of URL and
	// a slice of URLs found on that page.
	Fetch(url string) (body string, urls []string, err error)
}

// Crawl uses fetcher to recursively crawl
// pages starting with url, to a maximum of depth.
func Crawl(url string, depth int, fetcher Fetcher) {
	//
	type moreUrls struct {
		depth int
		urls  []string
	}
	// チャネルにする
	more := make(chan moreUrls)

	// 並列で実行することになる関数
	// 引数で受けとたurlのurlsをmoreUrlsに入れ、更にdepthを+1して返す
	getPage := func(url string, depth int) {
		body, urls, err := fetcher.Fetch(url)
		if err != nil {
			fmt.Println(err)
		} else {
			fmt.Printf("found: %d %s %q\n", depth, url, body)
		}
		more <- moreUrls{depth + 1, urls}
	}

	// 未処理のスレッドを記録しておく変数
	// 下のgetPageでmoreに検索対象を追加しているのでここでは1となる
	outstanding := 1
	// 最初はdepth0から並列で実行する
	go getPage(url, 0)

	// urlに対して既に訪れたかどうかを記録するmap
	visited := map[string]bool{url: true}

	// 検索対象がなくなったら処理を終える
	for outstanding > 0 {
		next := <-more
		// moreから検索対象を1つ受け取ったのでデクリメント
		outstanding--
		// 引数で指定したdepthを越えた場合は何もせずループに戻る
		if next.depth > depth {
			continue
		}
		// 階層単位で並列化している
		for _, url := range next.urls {
			// 既に訪れたページだったらスルーする
			if _, seen := visited[url]; seen {
				continue
			}
			visited[url] = true
			// moreに新たな検索対象が入れられたのでインクリメント
			outstanding++
			go getPage(url, next.depth)
		}
	}
}

func main() {
	Crawl("http://golang.org/", 4, fetcher)
}

// fakeFetcher is Fetcher that returns canned results.
type fakeFetcher map[string]*fakeResult

type fakeResult struct {
	body string
	urls []string
}

func (f fakeFetcher) Fetch(url string) (string, []string, error) {
	if res, ok := f[url]; ok {
		return res.body, res.urls, nil
	}
	return "", nil, fmt.Errorf("not found: %s", url)
}

// fetcher is a populated fakeFetcher.
var fetcher = fakeFetcher{
	"http://golang.org/": &fakeResult{
		"The Go Programming Language",
		[]string{
			"http://golang.org/pkg/",
			"http://golang.org/cmd/",
		},
	},
	"http://golang.org/pkg/": &fakeResult{
		"Packages",
		[]string{
			"http://golang.org/",
			"http://golang.org/cmd/",
			"http://golang.org/pkg/fmt/",
			"http://golang.org/pkg/os/",
		},
	},
	"http://golang.org/pkg/fmt/": &fakeResult{
		"Package fmt",
		[]string{
			"http://golang.org/",
			"http://golang.org/pkg/",
		},
	},
	"http://golang.org/pkg/os/": &fakeResult{
		"Package os",
		[]string{
			"http://golang.org/",
			"http://golang.org/pkg/",
		},
	},
}
```