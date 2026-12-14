---
created: 2026-12-14
type: knowledge
status: learning
tags:
  - function
  - 多返回值
  - defer
  - Error
---
# 一、Go 函数 Function

## 1. 什么是函数？
函数是一段具有特定功能、可以重复调用的代码。
例如，需要计算两个整数的和。
如果不使用函数：
```go
package main

import "fmt"

func main() {
    a := 10
    b := 20
    result := a + b

    fmt.Println(result)
}
```
如果其他地方也需要计算两个数的和，就需要重复编写代码。
这时候可以把计算过程封装成一个函数。
```go
package main

import "fmt"

func add(a int, b int) int {
    return a + b
}

func main() {
    result := add(10, 20)

    fmt.Println(result)
}
```
输出：
```
30
```
这样就完成了函数封装。
## 2. Go 函数的基本结构
Go 函数的基本语法：
```go
func 函数名(参数列表) 返回值类型 {
    // 函数体
    return 返回值
}
```
拆开来看：
```go
func add(a int, b int) int {
    return a + b
}
```

| 部分      | 含义       |
| ------- | -------- |
| func    | 定义函数的关键字 |
| add     | 函数名称     |
| a int   | 第一个参数    |
| b int   | 第二个参数    |
| 最后的 int | 返回值类型    |
| return  | 返回函数执行结果 |

## 3. 函数参数的简写
```go
func add(a int, b int) int {
    return a + b
}
```
由于 a 和 b 的类型都是 int，可以简写为：
```go
func add(a, b int) int {
    return a + b
}
```
两种写法完全等价。
如果参数类型不同，则需要分别声明：
```go
func calculate(a int, b float64) float64 {
    return float64(a) + b
}
```
这里需要注意 Go 不支持 int 和 float64 直接进行运算，因此进行了显式类型转换。
## 4. 函数没有返回值
Go 函数可以没有返回值。
```go
func sayHello() {
    fmt.Println("Hello Go!")
}
```
调用：
```go
func main() {
    sayHello()
}
```
输出：
```
Hello Go!
```
注意：Go 中没有必要为无返回值的函数显式声明 `void`。
对比 C++：
```
void sayHello() {
    cout << "Hello Go!";
}
```
Go 直接省略返回值类型即可。
## 5. 函数参数传递
Go 函数的参数传递采用==值传递==。这意味着：函数接收到的是==实参值的副本==。
```go
package main

import "fmt"

func change(x int) {
    x = 100
}

func main() {
    a := 10

    change(a)

    fmt.Println(a)
}
```
输出：
```
10
```
为什么不是 100？
因为：
```
change(a)
```
相当于把 a 的值复制给函数参数 x。
内存逻辑可以理解为：
```
main 函数：

a = 10
   |
   | 传递值的副本
   v
change 函数：

x = 10

x = 100
```
修改的是 x 的副本，不是 a。
如果希望修改原变量怎么办？**使用指针**。
```go
package main

import "fmt"

func change(x *int) {
    *x = 100
}

func main() {
    a := 10

    change(&a)

    fmt.Println(a)
}
```
输出：
```
100
```
这里：
```
&a
```
表示获取变量 a 的地址。
```
*x = 100
```
表示通过指针修改对应地址中的值。
**重要结论：Go 只有值传递。传递指针时，复制的也是指针的值，但多个指针可以指向同一块内存。**
# 二、Go 多返回值
在 C++ 中，一个函数通常只有一个直接返回值。如果想返回多个结果，通常需要使用结构体、引用参数、指针参数等方式。
Go 则原生支持多返回值。
## 1. 什么是多返回值？
希望一个函数同时返回两个整数的和与差。
```go
package main

import "fmt"

func calculate(a, b int) (int, int) {
    sum := a + b
    diff := a - b

    return sum, diff
}

func main() {
    sum, diff := calculate(20, 10)

    fmt.Println("和：", sum)
    fmt.Println("差：", diff)
}
```
输出：
```
和：30
差：10
```
重点观察：
```go
func calculate(a, b int) (int, int)
```
这里的：
```go
(int, int)
```
表示函数有两个返回值。
```go
return sum, diff
```
依次返回两个结果。
```
sum, diff := calculate(20, 10)
```
分别接收两个返回值。
## 2. 多返回值可以返回不同类型
```go
func getUserInfo() (string, int, bool) {
    return "张三", 22, true
}
```
调用：
```go
name, age, isStudent := getUserInfo()

fmt.Println(name)
fmt.Println(age)
fmt.Println(isStudent)
```
输出：
```
张三
22
true
```
三个返回值的类型分别是：
- string
- int
- bool
## 3. 使用空白标识符忽略返回值
有时候，我们不需要所有返回值。
```go
func calculate(a, b int) (int, int) {
    return a + b, a - b
}
```
只想要计算结果中的和。可以这样写：
```go
sum, _ := calculate(20, 10)

fmt.Println(sum)
```
这里：
```
_
```
叫作空白标识符。作用是忽略不需要的返回值。
注意：Go 不允许声明了变量却不使用，因此 `_` 在 Go 中非常常见。
## 4. 命名返回值
Go 还支持一种特殊写法：命名返回值。
```go
func calculate(a, b int) (sum int, diff int) {
    sum = a + b
    diff = a - b

    return
}
```
这里：
```go
(sum int, diff int)
```
表示给返回值起了名字。函数内部可以直接使用 sum 和 diff。
最后：
```
return
```
不需要再显式写出返回值。这种方式叫作裸返回（Naked Return）。

