# Go 语言实战教程（Go By Example 风格）

面向有其他语言基础的开发者，用一个个可直接运行的完整程序熟悉 Go 的语法和语言特性。
每个例子都是独立的 `main` 程序，复制到 `main.go` 后 `go run main.go` 即可执行；输出均为实际运行结果。

**环境**：go1.27.4 linux/amd64，`GOPROXY=https://goproxy.cn,direct`。涉及第三方包时先 `go mod init 模块名`，再 `go get 包名`。

文中所有示例均已在本机实际编译运行，文中的输出是真实运行结果（少数并发示例标注"可能不同"）。

## 目录

**基础**
1. Hello World
2. 变量与常量
3. 基本类型与类型转换
4. 字符串操作
5. 条件与循环
6. 数组与切片
7. map
8. 函数与闭包
9. 指针与值语义
10. 结构体与方法

**抽象**
11. 接口、类型断言与 type switch
12. 错误处理
13. defer / panic / recover
14. 包与模块
15. 泛型

**并发**
16. goroutine 与 WaitGroup
17. channel
18. select
19. 互斥锁与原子操作
20. context

**标准库与工程**
21. 流水线与工作池
22. 时间处理
23. JSON 编解码
24. 文件与目录
25. 正则表达式
26. HTTP 客户端与服务端
27. 命令行参数与环境变量
28. 排序与 slices / maps 工具包
29. 测试：单元测试、表驱动、基准、竞态检测
30. 迭代器与 range over func
31. 常见陷阱清单

---

## 1. Hello World

```go
package main

import "fmt"

func main() {
	fmt.Println("hello, world")
}
```

```text
hello, world
```

要点：

- 可执行程序必须声明 `package main` 并提供 `func main()`。
- `fmt.Println` 自动在每个参数间加空格、末尾加换行；需要精确控制格式用 `fmt.Printf`。
- 变量或 import 声明了却不用是**编译错误**，不是警告——这是 Go 最典型的"不惯着你"的地方。

## 2. 变量与常量

```go
package main

import "fmt"

const Pi = 3.14159

// iota 从 0 开始，每个常量隐式重复上一行的表达式
const (
	StatusOK = iota + 1
	StatusNotFound
	StatusError
)

var global = "package-level"

func main() {
	var a int = 1
	var b = 2.5  // 类型由右值推断
	c := "short" // 短变量声明，只能在函数内使用
	var d, e int = 3, 4
	var f int // 未赋值即"零值"，不是 undefined
	fmt.Println(a, b, c, d, e, f)

	fmt.Println(Pi, StatusOK, StatusNotFound, StatusError)
	fmt.Println(global)

	const maxRetry = 3 // 常量必须有编译期可确定的值
	_ = maxRetry

	var (
		x int
		s string
		p *int
	)
	fmt.Printf("%d %q %v\n", x, s, p)
}
```

```text
1 2.5 short 3 4 0
3.14159 1 2 3
package-level
0 "" <nil>
```

要点：

- `var` 声明，`:=` 短声明；`:=` 只能在函数体内，且左侧至少要有一个**新变量**。
- 零值规则：数值 `0`、字符串 `""`、布尔 `false`、指针/接口/map/slice/chan/函数 `nil`。Go 没有"未初始化"状态。
- 常量分无类型常量（`Pi`、`maxRetry`，可按上下文转换）和有类型常量，`iota` 常用于枚举。
- `_` 是空白标识符，用来丢弃不用的值。

## 3. 基本类型与类型转换

```go
package main

import (
	"fmt"
	"math"
	"unicode/utf8"
)

func main() {
	var i int = 42
	var f float64 = float64(i) // Go 没有隐式数值转换，必须显式转
	big := 300
	var u uint8 = uint8(big) // 运行时转换溢出按低位截断：300 % 256
	fmt.Println(i, f, u)
	fmt.Printf("%T %T %T\n", i, f, u)

	// 字符串是只读的字节序列，len 返回字节数而不是字符数
	s := "héllo"
	fmt.Println(len(s), utf8.RuneCountInString(s))
	for idx, r := range s {
		fmt.Printf("%d:%c ", idx, r)
	}
	fmt.Println()

	// rune 是 int32，表示一个 Unicode 码点；byte 是 uint8
	fmt.Println(int('A'), string(rune(65)))

	var zero int
	var isOK bool
	fmt.Println(zero, isOK, math.MaxInt8)
}
```

```text
42 42 44
int float64 uint8
6 5
0:h 1:é 3:l 4:l 5:o
65 A
0 false 127
```

要点：

- `int` 在 64 位平台是 64 位；需要确定宽度时用 `int32`/`int64`/`uint8` 等。
- 数值转换不检查溢出：`uint8(300)` 静默变成 44，编译器不报错。
- 遍历字符串用 `for range` 得到 rune（字符）和**字节偏移**（所以上面 `é` 之后直接从 1 跳到 3）。
- 字符串切片 `s[i:j]` 按字节切，切在多字节字符中间会产生非法 UTF-8，后续要小心。

## 4. 字符串操作

```go
package main

import (
	"fmt"
	"strings"
)

func main() {
	s := "Go by example"
	fmt.Println(strings.Contains(s, "by"), strings.HasPrefix(s, "Go"), strings.HasSuffix(s, "ple"))
	fmt.Println(strings.ToUpper(s), "|", strings.ToLower(s))

	fmt.Println(strings.Index(s, "example"), strings.Count(s, "e"))
	fmt.Println(strings.Split("a,b,c", ","))
	fmt.Println(strings.Join([]string{"x", "y", "z"}, "-"))
	fmt.Println(strings.ReplaceAll(s, "example", "Example"))
	fmt.Println(strings.TrimSpace("  hi  "), strings.Repeat("ab", 3))
	fmt.Println(strings.Fields("  a   b  c "))

	// Cut 一次拿到分隔符左右两部分
	k, v, found := strings.Cut("key=value", "=")
	fmt.Println(k, v, found)

	// 大量拼接用 Builder，避免 O(n²) 的字符串拷贝
	var sb strings.Builder
	for i := 0; i < 3; i++ {
		fmt.Fprintf(&sb, "%d,", i)
	}
	fmt.Println(strings.TrimSuffix(sb.String(), ","))

	fmt.Println(strings.EqualFold("Go", "GO")) // 忽略大小写比较
}
```

```text
true true true
GO BY EXAMPLE | go by example
6 2
[a b c]
x-y-z
Go by Example
hi ababab
[a b c]
key value true
0,1,2
true
```

要点：

- `strings` 的函数都是**返回新字符串**，原字符串不变（字符串本身不可变）。
- 反复 `s += x` 在循环里是 O(n²)，用 `strings.Builder`；已知片段数量时还可以 `strings.Join`。
- `strings.Cut` / `strings.CutPrefix` 比 `Split` + 取下标更安全，不用判长度。
- 比较：`==` 区分大小写，`EqualFold` 不区分。

## 5. 条件与循环

```go
package main

import "fmt"

func main() {
	// if 可以带一个初始化语句，作用域限于该 if/else
	if x := 10; x > 5 {
		fmt.Println("x > 5")
	} else {
		fmt.Println("x <= 5")
	}

	sum := 0
	for i := 1; i <= 5; i++ {
		sum += i
	}
	fmt.Println("sum:", sum)

	n := 0
	for n < 3 { // 只有条件的 while 式循环
		n++
	}
	fmt.Println("n:", n)

	for { // 无限循环
		n++
		if n == 5 {
			break
		}
	}
	fmt.Println("n:", n)

	for i := 0; i < 5; i++ {
		if i%2 == 0 {
			continue
		}
		fmt.Print(i, " ")
	}
	fmt.Println()

	// switch 默认自动 break，不需要写 break
	switch d := 3; d {
	case 1:
		fmt.Println("one")
	case 2, 3:
		fmt.Println("two or three")
	default:
		fmt.Println("other")
	}

	// 无表达式的 switch 等价于 if/else if 链
	switch {
	case n > 10:
		fmt.Println("big")
	case n > 3:
		fmt.Println("medium")
	}

	// 需要"贯穿"到下一个 case 时才用 fallthrough
	x := 2
	switch x {
	case 1:
		fmt.Println("1")
		fallthrough
	case 2:
		fmt.Println("2")
		fallthrough
	case 3:
		fmt.Println("3")
	}

	// 标签 + continue/break 可以跳多层
outer:
	for i := 0; i < 3; i++ {
		for j := 0; j < 3; j++ {
			if j == 2 {
				continue outer
			}
			fmt.Printf("(%d,%d) ", i, j)
		}
	}
	fmt.Println()
}
```

```text
x > 5
sum: 15
n: 3
n: 5
1 3
two or three
medium
2
3
(0,0) (0,1) (1,0) (1,1) (2,0) (2,1)
```

要点：

- Go 只有 `for` 一种循环关键字：`for init; cond; post`、`for cond`、`for {}`、`for range`。
- `switch` 不需要 `break`，也不会穿透；要穿透明确写 `fallthrough`。
- `if` / `switch` 可以带初始化语句，把临时变量限制在分支作用域内，减少变量泄漏。
- 标签（`outer:`）配合 `continue`/`break` 处理嵌套循环，比 flag 变量清晰。

## 6. 数组与切片

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	var a [3]int // 数组：长度是类型的一部分，值语义
	b := [3]int{1, 2, 3}
	c := [...]string{"x", "y"} // 长度由编译器推断
	fmt.Println(a, b, c, len(b))

	s := []int{1, 2, 3, 4, 5}
	fmt.Println(s[1:3], s[:2], s[3:], len(s), cap(s))

	s = append(s, 6, 7)
	fmt.Println(s, len(s), cap(s))

	t := make([]int, 2, 5) // len=2, cap=5，后 3 个位置已分配但不可见
	fmt.Println(t, len(t), cap(t))

	var grow []int // nil 切片可以直接 append
	for i := 0; i < 4; i++ {
		grow = append(grow, i)
		fmt.Printf("len=%d cap=%d %v\n", len(grow), cap(grow), grow)
	}

	m := []int{1, 2, 3}
	n := m // 切片是"数组的视图"，赋值只拷贝 header，共享底层数组
	n[0] = 99
	fmt.Println(m, n)

	d := []int{3, 1, 2}
	slices.Sort(d)
	fmt.Println(d, slices.Contains(d, 2), slices.Index(d, 3))

	e := slices.Clone(d) // 需要独立副本时显式克隆
	e[0] = 0
	fmt.Println(d, e)
	fmt.Println(slices.Equal([]int{1, 2}, []int{1, 2}))

	grid := [][]int{{1, 2}, {3}}
	fmt.Println(grid)
}
```

```text
[0 0 0] [1 2 3] [x y] 3
[2 3] [1 2] [4 5] 5 5
[1 2 3 4 5 6 7] 7 10
[0 0] 2 5
len=1 cap=1 [0]
len=2 cap=2 [0 1]
len=3 cap=4 [0 1 2]
len=4 cap=4 [0 1 2 3]
[99 2 3] [99 2 3]
[1 2 3] true 2
[1 2 3] [0 2 3]
true
[[1 2] [3]]
```

要点：

- **数组**长度固定、值语义，赋值/传参会整体拷贝；实际开发中几乎只用**切片**。
- 切片 = 指向底层数组的指针 + len + cap。赋值、传参只拷贝 header（24 字节），底层数组共享。
- `append` 在 cap 不够时会分配新数组并拷贝，此时新切片和旧切片不再共享——这是"偶尔改一个值没影响到另一个"的根源。
- `s[i:j]` 左闭右开，且 `j` 可以超过 len 只受 cap 限制（`s[:cap(s)]`）。
- `slices` 包（Go 1.21+）提供 Sort/Contains/Index/Clone/Equal/Delete/Insert 等，优先用它而不是手写循环。

## 7. map

```go
package main

import (
	"fmt"
	"maps"
	"slices"
)

func main() {
	m := map[string]int{"a": 1, "b": 2}
	m["c"] = 3
	fmt.Println(m["a"], len(m))

	delete(m, "b")
	v, ok := m["b"] // comma-ok：区分"键不存在"和"值为零值"
	fmt.Println(v, ok)
	fmt.Println(m["missing"])

	// 遍历顺序是随机的；需要稳定顺序就先排序键
	keys := slices.Sorted(maps.Keys(m))
	fmt.Println(keys)

	var nilMap map[string]int
	fmt.Println(nilMap == nil, nilMap["x"], len(nilMap))
	// nilMap["x"] = 1 // panic: assignment to entry in nil map，读 nil map 是安全的

	counts := map[string][]int{}
	counts["a"] = append(counts["a"], 1)
	counts["a"] = append(counts["a"], 2)
	fmt.Println(counts)

	m2 := maps.Clone(m)
	m2["a"] = 100
	fmt.Println(m["a"], m2["a"], maps.Equal(m, m2))
}
```

```text
1 3
0 false
0
[a c]
true 0 0
map[a:[1 2]]
1 100 false
```

要点：

- 读不存在的键返回零值，所以判断"是否存在"必须用 `v, ok := m[k]`。
- `delete` 删除不存在的键是安全的，不 panic。
- **map 不是并发安全的**：多 goroutine 读写要么加锁，要么用 `sync.Map`。同时读写会被运行时检测并直接抛 `concurrent map read and map write`。
- nil map 可以读、可以 `len`，但写入会 panic；要写先 `make`。
- map 的迭代顺序每次不同，别依赖它；也不要对 map 做"取第 n 个"这种操作。

## 8. 函数与闭包

```go
package main

import "fmt"

func add(a, b int) int { return a + b }

// 多返回值，Go 里最常见的错误处理形态
func divmod(a, b int) (int, int) { return a / b, a % b }

// 命名返回值：函数内可直接赋值，裸 return 会返回它们
func square(a int) (sq int) {
	sq = a * a
	return
}

// 可变参数：nums 实际是 []int
func sum(nums ...int) int {
	total := 0
	for _, n := range nums {
		total += n
	}
	return total
}

// 函数是一等公民，可以作为参数和返回值
func apply(f func(int) int, v int) int { return f(v) }

// 闭包捕获的是变量本身，每次调用 counter 都得到独立的一份
func counter() func() int {
	c := 0
	return func() int {
		c++
		return c
	}
}

func main() {
	fmt.Println(add(2, 3))

	q, r := divmod(17, 5)
	fmt.Println(q, r)

	fmt.Println(square(4))
	fmt.Println(sum(), sum(1, 2, 3))

	add5 := func(x int) int { return x + 5 }
	fmt.Println(apply(add5, 10))

	c1, c2 := counter(), counter()
	fmt.Println(c1(), c1(), c2())

	// Go 1.22+ 循环变量每轮独立，闭包捕获到的 i 是各自的值
	var fs []func() int
	for i := 0; i < 3; i++ {
		fs = append(fs, func() int { return i })
	}
	for _, f := range fs {
		fmt.Print(f(), " ")
	}
	fmt.Println()
}
```

```text
5
3 2
16
0 6
15
1 2 1
0 1 2
```

要点：

- 参数和返回值类型写法是"名字在前、类型在后"，相同类型可合并：`func f(a, b int)`。
- 多返回值是 Go 错误处理的基础：`v, err := f()`。
- 可变参数必须放最后；把切片传进去要写 `sum(xs...)`。
- 闭包捕获的是变量的引用；Go 1.22 之前循环变量共享导致经典的 goroutine 全部打印最后一个值，1.22+ 已改为每轮独立变量。
- 函数不能重载，也不支持默认参数；需要可选参数时用配置结构体或函数选项（functional options）。

## 9. 指针与值语义

```go
package main

import "fmt"

type Point struct{ X, Y int }

// 值接收者：操作的是副本，不影响调用者
func (p Point) MoveByCopy(dx, dy int) { p.X += dx; p.Y += dy }

// 指针接收者：修改原始对象
func (p *Point) MoveBy(dx, dy int) { p.X += dx; p.Y += dy }

func setZero(p *int) { *p = 0 }

// 返回局部变量的地址是安全的，Go 会自动把它分配到堆上
func newInt(v int) *int { return &v }

func main() {
	x := 10
	p := &x
	*p = 20
	fmt.Println(x)

	setZero(&x)
	fmt.Println(x)

	q := newInt(7)
	fmt.Println(*q) // 不打印地址，避免输出不可复现

	pt := Point{1, 2}
	pt.MoveByCopy(1, 1)
	fmt.Println(pt)
	pt.MoveBy(1, 1) // 取址、解引用由编译器自动完成
	fmt.Println(pt)

	pp := &pt
	fmt.Println(pp.X, (*pp).Y)

	// 值语义：结构体入参是拷贝
	modify := func(v Point) { v.X = 999 }
	modify(pt)
	fmt.Println(pt)
}
```

```text
20
0
7
{1 2}
{2 3}
2 3
{2 3}
```

要点：

- Go 只有值传递；指针让"修改调用者数据"成为可能。切片、map、channel、函数本身是"描述符"，传的是描述符的拷贝但指向同一份数据。
- 方法接收者：需要修改状态或结构体较大时用 `*T`；否则用 `T`。同一类型的接收者风格要统一。
- 没有指针运算，也没有 `->`，`p.X` 自动解引用。
- 不要为了"性能"滥用指针：值类型通常更快，因为无需逃逸分析、缓存友好；接口实现时还要注意 `T` 和 `*T` 的方法集不同。

## 10. 结构体与方法

```go
package main

import "fmt"

type Base struct{ ID int }

func (b Base) Describe() string { return fmt.Sprintf("Base#%d", b.ID) }