实际项目中：**如果函数比较复杂，建议显式写出 return 的返回值，提高代码可读性。**
# 三、Go 的 defer 机制
## 1. defer 是什么？
`defer` 是 Go 中用于==延迟执行函数调用==的关键字。
特点：**被 defer 修饰的函数不会立即执行，而是在外围函数即将返回时执行。**
```go
package main

import "fmt"

func main() {

    fmt.Println("开始")

    defer fmt.Println("defer执行")

    fmt.Println("结束")
}
```
输出：
```
开始
结束
defer执行
```
因为：
```go
defer fmt.Println("defer执行")
```
虽然写在第二行，但它不会立即执行。而是等 main 函数即将结束时才执行。
执行顺序：
```
进入 main
   |
   v
打印：开始
   |
   v
注册 defer
   |
   v
打印：结束
   |
   v
执行 defer
   |
   v
main 函数返回
```
## 2. defer 的执行顺序：LIFO
```go
package main

import "fmt"

func main() {

    defer fmt.Println(1)
    defer fmt.Println(2)
    defer fmt.Println(3)

    fmt.Println("main")
}
```
输出：
```
main
3
2
1
```
为什么？因为 defer 会按照后进先出的顺序执行。
执行过程：
```
注册 defer 1
    |
注册 defer 2
    |
注册 defer 3
    |
main 函数执行完毕
    |
    v
执行 defer 3
    |
执行 defer 2
    |
执行 defer 1
```
可以理解为一个栈结构。
```
       栈顶
        |
    +-------+
    | defer3|
    +-------+
    | defer2|
    +-------+
    | defer1|
    +-------+
```
## 3. defer 的参数计算时机
```go
package main

import "fmt"

func main() {

    x := 10

    defer fmt.Println(x)

    x = 20

    fmt.Println(x)
}
```
输出：
```
20
10
```
为什么？因为：
```go
defer fmt.Println(x)
```
中的参数 x 在执行 defer 语句时就已经求值了。当时 x 等于 10。所以最终输出 10。
这说明：**defer 延迟的是函数调用，而不是函数参数的求值。**
如果想让 defer 执行时再读取 x，可以使用匿名函数：
```go
func main() {

    x := 10

    defer func() {
        fmt.Println(x)
    }()

    x = 20
}
```
输出：
```
20
```
因为匿名函数在真正执行时才读取 x。
## 4. defer应用场景：资源释放
假设打开一个文件：
```go
file, err := os.Open("test.txt")
```
使用完文件后，需要关闭它。如果忘记关闭文件，可能导致资源没有及时释放。
```go
file, err := os.Open("test.txt")

if err != nil {
    fmt.Println(err)
    return
}

// 读取文件

file.Close()
```
如果中途执行 return，可能忘记关闭文件。
使用 defer：
```go
file, err := os.Open("test.txt")

if err != nil {
    fmt.Println(err)
    return
}

defer file.Close()

// 读取文件
```
这样就可以确保函数返回前执行 Close。
实际项目中经常看到：
```go
defer file.Close()
defer rows.Close()
defer response.Body.Close()
defer mu.Unlock()
```
分别用于关闭文件、数据库查询结果、HTTP 响应体以及释放互斥锁。

注意：`defer` 并不能保证任何情况下都执行。例如程序调用 `os.Exit()` 直接退出时，已注册的 defer 不会执行。
## 5. defer 与函数返回值
```go
package main

import "fmt"

func test() int {

    x := 10

    defer func() {
        x++
    }()

    return x
}

func main() {
    fmt.Println(test())
}
```
输出：
```
10
```
为什么不是 11？