// 嵌入 Base：字段和方法会被"提升"，但本质是组合而非继承
type User struct {
	Name string
	Age  int
	Base
	Tags []string
}

type Money struct {
	Amount   int
	Currency string
}

// 实现 fmt.Stringer 后，Println 会自动调用它
func (m Money) String() string { return fmt.Sprintf("%d%s", m.Amount, m.Currency) }

func main() {
	u := User{Name: "Alice", Age: 30, Base: Base{ID: 1}, Tags: []string{"go"}}
	fmt.Println(u.Describe(), u.ID)
	fmt.Printf("%+v\n", u)

	u2 := u // 结构体拷贝：Name 独立，Tags 仍共享底层数组
	u2.Name = "Bob"
	u2.Tags[0] = "changed"
	fmt.Println(u.Name, u2.Name, u.Tags, u2.Tags)

	var zero User
	fmt.Printf("%+v\n", zero)

	m := Money{Amount: 1000, Currency: "CNY"}
	fmt.Println(m)

	p := struct{ X, Y int }{1, 2} // 匿名结构体，常用于临时结构
	fmt.Println(p)
}
```

```text
Base#1 1
{Name:Alice Age:30 Base:{ID:1} Tags:[go]}
Alice Bob [changed] [changed]
{Name: Age:0 Base:{ID:0} Tags:[]}
1000CNY
{1 2}
```

要点：

- 字段名首字母大写才可被其他包访问（导出），小写是包内私有。
- 嵌入（embedding）提升字段和方法，但不会多态：`User` 不是 `Base` 的子类型，和 Java 继承思路不同。
- 结构体是值类型，赋值/传参整体拷贝；含 slice/map/指针字段时这些字段是浅拷贝。
- 实现 `String()` 方法可以让 `fmt` 包自动使用自定义字符串形式，调试时非常有用。
- 构造复杂对象时习惯写 `NewUser(...) *User` 而不是暴露字段，方便校验和后续扩展。
## 11. 接口、类型断言与 type switch

```go
package main

import (
	"fmt"
	"math"
)

// 接口只声明行为，不需要显式 implements
type Shape interface {
	Area() float64
	Name() string
}

type Circle struct{ R float64 }

func (c Circle) Area() float64 { return math.Pi * c.R * c.R }
func (c Circle) Name() string  { return "circle" }

type Rect struct{ W, H float64 }

func (r Rect) Area() float64 { return r.W * r.H }
func (r Rect) Name() string  { return "rect" }

func describe(s Shape) string { return fmt.Sprintf("%s area=%.2f", s.Name(), s.Area()) }

func main() {
	shapes := []Shape{Circle{1}, Rect{2, 3}}
	for _, s := range shapes {
		fmt.Println(describe(s))
	}

	// 类型断言：单返回值形式在类型不对时 panic，所以用 comma-ok
	var s Shape = Rect{1, 1}
	r, ok := s.(Rect)
	fmt.Println(r.W, ok)
	_, ok = s.(Circle)
	fmt.Println(ok)

	// type switch：按动态类型分支
	switch v := s.(type) {
	case Circle:
		fmt.Println("circle", v.R)
	case Rect:
		fmt.Println("rect", v.W, v.H)
	}

	// 空接口任何值都满足，等价于 any（Go 1.18+ 的别名）
	var anything any = 42
	switch v := anything.(type) {
	case int:
		fmt.Println("int", v)
	case string:
		fmt.Println("string", v)
	default:
		fmt.Println("unknown")
	}

	var nilShape Shape
	fmt.Println(nilShape == nil)

	// 坑：nil 指针装进接口后，接口本身不是 nil
	var rp *Rect
	var s2 Shape = rp
	fmt.Println(s2 == nil, s2)
}
```

```text
circle area=3.14
rect area=6.00
1 true
false
rect 1 1
int 42
true
false <nil>
```

要点：

- 接口是**隐式实现**的：只要方法集匹配就自动满足，包之间不用互相 import。
- 断言 `v := s.(T)` 在失败时 panic；`v, ok := s.(T)` 返回零值和 `false`。
- **接口 nil 陷阱**：把一个值为 nil 的指针赋给接口，接口的 (type, value) 二元组不是 (nil, nil)，所以 `s == nil` 为 false。返回接口类型时如果可能为空，要显式 `return nil`。
- 小接口更好用：`io.Reader`、`io.Writer`、`fmt.Stringer`、`error` 都只有一两个方法，容易组合。

## 12. 错误处理

```go
package main

import (
	"errors"
	"fmt"
	"os"
)

// 自定义错误类型：能携带结构化上下文
type NotFoundError struct{ Key string }

func (e *NotFoundError) Error() string { return "not found: " + e.Key }

// 哨兵错误：供调用方用 errors.Is 判断
var ErrPermission = errors.New("permission denied")

func find(key string) (string, error) {
	switch key {
	case "missing":
		return "", &NotFoundError{Key: key}
	case "secret":
		// %w 包装错误，保留完整错误链
		return "", fmt.Errorf("read %q: %w", key, ErrPermission)
	}
	return "value-of-" + key, nil
}

func main() {
	v, err := find("ok")
	fmt.Println(v, err)

	_, err = find("missing")
	fmt.Println(err)

	// errors.As：沿错误链找指定类型的错误
	var nf *NotFoundError
	fmt.Println(errors.As(err, &nf), nf.Key)

	_, err = find("secret")
	fmt.Println(err)
	// errors.Is：判断链上是否存在目标（哨兵）错误
	fmt.Println(errors.Is(err, ErrPermission))

	_, err = os.ReadFile("/no/such/file")
	fmt.Println(os.IsNotExist(err))

	// 手工解包一层
	fmt.Println(errors.Unwrap(err) != nil)
}
```

```text
value-of-ok <nil>
not found: missing
true missing
read "secret": permission denied
true
true
true
```

要点：

- 错误是值不是异常：`if err != nil { return err }` 显式处理，没有 try/catch。
- `errors.Is` 比较"是不是某个错误"，`errors.As` 提取"是不是某个类型的错误"，两者都会自动沿 `%w` 包装链查找。
- 包装用 `fmt.Errorf("上下文: %w", err)`；用 `%v` 会丢失链，`errors.Is/As` 就失效了。
- 不要用字符串比较判断错误类型（`err.Error() == "..."`），脆弱且无法应对包装。
- 只处理一次、只记录一次：底层返回错误时用 `%w` 往上传递，由最高层决定打印还是转换。

## 13. defer / panic / recover

```go
package main

import "fmt"

// 命名返回值 + defer + recover：把 panic 转成普通错误
func safeDiv(a, b int) (res int, err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered: %v", r)
		}
	}()
	return a / b, nil
}

func main() {
	// defer 后进先出（LIFO）
	defer fmt.Println("1st deferred (runs last)")
	defer fmt.Println("2nd deferred")
	fmt.Println("body")

	// defer 在所属函数返回时执行，常用于释放资源
	func() {
		defer fmt.Println("cleanup in inner func")
		fmt.Println("inside inner func")
	}()

	fmt.Println(safeDiv(10, 2))
	fmt.Println(safeDiv(1, 0))

	// 顶层 recover：避免 nil map 写入直接崩掉进程
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("recovered:", r)
		}
	}()
	var m map[string]int
	m["x"] = 1
	fmt.Println("not reached")
}
```

```text
body
inside inner func
cleanup in inner func
5 <nil>
0 recovered: runtime error: integer divide by zero
recovered: assignment to entry in nil map
2nd deferred
1st deferred (runs last)
```

要点：

- `defer` 的参数在**注册时**求值，函数体在返回时执行：`defer f(x)` 捕获的是当时的 `x`。
- 多个 defer 逆序执行；常用来 `defer f.Close()`、`defer mu.Unlock()`、`defer cancel()`。
- panic 会逐层展开调用栈，沿途每个函数的 defer 都会执行；`recover()` 只能在同一 goroutine 的 defer 中生效。
- **panic 不是错误处理机制**：只在程序无法继续（不可恢复的编程错误）时用；库代码应返回 error 而不是 panic。
- 在 defer 里 recover 时要重新设置命名返回值，否则调用方拿到的是零值。

## 14. 包与模块

这一节是关于项目结构的，不属于"单文件可跑"示例，直接给结构和命令。

```text
feed/
├── go.mod                  module example.com/feed
├── main.go                 package main，程序入口
├── internal/
│   └── store/
│       └── store.go        package store，只能被本模块内引用
└── pkg/
    └── greet/
        └── greet.go        package greet，可被外部模块引用
```

`go.mod` 由 `go mod init example.com/feed` 生成，`require` 由 `go mod tidy` 自动维护：

```text
module example.com/feed

go 1.27

require github.com/google/uuid v1.6.0
```

包内可见性由**首字母大小写**决定，没有 public/private 关键字：

```go
package greet

// Greet 导出，包外可以调用
func Greet(name string) string { return "hello, " + name }

// helper 未导出，只有同一个包内能用
func helper() {}
```

常用命令：

```bash
go mod init example.com/feed   # 初始化模块
go mod tidy                    # 增删依赖，补全 go.sum
go get github.com/google/uuid  # 添加依赖（已配置 goproxy.cn）
go build ./...                 # 编译全部包
go run .                       # 编译并运行当前包
go vet ./...                   # 静态检查
gofmt -l .                     # 列出未格式化的文件；gofmt -w . 自动格式化
go list -m all                 # 查看依赖树
```

要点：

- `internal/` 下的包只能被**同一模块**导入，是强制性的访问控制；`pkg/` 只是社区习惯，没有特殊语义。
- 一个目录 = 一个包；目录里的 `.go` 文件必须声明同一个包名（`_test.go` 可以是 `包名_test`）。
- 导入路径末尾是包名，但包名和目录名可以不同（不推荐）；用别名 `import str "strings"` 解决冲突。
- 同一个文件里 `init()` 会按依赖顺序自动执行，但别依赖它做复杂初始化——显式构造函数更可控。

## 15. 泛型

```go
package main

import "fmt"

// 类型约束：~ 表示"底层类型是 int 的所有类型"
type Number interface {
	~int | ~int64 | ~float64
}

func Sum[T Number](xs []T) T {
	var total T
	for _, x := range xs {
		total += x
	}
	return total
}

// 两个类型参数
func Map[T, R any](xs []T, f func(T) R) []R {
	out := make([]R, 0, len(xs))
	for _, x := range xs {
		out = append(out, f(x))
	}
	return out
}

// comparable 约束允许 == 比较，可作 map 键
func Contains[T comparable](xs []T, target T) bool {
	for _, x := range xs {
		if x == target {
			return true
		}
	}
	return false
}

// 泛型类型
type Stack[T any] struct{ items []T }

func (s *Stack[T]) Push(v T) { s.items = append(s.items, v) }

func (s *Stack[T]) Pop() (T, bool) {
	var zero T // 泛型里没有 nil，只能用零值
	if len(s.items) == 0 {
		return zero, false
	}
	v := s.items[len(s.items)-1]
	s.items = s.items[:len(s.items)-1]
	return v, true
}

type MyInt int

func main() {
	fmt.Println(Sum([]int{1, 2, 3}), Sum([]float64{1.5, 2.5}))
	fmt.Println(Sum([]MyInt{1, 2})) // 底层类型 int，满足 ~int

	fmt.Println(Map([]int{1, 2, 3}, func(i int) string { return fmt.Sprint(i * 10) }))
	fmt.Println(Contains([]string{"a", "b"}, "b"), Contains([]string{"a"}, "z"))

	var s Stack[int]
	s.Push(1)
	s.Push(2)
	for {
		v, ok := s.Pop()
		if !ok {
			break
		}
		fmt.Print(v, " ")
	}
	fmt.Println()

	// 内置泛型函数
	fmt.Println(min(3, 5), max(3, 5), min("a", "b"))
}
```

```text
6 4
3
[10 20 30]
true false
2 1
3 5 a
```

要点：

- 泛型方法可以省略类型参数，编译器通常能推断出来：`Sum([]int{1,2})` 不必写 `Sum[int]`。
- 约束用接口表达：`any` 任意类型，`comparable` 可比较，`~T` 表示底层类型为 T 的命名类型也接受。
- 常用约束放在 `cmp`（`cmp.Ordered`）和 `slices`/`maps` 包附近，标准库已有 `slices.Sort`、`maps.Keys` 等泛型工具。
- 不要什么都泛型化：确实需要"同一逻辑适配多种类型"时才用，否则接口或具体类型更易读。

## 16. goroutine 与 WaitGroup

```go
package main

import (
	"fmt"
	"sync"
	"time"
)

func worker(id int, wg *sync.WaitGroup) {
	defer wg.Done()
	// 用不同耗时保证输出顺序可预期
	time.Sleep(time.Duration(id) * 20 * time.Millisecond)
	fmt.Printf("worker %d done\n", id)
}

func main() {
	var wg sync.WaitGroup
	for i := 1; i <= 3; i++ {
		wg.Add(1)
		go worker(i, &wg) // 参数按值传递，i 是拷贝
	}
	wg.Wait()
	fmt.Println("all workers finished")

	// 用 channel 等待单个 goroutine
	done := make(chan struct{})
	go func() {
		fmt.Println("goroutine running")
		close(done)
	}()
	<-done
	fmt.Println("main continues")

	// 主 goroutine 返回时程序立即退出，不会等待其他 goroutine
	fmt.Println("main exit")
}
```

```text
worker 1 done
worker 2 done
worker 3 done
all workers finished
goroutine running
main continues
main exit
```

要点：

- `go f()` 启动的 goroutine 由运行时调度到 OS 线程上，初始栈只有几 KB，可以轻松开几十万个。
- `main` 返回 = 进程退出，未完成的 goroutine 会被直接杀掉，所以必须显式同步（`WaitGroup`、channel 或 `context`）。
- `wg.Add(1)` 必须在 `go` 之前调用（或至少在 `Wait` 之前），否则可能有竞态。
- `sync.WaitGroup` 的值不能拷贝，跨 goroutine 传要用 `&wg`。
- 排查并发问题第一步：`go run -race .` / `go test -race ./...`，能报出数据竞态（本机需先装 gcc，见第 29 节）。

## 17. channel

```go
package main

import "fmt"

func main() {
	// 无缓冲通道：发送和接收必须同时就绪，天然同步
	ch := make(chan int)
	go func() {
		for i := 1; i <= 3; i++ {
			ch <- i
		}
		close(ch) // 由发送方关闭，表示"不会再有数据"
	}()
	for v := range ch { // range 会一直读到通道关闭
		fmt.Println("recv", v)
	}

	// 通道关闭后读操作立即返回：零值 + false
	v, ok := <-ch
	fmt.Println(v, ok)

	// 有缓冲通道：缓冲未满时发送不阻塞
	buf := make(chan string, 2)
	buf <- "a"
	buf <- "b"
	fmt.Println(len(buf), cap(buf))
	fmt.Println(<-buf, <-buf)
	fmt.Println(len(buf))

	close(buf)
	s, ok2 := <-buf
	fmt.Printf("%q %v\n", s, ok2)

	// 单向通道类型：约束函数只能发或只能收
	producer := func(out chan<- int) {
		defer close(out)
		out <- 42
	}
	consumer := func(in <-chan int) {
		for x := range in {
			fmt.Println("consumed", x)
		}
	}
	c := make(chan int)
	go producer(c)
	consumer(c)
}
```

```text
recv 1
recv 2
recv 3
0 false
2 2
a b
0
"" false
consumed 42
```

要点：

- **"不要通过共享内存来通信，而要通过通信来共享内存"**：channel 传递数据所有权，避免加锁。
- 只有发送方应该 `close`，重复 close 或向已关闭通道发送都会 panic；接收方永远不该 close。
- 从已关闭通道读是安全的（返回剩余数据，然后零值 + false），所以 `v, ok := <-ch` 能区分"关闭"和"发了个零值"。
- 无缓冲 channel 是同步点；有缓冲 channel 是队列，容量决定能积压多少。
- 参数用 `chan<- int`（只发）/ `<-chan int`（只收）表达意图，编译期防止误用。

## 18. select

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	// 多路复用：哪个通道先就绪就处理哪个
	c1 := make(chan string, 1)
	c2 := make(chan string, 1)
	go func() {
		time.Sleep(10 * time.Millisecond)
		c1 <- "one"
	}()
	go func() {
		time.Sleep(30 * time.Millisecond)
		c2 <- "two"
	}()
	for i := 0; i < 2; i++ {
		select {
		case m := <-c1:
			fmt.Println("recv from c1:", m)
		case m := <-c2:
			fmt.Println("recv from c2:", m)
		}
	}

	// 超时控制：等待结果最多 20ms
	slow := make(chan string)
	go func() {
		time.Sleep(100 * time.Millisecond)
		slow <- "result"
	}()
	select {
	case r := <-slow:
		fmt.Println("got", r)
	case <-time.After(20 * time.Millisecond):
		fmt.Println("timeout")
	}

	// default 让 select 变成非阻塞轮询
	ch := make(chan int, 1)
	select {
	case v := <-ch:
		fmt.Println("got", v)
	default:
		fmt.Println("nothing ready")
	}
	ch <- 7
	select {
	case v := <-ch:
		fmt.Println("got", v)
	default:
		fmt.Println("nothing ready")
	}

	// nil 通道上的 case 永远不就绪，只会走 default
	var nilCh chan int
	select {
	case v := <-nilCh:
		fmt.Println(v)
	default:
		fmt.Println("nil channel case is never ready")
	}
}
```