因为普通返回值函数可以粗略理解为：
1. 计算 return 表达式。
2. 将结果保存到返回值中。
3. 执行 defer。
4. 返回之前保存的结果。
这里返回值已经保存为 10。defer 修改的是局部变量 x，而不是已经保存的返回值。
但是，如果使用命名返回值：
```go
func test() (x int) {

    x = 10

    defer func() {
        x++
    }()

    return
}
```
输出：
```
11
```
因为命名返回值 x 就是实际的返回变量，defer 修改了它。
# 四、Go 错误处理 error
## 1. 什么是 error？
程序运行过程中可能发生各种错误。例如：
- 打开文件失败。
- 数据库连接失败。
- 网络连接失败。
- 用户输入格式错误。
- 请求参数不合法。
- 文件不存在。
我们需要一种机制来表示这些错误。Go 使用 `error` 接口表示错误。
```go
type error interface {
    Error() string
}
```
这意味着：只要一个类型实现了：
```go
Error() string
```
方法，就可以满足 error 接口。
## 2. error 的基本使用
```go
package main

import (
    "errors"
    "fmt"
)

func divide(a, b float64) (float64, error) {

    if b == 0 {
        return 0, errors.New("除数不能为0")
    }

    return a / b, nil
}

func main() {

    result, err := divide(10, 0)

    if err != nil {
        fmt.Println("计算失败：", err)
        return
    }

    fmt.Println("计算结果：", result)
}
```
输出：
```
计算失败：除数不能为0
```
### ① errors.New()
```go
errors.New("除数不能为0")
```
作用是创建一个错误对象。它返回一个 error 类型的值。
### ② nil
```
return a / b, nil
```
这里的 nil 表示没有错误。
Go 中通常约定：
- `err == nil`：操作成功。
- `err != nil`：发生错误。
### ③ 错误判断
```go
if err != nil {
    fmt.Println("计算失败：", err)
    return
}
```
这是 Go 中非常经典的错误处理方式。
```go
result, err := someFunction()

if err != nil {
    return err
}
```
这也是 Go 与 Java 异常处理机制不同的地方。Go 通常通过返回 error 显式处理可预期的错误，而不是依赖 try-catch。
## 3. Go 为什么不使用 try-catch？
```C++
try {
    // 执行操作
} catch(Exception e) {
    // 处理错误
}
```
Go 的设计思想更倾向于：**让错误成为普通的返回值，由调用者明确决定如何处理。**
```go
file, err := os.Open("test.txt")

if err != nil {
    fmt.Println("文件打开失败：", err)
    return
}
```
这种写法有几个优点：
1. 错误处理位置明确。
2. 函数调用者可以决定如何处理错误。
3. 不需要通过异常机制进行隐式控制流跳转。
4. 错误传播路径比较清晰。
当然，Go 并不是完全没有异常式机制，它还有 panic 和 recover。
## 4. 自定义错误
除了：
```go
errors.New()
```
还可以使用：
```go
fmt.Errorf()
```
创建带格式化信息的错误。
```go
package main

import (
    "fmt"
)

func checkAge(age int) error {

    if age < 18 {
        return fmt.Errorf("年龄不合法：当前年龄为 %d", age)
    }

    return nil
}

func main() {

    err := checkAge(16)

    if err != nil {
        fmt.Println(err)
        return
    }

    fmt.Println("年龄验证通过")
}
```
输出：
```
年龄不合法：当前年龄为 16
```
这里：
```go
fmt.Errorf()
```
和：
```go
errors.New()
```
都可以创建错误。
区别：

| 方法         | 特点        |
| ---------- | --------- |
| errors.New | 创建固定错误信息  |
| fmt.Errorf | 支持格式化错误信息 |
## 5. 错误包装：%w
假设有一个底层函数：
```go
func queryUser() error {
    return errors.New("数据库查询失败")
}
```
上层函数调用：
```go
func getUser() error {

    err := queryUser()

    if err != nil {
        return fmt.Errorf("获取用户信息失败：%w", err)
    }

    return nil
}
```
这里：
```go
%w
```
表示包装原始错误。
为什么要包装？因为不仅希望保留底层错误，还希望增加当前业务场景的信息。
最终错误信息类似：
```
获取用户信息失败：数据库查询失败
```
这样排查问题就更加方便。
## 6. errors.Is 和 errors.As
Go 提供了两个非常重要的错误判断工具。
### errors.Is
用于判断错误链中是否包含某个特定错误。
```go
package main

import (
    "errors"
    "fmt"
)

var ErrNotFound = errors.New("用户不存在")

func findUser() error {
    return fmt.Errorf("查询用户失败：%w", ErrNotFound)
}

func main() {

    err := findUser()

    if errors.Is(err, ErrNotFound) {
        fmt.Println("检测到用户不存在")
    }
}
```
输出：
```
检测到用户不存在
```
这里即使错误被包装了，`errors.Is` 仍然可以识别原始错误。
### errors.As
用于判断错误链中==是否包含某种指定类型的错误==，并提取对应错误值。
```go
package main

import (
    "errors"
    "fmt"
)

type MyError struct {
    Code    int
    Message string
}

func (e *MyError) Error() string {
    return e.Message
}

func main() {

    originalErr := &MyError{
        Code:    404,
        Message: "用户不存在",
    }

    err := error(originalErr)

    var target *MyError

    if errors.As(err, &target) {
        fmt.Println("错误代码：", target.Code)
        fmt.Println("错误信息：", target.Message)
    }
}
```
输出：
```
错误代码：404
错误信息：用户不存在
```
两者区别：