```text
recv from c1: one
recv from c2: two
timeout
nothing ready
got 7
nil channel case is never ready
```

要点：

- `select` 在多个 case 同时就绪时**随机**选一个，不存在优先级；需要优先级就嵌套 select。
- `time.After` 每次调用都会创建计时器，在热循环里会泄漏内存——循环内应改用 `time.NewTimer` + `Reset`。
- 用 `default` 实现非阻塞收发，常见于"尝试投递、满了就丢弃"的日志/指标场景。
- 对 nil channel 收发会永久阻塞；利用这一点可以"关闭"某个 case（比如把 channel 置 nil 让 select 忽略它）。
- 空的 `select {}` 会永久阻塞，可用于让 main 不退出（不推荐，优先用 WaitGroup/channel）。

## 19. 互斥锁与原子操作

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

type Counter struct {
	mu sync.Mutex
	n  int
}

func (c *Counter) Inc() {
	c.mu.Lock()
	defer c.mu.Unlock() // 即使中途 panic 也能解锁
	c.n++
}

func (c *Counter) Value() int {
	c.mu.Lock()
	defer c.mu.Unlock()
	return c.n
}

func main() {
	var wg sync.WaitGroup
	var c Counter
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			c.Inc()
		}()
	}
	wg.Wait()
	fmt.Println("mutex counter:", c.Value())

	// 单纯的计数用原子操作，比锁更轻
	var a int64
	for i := 0; i < 1000; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			atomic.AddInt64(&a, 1)
		}()
	}
	wg.Wait()
	fmt.Println("atomic counter:", atomic.LoadInt64(&a))

	// 原子类型（Go 1.19+）不用传地址，写法更安全
	var v atomic.Int64
	v.Add(10)
	v.Add(5)
	fmt.Println("atomic.Int64:", v.Load())

	// sync.Once 保证初始化只执行一次
	var once sync.Once
	for i := 0; i < 3; i++ {
		once.Do(func() { fmt.Println("init ran once") })
	}

	// RWMutex：多读少写，读锁可并发
	var rw sync.RWMutex
	read := func() int {
		rw.RLock()
		defer rw.RUnlock()
		return c.Value()
	}
	fmt.Println("rw read:", read())
}
```

```text
mutex counter: 1000
atomic counter: 1000
atomic.Int64: 15
init ran once
rw read: 1000
```

要点：

- 临界区要尽量短：锁内不要做 I/O、不要调用可能阻塞或重入的函数。
- `sync.Mutex` 不可重入：同一 goroutine 重复 Lock 会死锁；不要拷贝已使用的 Mutex（`go vet` 会报）。
- 能用 channel 表达的协作优先用 channel；单纯的计数器/标志位用 `atomic`；保护复合状态用 Mutex。
- `atomic.Int64` 等类型不可拷贝，结构体里用时要注意（新版 `go vet` 有 copylocks 检查）。
- `sync.RWMutex` 适合读远多于写的场景；写操作会阻塞所有读。

## 20. context

```go
package main

import (
	"context"
	"fmt"
	"sync"
	"time"
)

func worker(ctx context.Context, id int, wg *sync.WaitGroup) {
	defer wg.Done()
	for {
		select {
		case <-ctx.Done(): // 收到取消信号
			fmt.Printf("worker %d stopped: %v\n", id, ctx.Err())
			return
		default:
			time.Sleep(5 * time.Millisecond)
		}
	}
}

func main() {
	// WithCancel：手动取消，派生出的所有 goroutine 都会收到信号
	ctx, cancel := context.WithCancel(context.Background())
	var wg sync.WaitGroup
	for i := 1; i <= 2; i++ {
		wg.Add(1)
		go worker(ctx, i, &wg)
	}
	time.Sleep(20 * time.Millisecond)
	cancel()
	wg.Wait()
	fmt.Println("main done")

	// WithTimeout：到点自动取消，常用于给 RPC/IO 设上限
	ctx2, cancel2 := context.WithTimeout(context.Background(), 20*time.Millisecond)
	defer cancel2()
	select {
	case <-time.After(100 * time.Millisecond):
		fmt.Println("never")
	case <-ctx2.Done():
		fmt.Println("timeout err:", ctx2.Err())
	}

	// WithValue：只放请求级元数据（traceID、用户身份），不要放业务参数
	type ctxKey string
	ctx3 := context.WithValue(context.Background(), ctxKey("requestID"), "abc-123")
	fmt.Println(ctx3.Value(ctxKey("requestID")))
}
```

```text
worker 2 stopped: context canceled
worker 1 stopped: context canceled
main done
timeout err: context deadline exceeded
abc-123
```

（两个 worker 的停止顺序可能不同。）

要点：

- `context.Context` 作为函数的**第一个参数**传递，命名惯例是 `ctx`；不要塞进结构体字段。
- `cancel()` 一定要调用（通常 `defer cancel()`），否则计时器和 goroutine 会泄漏——即使操作已经成功。
- `ctx.Err()` 区分 `context.Canceled`（主动取消）和 `context.DeadlineExceeded`（超时）。
- `WithValue` 的 key 要用自定义类型，避免不同包之间字符串 key 冲突；不要用它传可选参数。
- HTTP 请求里 context 会随之传递，客户端断开时服务端能及时感知并释放资源。
## 21. 流水线与工作池

```go
package main

import (
	"fmt"
	"sync"
)

// 生成器：把数据源抽象成只读通道
func gen(nums ...int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for _, n := range nums {
			out <- n
		}
	}()
	return out
}

// 流水线的一级：消费上游，产出下游
func square(in <-chan int) <-chan int {
	out := make(chan int)
	go func() {
		defer close(out)
		for n := range in {
			out <- n * n
		}
	}()
	return out
}

func main() {
	// pipeline：gen -> square -> 求和
	total := 0
	for v := range square(gen(1, 2, 3, 4)) {
		total += v
	}
	fmt.Println("sum of squares:", total)

	// worker pool：固定 3 个 worker 消费 jobs，结果汇总到 results
	jobs := make(chan int, 10)
	results := make(chan int, 10)
	var wg sync.WaitGroup
	for w := 0; w < 3; w++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			for j := range jobs {
				results <- j * 10
			}
		}()
	}
	for i := 1; i <= 5; i++ {
		jobs <- i
	}
	close(jobs) // 关闭 jobs，worker 的 range 才会结束

	go func() {
		wg.Wait()
		close(results) // 所有 worker 结束后关闭结果通道
	}()

	sum := 0
	for r := range results {
		sum += r
	}
	fmt.Println("sum:", sum)
}
```

```text
sum of squares: 30
sum: 150
```

要点：

- 每级流水线都是"一个 goroutine + 一个输出通道"，用 `defer close(out)` 保证下游能结束。
- **关闭通道是发送方的责任**，且只关一次；接收方只负责 `range`，不要 close。
- 工作池的并发度由 worker 数量控制，而不是任务数量——这是限制数据库连接、下游 QPS 的标准手法。
- 结果通道由"等待所有 worker 结束后关闭"的 goroutine 统一 close，主 goroutine 负责 `range` 收集。
- 生产代码里还要处理"提前退出"：`context` 取消时要停止消费并向所有 goroutine 传播信号，否则会泄漏。

## 22. 时间处理

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	base := time.Date(2024, 5, 1, 12, 30, 0, 0, time.UTC)
	fmt.Println(base.Format("2006-01-02 15:04:05"))
	fmt.Println(base.Add(48 * time.Hour).Format(time.RFC3339))
	fmt.Println(base.Weekday(), base.Month())

	// 时间差用 Sub 得到 Duration，不涉及时区
	d := base.Sub(time.Date(2024, 4, 1, 12, 30, 0, 0, time.UTC))
	fmt.Println(d.Hours(), "hours =", d.Hours()/24, "days")

	// 解析：布局串必须写成参考时间 2006-01-02 15:04:05 的样式
	parsed, err := time.Parse("2006-01-02", "2024-03-15")
	fmt.Println(parsed.Format("Jan 2, 2006"), err)
	fmt.Println(parsed.Before(base), parsed.After(base))

	t1 := time.Date(2024, 1, 1, 0, 0, 0, 0, time.UTC)
	t2 := t1.Add(90 * time.Minute)
	fmt.Println(t2.Sub(t1), t2.Unix())

	dur := 2*time.Hour + 30*time.Minute
	fmt.Println(dur, dur.Minutes())

	// 固定时区转换（不依赖系统 tzdata）
	cst := time.FixedZone("CST", 8*3600)
	fmt.Println(base.In(cst).Format("2006-01-02 15:04 MST"))

	// 测量耗时
	start := time.Now()
	time.Sleep(10 * time.Millisecond)
	fmt.Println(time.Since(start) >= 10*time.Millisecond)
}
```

```text
2024-05-01 12:30:00
2024-05-03T12:30:00Z
Wednesday May
720 hours = 30 days
Mar 15, 2024 <nil>
true false
1h30m0s 1704072600
2h30m0s 150
2024-05-01 20:30 CST
true
```

要点：

- 日期格式不是 `YYYY-MM-DD`，而是用"参考时间" `Mon Jan 2 15:04:05 MST 2006` 的元素拼出布局串，这是 Go 最容易被吐槽的设计。
- `time.Time` 内部带时区信息；比较和相减是绝对时间。存数据库/传 JSON 建议统一 UTC。
- `Duration` 是 `int64` 纳秒，`time.Second`、`time.Millisecond` 直接参与算术。
- `time.Now().Unix()` 秒级、`UnixMilli()` 毫秒级；`time.Local` 依赖系统时区，容器里常是 UTC，注意显式指定。
- 定时用 `time.Ticker`（周期）和 `time.Timer`（一次），用完 `Stop()` 避免泄漏。

## 23. JSON 编解码

```go
package main

import (
	"encoding/json"
	"fmt"
	"strings"
)

type Address struct {
	City string `json:"city"`
}

type User struct {
	Name    string   `json:"name"`
	Age     int      `json:"age"`
	Email   string   `json:"email,omitempty"` // 空值时不输出
	Tags    []string `json:"tags,omitempty"`
	Address Address  `json:"address"`
	secret  string   // 未导出字段不会被序列化
}

func main() {
	u := User{Name: "Alice", Age: 30, Tags: []string{"go"}, Address: Address{City: "Shanghai"}, secret: "x"}

	b, err := json.Marshal(u)
	fmt.Println(string(b), err)

	pretty, _ := json.MarshalIndent(u, "", "  ")
	fmt.Println(string(pretty))

	// 反序列化：未知字段默认忽略
	var back User
	json.Unmarshal(b, &back)
	fmt.Printf("%+v\n", back)

	// 解到 map[string]any：数字统一是 float64
	var m map[string]any
	json.Unmarshal([]byte(`{"a":1,"b":[true,null],"c":{"d":"e"}}`), &m)
	fmt.Println(m["a"], m["b"], m["c"])

	// 非法 JSON 会返回错误
	var x int
	err = json.Unmarshal([]byte("not-json"), &x)
	fmt.Println(err != nil)

	// 流式解码：一个连接里连续多个 JSON 对象
	dec := json.NewDecoder(strings.NewReader(`{"name":"Bob"} {"name":"Cara"}`))
	for {
		var p struct {
			Name string `json:"name"`
		}
		if err := dec.Decode(&p); err != nil {
			break
		}
		fmt.Println(p.Name)
	}
}
```

```text
{"name":"Alice","age":30,"tags":["go"],"address":{"city":"Shanghai"}} <nil>
{
  "name": "Alice",
  "age": 30,
  "tags": [
    "go"
  ],
  "address": {
    "city": "Shanghai"
  }
}
{Name:Alice Age:30 Email: Tags:[go] Address:{City:Shanghai} secret:}
1 [true <nil>] map[d:e]
true
Bob
Cara
```

要点：

- 只有**导出字段**会被序列化，`secret` 不会被输出，反序列化后也是零值。
- tag 选项：`omitempty`（零值省略）、`string`（数字转字符串，只对 string 字段… 实际用于数字/布尔字段）、`-`（完全忽略）。
- `json.Marshal` 的 map key 会按字母序输出，结构体按字段声明顺序；不要依赖格式化差异做断言。
- `encoding/json` 对未知字段宽容；要严格模式用 `dec.DisallowUnknownFields()`。
- 大文件用 `json.Decoder` 流式处理，避免一次性读入；性能敏感场景可考虑 `encoding/json/v2`（实验）或第三方库。
- 数字精度：JSON 数字解析到 `any` 会变成 float64，大整数会失真，需要时用 `json.Number`。

## 24. 文件与目录

```go
package main

import (
	"bufio"
	"fmt"
	"os"
	"path/filepath"
)

func main() {
	dir, err := os.MkdirTemp("", "gofile-*")
	if err != nil {
		panic(err)
	}
	defer os.RemoveAll(dir) // 退出时清理临时目录

	path := filepath.Join(dir, "hello.txt")
	if err := os.WriteFile(path, []byte("line one\nline two\n"), 0o644); err != nil {
		panic(err)
	}

	data, err := os.ReadFile(path)
	if err != nil {
		panic(err)
	}
	fmt.Print(string(data))

	// 追加内容
	f, err := os.OpenFile(path, os.O_APPEND|os.O_WRONLY, 0o644)
	if err != nil {
		panic(err)
	}
	if _, err := f.WriteString("line three\n"); err != nil {
		panic(err)
	}
	f.Close()

	// 按行扫描，适合大文件
	f, err = os.Open(path)
	if err != nil {
		panic(err)
	}
	sc := bufio.NewScanner(f)
	n := 0
	for sc.Scan() {
		n++
		fmt.Printf("%d: %s\n", n, sc.Text())
	}
	if err := sc.Err(); err != nil {
		panic(err)
	}
	f.Close()

	info, err := os.Stat(path)
	if err != nil {
		panic(err)
	}
	fmt.Println(info.Size(), info.IsDir())
	fmt.Println(filepath.Base(path), filepath.Ext(path), filepath.Dir(path) != "")

	// 目录操作
	sub := filepath.Join(dir, "sub")
	if err := os.Mkdir(sub, 0o755); err != nil {
		panic(err)
	}
	if err := os.WriteFile(filepath.Join(sub, "a.go"), []byte("x"), 0o644); err != nil {
		panic(err)
	}
	entries, err := os.ReadDir(dir)
	if err != nil {
		panic(err)
	}
	for _, e := range entries {
		fmt.Println(e.Name(), e.IsDir())
	}

	// 删除后判断"文件不存在"
	if err := os.Remove(path); err != nil {
		panic(err)
	}
	_, err = os.Stat(path)
	fmt.Println(os.IsNotExist(err))
}
```

```text
line one
line two
1: line one
2: line two
3: line three
29 false
hello.txt .txt true
hello.txt false
sub true
true
```

要点：

- 小文件读用 `os.ReadFile`，写用 `os.WriteFile`（内部会处理 open/close），比自己 `os.Open` + `defer f.Close()` 短。
- 大文件用 `bufio.Scanner` 按行读；单行超过 64KB 默认会报 `token too long`，需要 `sc.Buffer` 调大。
- 路径拼接一律用 `filepath.Join`，不要写 `dir + "/" + name`（Windows 上会炸）。要跨平台处理用户输入的路径用 `filepath.Clean`/`filepath.Abs`。
- 权限位 `0o644`/`0o755` 是八进制字面量（Go 1.13+ 推荐写法，等价于老的 `0644`）。
- 写文件失败后磁盘满等错误，要在 `Close` 时再检查一次：`if err := f.Close(); err != nil`。

## 25. 正则表达式

```go
package main

import (
	"fmt"
	"regexp"
)

func main() {
	// MustCompile 在正则非法时 panic；来自配置/用户的动态正则用 Compile
	re := regexp.MustCompile(`(\w+)@(\w+)\.com`)
	fmt.Println(re.MatchString("bob@example.com"))
	fmt.Println(re.FindString("contact: alice@site.com"))
	fmt.Println(re.FindStringSubmatch("bob@example.com"))
	fmt.Println(re.FindAllString("a@x.com b@y.com", -1))
	fmt.Println(re.ReplaceAllString("bob@example.com", "$1 at $2"))

	digits := regexp.MustCompile(`\d+`)
	fmt.Println(digits.ReplaceAllStringFunc("a1b22c333", func(s string) string {
		return "[" + s + "]"
	}))

	// 命名分组
	dateRe := regexp.MustCompile(`(?P<year>\d{4})-(?P<month>\d{2})`)
	m := dateRe.FindStringSubmatch("2024-05")
	fmt.Println(m[1], m[2], dateRe.SubexpNames()[1:])

	// 正则元字符转义
	fmt.Println(regexp.QuoteMeta("1+1=2"))
}
```

```text
true
alice@site.com
[bob@example.com bob example]
[a@x.com b@y.com]
bob at example
a[1]b[22]c[333]
2024 05 [year month]
1\+1=2
```

要点：

- Go 的 `regexp` 是 RE2 语法：**不支持**反向引用 `\1` 和环视 `(?=...)`。需要这些特性只能用 PCRE 第三方库。
- 预编译正则放到包级变量（`var re = regexp.MustCompile(...)`），不要在循环里反复编译。
- `FindStringSubmatch` 返回 `[整体, 分组1, 分组2...]`，下标 0 是整个匹配。
- `ReplaceAllString` 里 `$1` 引用分组；字面量 `$` 要写 `$$`。
- 解析日志、URL 等结构化格式，优先用标准库专用解析器（`net/url`、`encoding/json`、`text/template`），正则只做兜底。

## 26. HTTP 客户端与服务端