|方法|作用|
|---|---|
|errors.Is|判断是否为某个特定错误|
|errors.As|判断并提取某种错误类型|
# 五、panic 和 recover
## 1. panic
panic 表示程序发生严重异常，进入 panic 流程。
```go
package main

import "fmt"

func main() {

    fmt.Println("开始")

    panic("程序发生严重错误")

    fmt.Println("结束")
}
```
输出：
```
开始
panic: 程序发生严重错误
```
panic 之后，正常执行流程会被中断。
注意：panic 发生时，==当前 goroutine 中已经注册的 defer 仍会执行==。
## 2. recover
recover 用于从当前 goroutine 的 panic 中恢复。
```go
package main

import "fmt"

func main() {

    defer func() {

        if err := recover(); err != nil {
            fmt.Println("捕获异常：", err)
        }

    }()

    fmt.Println("开始")

    panic("发生严重错误")

    fmt.Println("结束")
}
```
输出：
```
开始
捕获异常：发生严重错误
```
程序没有因为这个 panic 而直接终止。
注意：recover 必须在 defer 调用的函数中直接执行，才能捕获当前goroutine 的 panic。
## 3. error 和 panic 的区别

|对比|error|panic|
|---|---|---|
|性质|普通错误值|异常控制流程|
|处理方式|if err != nil|defer + recover|
|是否中断正常流程|不会自动中断|会|
|适用场景|可预期的业务错误|严重异常、程序无法正常继续的情况|
|使用频率|非常高|相对少|

用户输入错误：
```go
if age < 18 {
    return errors.New("年龄不符合要求")
}
```
这种情况使用 error。
而程序遇到不应该发生的严重状态，才考虑 panic。**不要把 panic 当成普通的错误处理工具。**

# 六、综合实验
## 1. 项目需求

| 功能    | 具体要求              |
| ----- | ----------------- |
| 用户注册  | 输入用户名和年龄          |
| 用户名验证 | 用户名不能为空           |
| 年龄验证  | 年龄必须大于等于 18       |
| 重复检查  | 用户名不能重复           |
| 错误返回  | 使用 error 返回错误信息   |
| 执行记录  | 使用 defer 输出函数结束信息 |
## 2. 编写代码
```go
package main

import (
    "errors"
    "fmt"
)

// 用户结构体
type User struct {
    Username string
    Age      int
}

// 用户注册
func register(username string, age int) (User, error) {

    defer fmt.Println("用户注册函数执行结束")

    // 验证用户名
    if username == "" {
        return User{}, errors.New("用户名不能为空")
    }

    // 验证年龄
    if age < 18 {
        return User{}, errors.New("年龄必须大于等于18岁")
    }

    // 创建用户
    user := User{
        Username: username,
        Age:      age,
    }

    return user, nil
}

func main() {

    // 注册用户
    user, err := register("Tom", 22)

    // 错误处理
    if err != nil {
        fmt.Println("注册失败：", err)
        return
    }

    fmt.Println("注册成功！")
    fmt.Println("用户名：", user.Username)
    fmt.Println("年龄：", user.Age)
}
```
![](assets/Go函数、多返回值、defer与error.png)

几个重要知识点：
**第一：多返回值**
```go
func register(username string, age int) (User, error)
```
同时返回用户对象和错误。

**第二：error**
```go
return User{}, errors.New("用户名不能为空")
```
第一个返回值是 User 的零值，第二个返回值是错误。

**第三：nil**
```go
return user, nil
```
表示注册成功，没有发生错误。

**第四：defer**
```go
defer fmt.Println("用户注册函数执行结束")
```
无论函数从哪个 return 返回，都会在返回前执行 defer。