```go
package main

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
	"net/http/httptest"
	"strings"
	"time"
)

func main() {
	mux := http.NewServeMux()

	// Go 1.22+ 支持"方法 + 路径参数"的注册方式
	mux.HandleFunc("GET /hello/{name}", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintf(w, "hello, %s\n", r.PathValue("name"))
	})
	mux.HandleFunc("POST /echo", func(w http.ResponseWriter, r *http.Request) {
		body, err := io.ReadAll(r.Body)
		if err != nil {
			http.Error(w, err.Error(), http.StatusBadRequest)
			return
		}
		w.Header().Set("Content-Type", "application/json")
		json.NewEncoder(w).Encode(map[string]string{"echo": string(body)})
	})

	// httptest 启动真实 HTTP 服务，端口随机，测试结束自动关闭
	srv := httptest.NewServer(mux)
	defer srv.Close()

	resp, err := http.Get(srv.URL + "/hello/gopher")
	if err != nil {
		panic(err)
	}
	body, _ := io.ReadAll(resp.Body)
	resp.Body.Close()
	fmt.Println(resp.Status)
	fmt.Print(string(body))

	resp2, err := http.Post(srv.URL+"/echo", "text/plain", strings.NewReader("ping"))
	if err != nil {
		panic(err)
	}
	defer resp2.Body.Close()
	b2, _ := io.ReadAll(resp2.Body)
	fmt.Print(string(b2))

	// 生产代码一定要设超时：默认 http.Client 没有超时
	client := &http.Client{Timeout: 2 * time.Second}
	resp3, err := client.Get(srv.URL + "/hello/timeout")
	if err != nil {
		panic(err)
	}
	defer resp3.Body.Close()
	fmt.Println(resp3.Status)
}
```

```text
200 OK
hello, gopher
{"echo":"ping"}
200 OK
```

要点：

- `net/http` 一个包同时提供客户端和服务端；`http.ServeMux` 是标准库路由器，Go 1.22 起支持 `GET /users/{id}` 这类模式。
- **必须关闭响应体**：`defer resp.Body.Close()`，且要把 body 读干净（或读完丢弃），否则连接无法复用。
- 默认 `http.Client` 没有超时，生产环境必须显式设置 `Timeout`，否则可能永久挂起。
- 服务端 `w.WriteHeader` 后再写 body 就不能改状态码；错误响应统一用 `http.Error`。
- 用 `httptest.NewServer` 做集成测试，不占固定端口、不污染环境；更细粒度的 handler 测试可以直接 `httptest.NewRecorder`。

## 27. 命令行参数与环境变量

```go
package main

import (
	"flag"
	"fmt"
	"os"
)

func main() {
	// 定义参数：名称、默认值、说明
	name := flag.String("name", "world", "who to greet")
	n := flag.Int("n", 1, "repeat count")
	verbose := flag.Bool("v", false, "verbose output")

	flag.Parse() // 解析 os.Args[1:]

	for i := 0; i < *n; i++ {
		fmt.Println("hello,", *name)
	}
	if *verbose {
		// flag.Args() 是解析完选项后的位置参数
		fmt.Println("verbose on, remaining args:", flag.Args())
	}
	if flag.NArg() > 0 {
		fmt.Println("first positional:", flag.Arg(0))
	}

	// 环境变量
	os.Setenv("APP_ENV", "dev")
	fmt.Println("APP_ENV =", os.Getenv("APP_ENV"))
	v, ok := os.LookupEnv("APP_ENV")
	fmt.Println(v, ok)
	_, ok = os.LookupEnv("NOT_SET_XYZ")
	fmt.Println(ok)
}
```

```text
hello, gopher
hello, gopher
verbose on, remaining args: [extra]
first positional: extra
APP_ENV = dev
dev true
false
```

要点：

- `flag.String/Int/Bool` 返回的是指针，读取要解引用 `*name`；`flag.Parse()` 只能调用一次。
- 子命令用 `flag.NewFlagSet`，或者直接用成熟库（cobra、urfave/cli）。
- `os.Getenv` 无法区分"未设置"和"设为空字符串"，需要区分时用 `os.LookupEnv`。
- 习惯用 `os.Args[0]` 拿程序名，`flag.Usage` 自定义帮助信息；布尔参数写成 `-v`（`-v=true` 也行）。
- 命令行参数适合显式配置，环境变量适合部署环境差异（如 `DATABASE_URL`），敏感信息优先走环境变量或密钥管理。

## 28. 排序与 slices / maps 工具包

```go
package main

import (
	"cmp"
	"fmt"
	"maps"
	"slices"
	"sort"
)

type Item struct {
	Name  string
	Price int
}

func main() {
	ints := []int{5, 2, 4, 1, 3}
	slices.Sort(ints) // 原地排序，O(n log n)
	fmt.Println(ints)

	strs := []string{"pear", "apple", "fig"}
	slices.Sort(strs)
	fmt.Println(strs)

	// 结构体按字段排序：比较函数返回负数/0/正数
	items := []Item{{"b", 2}, {"a", 3}, {"c", 1}}
	slices.SortFunc(items, func(a, b Item) int { return cmp.Compare(a.Price, b.Price) })
	fmt.Println(items)

	// 降序：交换比较参数
	slices.SortFunc(items, func(a, b Item) int { return cmp.Compare(b.Price, a.Price) })
	fmt.Println(items)

	pos, found := slices.BinarySearch(ints, 3)
	fmt.Println(slices.IsSorted(ints), pos, found)
	fmt.Println(slices.Max(ints), slices.Min(ints))

	// 老写法，遇到旧代码时会看到
	nums := []int{3, 1, 2}
	sort.Slice(nums, func(i, j int) bool { return nums[i] > nums[j] })
	fmt.Println(nums)

	// 常用工具函数
	fmt.Println(slices.Compact([]int{1, 1, 2, 3, 3, 3})) // 去除相邻重复
	fmt.Println(slices.Insert([]int{1, 3}, 1, 2))        // 在下标 1 处插入
	fmt.Println(slices.Delete([]int{1, 2, 3, 4}, 1, 3))  // 删除 [1,3)

	rev := []int{1, 2, 3}
	slices.Reverse(rev) // 原地反转，无返回值
	fmt.Println(rev)

	// map 的键值集合是"迭代器"，可直接喂给 slices.Sorted
	m := map[string]int{"b": 2, "a": 1}
	fmt.Println(slices.Sorted(maps.Keys(m)))
	fmt.Println(slices.Sorted(maps.Values(m)))
}
```

```text
[1 2 3 4 5]
[apple fig pear]
[{c 1} {b 2} {a 3}]
[{a 3} {b 2} {c 1}]
true 2 true
5 1
[3 2 1]
[1 2 3]
[1 2 3]
[1 4]
[3 2 1]
[a b]
[1 2]
```

要点：

- Go 1.21 起优先用 `slices`/`maps` 泛型函数，比 `sort.Slice` 的反射实现快且类型安全。
- `slices.Sort` 不稳定；需要稳定排序用 `slices.SortStableFunc`。
- `sort.Slice` 的比较函数 `less(i, j)` 语义和 `slices.SortFunc` 的 `cmp(a,b)` 不同，别混用。
- `slices.BinarySearch` 返回 `(位置, 是否找到)`，输入必须已排序。
- `maps.Keys`/`maps.Values`/`maps.All` 返回 `iter.Seq`，可以 `range` 也可以交给 `slices.Sorted` 收集。

## 29. 测试：单元测试、表驱动、基准、竞态检测

这一节需要 `_test.go` 文件，下面是 `calc/add.go` 和 `calc/add_test.go`：

```go
// calc/add.go
package calc

func Add(a, b int) int { return a + b }
```

```go
// calc/add_test.go
package calc

import "testing"

func TestAdd(t *testing.T) {
	cases := []struct {
		name string
		a, b int
		want int
	}{
		{"positive", 2, 3, 5},
		{"negative", -2, 3, 1},
		{"zero", 0, 0, 0},
	}
	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			if got := Add(c.a, c.b); got != c.want {
				t.Errorf("Add(%d, %d) = %d, want %d", c.a, c.b, got, c.want)
			}
		})
	}
}

func BenchmarkAdd(b *testing.B) {
	for i := 0; i < b.N; i++ {
		Add(1, 2)
	}
}
```

常用命令：

```bash
go test ./...                 # 跑全部测试
go test -v ./calc             # 详细输出，含子测试
go test -run TestAdd -v ./calc
go test -bench=. -benchmem ./calc   # 基准测试，含内存分配
go test -race ./...           # 数据竞态检测（并发代码必跑）
go test -cover ./...          # 覆盖率
go test -coverprofile=cover.out ./... && go tool cover -html=cover.out
```

`go test -v ./calc` 的实际输出：

```text
=== RUN   TestAdd
=== RUN   TestAdd/positive
=== RUN   TestAdd/negative
=== RUN   TestAdd/zero
--- PASS: TestAdd (0.00s)
    --- PASS: TestAdd/positive (0.00s)
    --- PASS: TestAdd/negative (0.00s)
    --- PASS: TestAdd/zero (0.00s)
PASS
ok  	example.com/demo/calc	0.002s
```

`go test -bench=. -benchmem ./calc` 的实际输出（数值因机器而异）：

```text
goos: linux
goarch: amd64
pkg: example.com/demo/calc
cpu: 11th Gen Intel(R) Core(TM) i7-11800H @ 2.30GHz
BenchmarkAdd-16    	1000000000	         0.2219 ns/op	       0 B/op	       0 allocs/op
PASS
ok  	example.com/demo/calc	0.253s
```

`go test -cover ./calc` 在本机的实际结果：

```text
ok  	example.com/demo/calc	0.002s	coverage: 100.0% of statements
```

> **竞态检测的前提**：`-race` 需要 cgo 和 C 编译器，而本机当前 `CGO_ENABLED=0` 且没装 gcc，直接跑会报
> `go: -race requires cgo`（设置 `CGO_ENABLED=1` 后则报 `cgo: C compiler "gcc" not found`）。
> 要用竞态检测先装编译器：`sudo apt install -y gcc`，然后 `CGO_ENABLED=1 go test -race ./...`。

要点：

- 测试文件命名 `xxx_test.go`，函数必须是 `func TestXxx(t *testing.T)`；放在同一个包里能测未导出函数，需要黑盒测试就用 `package calc_test`。
- 表驱动测试是 Go 的惯例：用例集中成切片，`t.Run` 起子测试，失败时能定位到具体用例。
- 断言用标准库 `testing` 就够；要更丰富的断言可用 `testify`，但别为了断言引入过重依赖。
- 基准测试的 `b.N` 由框架自动调整；结果里的 `ns/op`、`allocs/op` 是核心指标。
- 并发代码必须跑 `-race`；CI 里建议 `go test -race ./...` 作为必过项（需要 C 编译器，见上方提示）。
- 测试也要写清晰：`t.Fatalf` 用于无法继续的错误，`t.Errorf` 用于记录后继续。

## 30. 迭代器与 range over func

```go
package main

import (
	"fmt"
	"iter"
	"maps"
	"slices"
)

// 返回 iter.Seq[int]，可以用 for range 消费
func Count(n int) iter.Seq[int] {
	return func(yield func(int) bool) {
		for i := 0; i < n; i++ {
			if !yield(i) {
				return // 消费方 break 时提前结束，不浪费计算
			}
		}
	}
}

// 惰性映射：不做中间切片的分配
func Double(seq iter.Seq[int]) iter.Seq[int] {
	return func(yield func(int) bool) {
		for v := range seq {
			if !yield(v * 2) {
				return
			}
		}
	}
}

func main() {
	for v := range Count(4) {
		fmt.Print(v, " ")
	}
	fmt.Println()

	for v := range Double(Count(4)) {
		fmt.Print(v, " ")
	}
	fmt.Println()

	// 只取前 3 个：break 会让生成器停止
	n := 0
	for v := range Count(100) {
		fmt.Print(v, " ")
		n++
		if n == 3 {
			break
		}
	}
	fmt.Println()

	// 标准库迭代器
	for v := range slices.Values([]string{"a", "b"}) {
		fmt.Print(v, " ")
	}
	fmt.Println()
	fmt.Println(slices.Collect(Double(Count(3))))
	fmt.Println(slices.Sorted(maps.Keys(map[string]int{"b": 2, "a": 1})))
}
```

```text
0 1 2 3
0 2 4 6
0 1 2
a b
[0 2 4]
[a b]
```

要点：

- Go 1.23 起支持 `range` 一个函数（`iter.Seq[V]` / `iter.Seq2[K,V]`），这是标准库新 API（`slices.Values`、`maps.Keys`、`strings.Lines`）的基础。
- `yield` 返回 `false` 表示消费方提前退出（`break`/`return`），生成器应立即停止，否则会泄漏 goroutine 或浪费 CPU。
- 迭代器是惰性的：可以链式组合（`Double(Count(n))`）而不分配中间切片。
- 自己写库时，优先返回 `iter.Seq` 而不是 `[]T`，让调用方选择是否 `slices.Collect`。
- 需要两个值（键值对）时用 `iter.Seq2[K, V]`。

## 31. 常见陷阱清单

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	// 1. nil map 写入会 panic（读是安全的）
	func() {
		defer func() { fmt.Println("1) nil map write panic:", recover() != nil) }()
		var m map[string]int
		m["k"] = 1
	}()

	// 2. 切片别名：子切片共享底层数组，改一个影响另一个
	base := []int{1, 2, 3, 4}
	sub := base[1:3]
	sub[0] = 99
	fmt.Println("2) aliasing:", base)

	// 3. append 在 cap 足够时也会写入共享数组
	a := make([]int, 2, 4)
	a[0], a[1] = 1, 2
	b := append(a, 3)
	b[0] = 100
	fmt.Println("3) append shares array:", a, b)

	// 4. range 拿到的是元素副本，改它不影响原切片
	nums := []int{1, 2, 3}
	for _, v := range nums {
		v = v * 10
	}
	fmt.Println("4) range copy:", nums)

	// 5. 字符串按字节切片可能切坏 UTF-8
	s := "héllo"
	fmt.Println("5) byte slice:", len(s[:2]), string(s[:2]) == "hé")

	// 6. 循环里的 defer 不会立即执行，资源可能堆积
	func() {
		for i := 0; i < 3; i++ {
			defer fmt.Println("6) deferred in loop:", i)
		}
	}()

	// 7. 闭包 + goroutine：Go 1.22+ 每轮变量独立，不再需要额外传参
	var wg sync.WaitGroup
	results := make([]int, 3)
	for i := 0; i < 3; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			results[i] = i * i
		}()
	}
	wg.Wait()
	fmt.Println("7) loop var per iteration:", results)

	// 8. 接口 nil 陷阱：nil 指针装进接口，接口不等于 nil
	var p *int
	var any interface{} = p
	fmt.Println("8) typed nil in interface:", any == nil, any)
}
```

```text
1) nil map write panic: true
2) aliasing: [1 99 3 4]
3) append shares array: [100 2] [100 2 3]
4) range copy: [1 2 3]
5) byte slice: 2 false
6) deferred in loop: 2
6) deferred in loop: 1
6) deferred in loop: 0
7) loop var per iteration: [0 1 4]
8) typed nil in interface: false <nil>
```

除上面代码演示的 8 个，再补充几个高频坑：

| 陷阱 | 表现 | 正确做法 |
|---|---|---|
| `defer` 在循环里 | 文件句柄/连接堆积到函数结束 | 把循环体包成函数，或显式 `Close()` |
| `defer f.Close()` 忽略错误 | 写入磁盘失败被静默吞掉 | 命名返回值 + defer 里检查 `Close` 错误 |
| goroutine 泄漏 | 通道无人接收，goroutine 永久阻塞 | 用 `context`/`done` 通道兜底退出 |
| 并发读写 map | `fatal error: concurrent map read and map write` | 加锁或用 `sync.Map` |
| 未设 HTTP 超时 | 请求永久挂起 | 显式 `http.Client{Timeout: ...}` |
| `time.After` 在循环里 | 计时器堆积内存上涨 | 用 `time.NewTimer` + `Reset` |
| 字符串 `+=` 拼接 | O(n²) 拷贝 | `strings.Builder` |
| 忽略 `err` | 失败被静默，问题难查 | 每个 `err` 都处理或显式 `_ =` 并注释原因 |
| 用 `nil` 切片判断空 | `len==0` 才准确，nil 和空切片都合法 | 判空用 `len(s) == 0` |
| 拷贝含 `Mutex` 的结构体 | 锁失效、竞态检测报错 | 用指针传递或 `go vet` 检查 |

---

## 学习路线建议

1. **先跑通**：把第 1–15 节逐个 `go run`，边改边看输出，重点体会零值、值语义、接口隐式实现。
2. **再并发**：第 16–21 节手写一遍，然后用 `-race` 跑；把"生产者-消费者"和"带超时的 RPC 调用"当成肌肉记忆。
3. **看标准库**：`errors`、`context`、`slices`、`net/http` 的文档过一遍，Go 的 API 设计风格会内化。
4. **写小项目**：一个 HTTP 服务 + `database/sql`（或 sqlite）+ 表驱动测试 + `go vet`/`-race` 的 CI，足以覆盖日常 90% 的 Go 工作。

推荐继续阅读：

- 官方 Effective Go：https://go.dev/doc/effective_go
- Go by Example：https://gobyexample.com/
- Go 语言规范（查语义细节最快）：https://go.dev/ref/spec
- Go 1.21/1.22/1.23 发布说明：了解 `slices`、循环变量语义、迭代器这些新特性的来龙去脉
