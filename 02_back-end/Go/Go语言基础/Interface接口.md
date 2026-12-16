---
created: 2026-12-14
type: knowledge
status: learning
tags:
  - Interface
  - any
  - 类型断言
  - 接口依赖
  - 依赖注入
---
# 一、为什么需要 Interface
## 1. 一个实际问题
假设正在开发一个支付系统，需要支持三种支付方式：
- 微信支付
- 支付宝支付
- 银行卡支付
如果不使用接口，可能会这样编写代码：
```go
package main

import "fmt"

type WeChatPay struct{}

func (w WeChatPay) Pay(amount float64) {
    fmt.Println("微信支付：", amount)
}

type AliPay struct{}

func (a AliPay) Pay(amount float64) {
    fmt.Println("支付宝支付：", amount)
}

type BankPay struct{}

func (b BankPay) Pay(amount float64) {
    fmt.Println("银行卡支付：", amount)
}

func main() {
    wechat := WeChatPay{}
    alipay := AliPay{}
    bank := BankPay{}

    wechat.Pay(100)
    alipay.Pay(200)
    bank.Pay(300)
}
```
这段代码本身没有问题。但是，如果我们想定义一个统一的支付处理函数：
```go
func checkout(支付对象, amount float64) {
    // 执行支付
}
```
这里的支付对象应该是什么类型？
如果定义为：
```go
func checkout(p WeChatPay, amount float64) {
    p.Pay(amount)
}
```
那么这个函数就只能处理微信支付，不能处理支付宝支付。
我们可以分别定义三个函数：
```go
func checkoutWeChat(p WeChatPay, amount float64) {}

func checkoutAliPay(p AliPay, amount float64) {}

func checkoutBank(p BankPay, amount float64) {}
```
但是随着支付方式不断增加，代码会越来越复杂。
问题：**我们关心的不是支付对象具体是什么类型，而是它是否具有支付能力。**
这就是接口要解决的问题。
## 2. Interface 的核心思想
接口（Interface）是一种==定义行为规范的类型==。
它描述一个对象需要具备哪些方法，而不关心这些方法具体如何实现。
```
                    支付接口
                  Payment
                     │
                Pay(amount)
                     │
       ┌─────────────┼─────────────┐
       │             │             │
       ▼             ▼             ▼
   WeChatPay       AliPay       BankPay
       │             │             │
   微信支付实现    支付宝实现    银行卡实现
```
不同类型具有相同的行为，就可以通过同一个接口进行统一管理。
这涉及三个重要的软件设计思想：

| 思想              | 含义               |
| --------------- | ---------------- |
| 抽象 Abstraction  | 提取不同对象的共同行为      |
| 多态 Polymorphism | 同一个接口可以对应不同的具体实现 |
| 解耦 Decoupling   | 业务逻辑不直接依赖具体实现    |
# 第二讲：Interface 的定义与使用
## 1. 接口的基本语法
```go
type 接口名 interface {
    方法名(参数列表) 返回值类型
}
```
例如，定义一个支付接口：
```go
type Payment interface {
    Pay(amount float64)
}
```

逐部分解释：

| 组成部分                  | 作用        |
| --------------------- | --------- |
| `type`                | 定义类型      |
| `Payment`             | 接口名称      |
| `interface`           | 接口关键字     |
| `Pay(amount float64)` | 接口要求实现的方法 |
Note：**接口==只声明方法签名==，不编写具体的方法体**。
下面这种写法是错误的：
```go
type Payment interface {
    Pay(amount float64) {
        fmt.Println(amount)
    }
}
```
接口规定需要做什么，具体类型决定怎么做。
## 2. 实现接口
```go
type WeChatPay struct{}

func (w WeChatPay) Pay(amount float64) {
    fmt.Println("微信支付：", amount)
}
```
由于 `WeChatPay` 实现了 `Payment` 接口要求的 `Pay()` 方法，因此 `WeChatPay` 就实现了 `Payment` 接口。
同样：
```go
type AliPay struct{}

func (a AliPay) Pay(amount float64) {
    fmt.Println("支付宝支付：", amount)
}
```
`AliPay` 也实现了 `Payment` 接口。
## 3. 使用接口变量
```go
package main

import "fmt"

// 定义接口
type Payment interface {
    Pay(amount float64)
}

// 微信支付
type WeChatPay struct{}

func (w WeChatPay) Pay(amount float64) {
    fmt.Println("微信支付：", amount)
}

// 支付宝支付
type AliPay struct{}

func (a AliPay) Pay(amount float64) {
    fmt.Println("支付宝支付：", amount)
}

func main() {
    // 声明接口变量
    var p Payment

    p = WeChatPay{}
    p.Pay(100)

    p = AliPay{}
    p.Pay(200)
}
```
输出：
```
微信支付：100
支付宝支付：200
```
重点观察：
```go
var p Payment
```
这里的 `p` 不是普通结构体变量，而是==接口类型的变量==。
它可以==保存任何实现了 `Payment` 接口的具体类型的值==。
```go
p = WeChatPay{}
```
此时 p 保存的是微信支付对象。
```go
p = AliPay{}
```
此时 p 保存的是支付宝支付对象。
虽然调用的都是：p.Pay()，但是执行的方法却不同。这就是**多态**。
## 4. 接口作为函数参数
这是接口在实际开发中最常见的使用方式之一。
```go
func checkout(p Payment, amount float64) {
    p.Pay(amount)
}
```
调用：
```go
func main() {
    checkout(WeChatPay{}, 100)
    checkout(AliPay{}, 200)
}
```
执行过程：
```
checkout(WeChatPay{}, 100)
              │
              ▼
       Payment 接口参数
              │
              ▼
         p.Pay(100)
              │
              ▼
       WeChatPay.Pay()
```
如果以后增加一种银行卡支付方式：
```go
type BankPay struct{}

func (b BankPay) Pay(amount float64) {
    fmt.Println("银行卡支付：", amount)
}
```
直接调用：
```go
checkout(BankPay{}, 300)
```
原来的 `checkout()` 函数完全不需要修改。

这就是接口带来的解耦能力，也体现了软件设计中的开闭原则：尽量通过扩展实现新功能，而不是反复修改已有业务逻辑。
# 三、Go 的隐式接口实现
这是 Go 接口区别于许多其他编程语言的重要特性。
## 1. Java 中的接口实现
Java 通常需要使用 `implements` 关键字：
```java
interface Payment {
    void pay(double amount);
}

class WeChatPay implements Payment {

    public void pay(double amount) {
        System.out.println(amount);
    }
}
```
明确声明：implements Payment表示 WeChatPay 实现 Payment 接口。
## 2. Go 中的接口实现
Go 不需要 `implements` 关键字。
```go
type Payment interface {
    Pay(amount float64)
}

type WeChatPay struct{}

func (w WeChatPay) Pay(amount float64) {
    fmt.Println(amount)
}
```
只要具体类型的方法集满足接口要求，就==自动实现了该接口==。
这叫作：**隐式接口实现（Implicit Interface Implementation）。**
## 3. 接口可以包含多个方法
```go
type Payment interface {
    Pay(amount float64) error
    Refund(amount float64) error
}
```
现在接口要求具备两种能力：
```
Payment
   ├── Pay()
   └── Refund()
```
具体类型必须满足全部方法要求。
```go
type WeChatPay struct{}

func (w WeChatPay) Pay(amount float64) error {
    fmt.Println("微信支付：", amount)
    return nil
}

func (w WeChatPay) Refund(amount float64) error {
    fmt.Println("微信退款：", amount)
    return nil
}
```
如果只实现 `Pay()`，没有实现 `Refund()`：
```go
var p Payment = WeChatPay{}
```
就会发生编译错误，类似：
```go
WeChatPay does not implement Payment
(missing method Refund)
```
## 4. 方法签名必须完全匹配
```go
type Speaker interface {
    Speak() string
}
```
下面的实现是不正确的：
```go
type Dog struct{}

func (d Dog) Speak() {
    fmt.Println("汪汪")
}
```
虽然方法名称都是 `Speak`，但是返回值不同。
接口要求：Speak() string
实际实现：Speak()
因此 `Dog` 没有实现 `Speaker` 接口。
正确写法：
```go
func (d Dog) Speak() string {
    return "汪汪"
}
```
方法名、参数类型、参数顺序和返回值类型都必须匹配，参数名称则不要求相同。
## 5. 一个类型可以实现多个接口
```go
type Speaker interface {
    Speak()
}

type Runner interface {
    Run()
}

type Dog struct{}

func (d Dog) Speak() {
    fmt.Println("汪汪")
}

func (d Dog) Run() {
    fmt.Println("小狗正在跑步")
}
```
此时 Dog 同时实现了 Speaker 和 Runner。
```go
var s Speaker = Dog{}
var r Runner = Dog{}

s.Speak()
r.Run()
```
可以理解为：
```
       Speaker 接口        Runner 接口
             ▲                  ▲
             │                  │
             └────── Dog ───────┘
                    │
              ┌─────┴─────┐
              │           │
           Speak()       Run()
```
Go 不需要提前声明一个类型要实现哪些接口。
甚至可以在已有类型编写完成后，再根据业务需要定义新的接口。
# 四、方法集 Method Set
Go 中，值接收者和指针接收者不仅影响对象能否被修改，还会影响一个类型是否实现某个接口。
## 1. 值接收者实现接口
```go
package main

import "fmt"

type Speaker interface {
    Speak()
}

type Dog struct{}

func (d Dog) Speak() {
    fmt.Println("汪汪")
}

func main() {
    var s1 Speaker = Dog{}

    var s2 Speaker = &Dog{}

    s1.Speak()
    s2.Speak()
}
```
输出：
```
汪汪
汪汪
```
这里：
```go
func (d Dog) Speak()
```
使用的是值接收者。
因此：Dog{}和&Dog{}都可以赋值给 Speaker 接口。
## 2. 指针接收者实现接口
```go
func (d *Dog) Speak() {
    fmt.Println("汪汪")
}
```

```go
var s1 Speaker = Dog{}
```
会编译失败。
```go
var s2 Speaker = &Dog{}
```
可以正常运行。
因为 `Speak()` 使用了指针接收者，它属于 `*Dog` 的方法集，而不属于 `Dog` 的方法集。
## 3. 方法集规则
假设定义一个类型 T。对于普通定义类型及其指针，可以先掌握以下规则：

| 方法接收者                  | T 的方法集 | *T 的方法集 |
| ---------------------- | ------ | ------- |
| `func (t T) Method()`  | 包含     | 包含      |
| `func (t *T) Method()` | 不包含    | 包含      |

因此：

| 接口方法的实现方式 | T 能否实现接口 | *T 能否实现接口 |
| --------- | -------- | --------- |
| 值接收者      | 可以       | 可以        |
| 指针接收者     | 不可以      | 可以        |

前提是已经满足接口要求的全部方法。

```go
type Dog struct{}

func (d *Dog) Speak() {
    fmt.Println("汪汪")
}
```
可以这样调用：
```go
dog := Dog{}

dog.Speak()
```
明明 `dog` 是普通结构体变量，为什么可以调用指针接收者的方法？
因为对于==可寻址变量==，Go 会自动进行取地址操作：
```go
dog.Speak()
```
等价于：
```go
(&dog).Speak()
```
但是：
```go
var s Speaker = dog
```
却不可以。
**普通方法调用时的自动取地址，与接口实现时的方法集检查，是两套不同的规则。** 接口赋值不会自动把 Dog 转换成 `*Dog`。
正确写法：
```go
var s Speaker = &dog
```
## 5. 编译期接口检查
实际项目中，可能会看到这样的代码：
```go
var _ Speaker = (*Dog)(nil)
```
这行代码的作用是：在编译阶段检查 `*Dog` 是否实现了 Speaker 接口。
拆开来看：
```go
(*Dog)(nil)
```
表示一个类型为 `*Dog`、值为 nil 的指针。
```go
var _ Speaker = ...
```
尝试将其赋值给 Speaker 接口，并通过 `_` 丢弃结果。如果 `*Dog` 没有实现接口，编译器就会报错。
这是一种非常常见的工程化写法。
# 五、Interface 的底层原理
接口变量与普通变量区别： 
```go
var age int = 22
```
age 的类型固定为 int。
```go
var p Payment
```
p可以保存不同的具体类型。为了实现这种能力，接口值需要记录两个核心信息。
## 1. 动态类型与动态值
```go
var p Payment = WeChatPay{}
```

| 信息                | 内容               |
| ----------------- | ---------------- |
| 静态类型 Static Type  | Payment          |
| 动态类型 Dynamic Type | WeChatPay 结构体类型  |
| 动态值 Dynamic Value | WeChatPay{}结构体实例 |
当执行：
```go
p = AliPay{}
```
接口内部的信息发生变化：

|信息|内容|
|---|---|
|静态类型|Payment|
|动态类型|AliPay|
|动态值|AliPay{}|

接口变量的静态类型不会因为重新赋值改变，但动态类型和动态值可以改变。
## 2. 观察动态类型
```go
package main

import "fmt"

type Speaker interface {
    Speak()
}

type Dog struct{}

func (d Dog) Speak() {}

func main() {
    var s Speaker = Dog{}

    fmt.Printf("动态类型：%T\n", s)
    fmt.Printf("动态值：%v\n", s)
}
```
输出：
```
动态类型：main.Dog
动态值：{}
```
其中：
```go
%T
```
用于输出值的类型。
## 3. 接口如何调用不同的方法
```go
var p Payment = WeChatPay{}

p.Pay(100)
```
编译器首先根据接口的==静态类型==，检查 `Pay()` 是否存在。
运行时根据接口保存的具体类型，调用对应的实现。
```
p.Pay(100)
     │
     ▼
Payment 接口
     │
     ▼
识别具体实现 WeChatPay
     │
     ▼
调用 WeChatPay.Pay(100)
```
这种机制通常称为**动态分派（Dynamic Dispatch）**。
编译器在能够确定具体类型时，也可能进行去虚拟化等优化。
## 4. 接口的运行时结构
在 Go 当前常见的运行时实现中，可以将接口分为两种情况。
### 非空接口的内部结构可以简化理解为：
```go
type iface struct {
    tab  *itab
    data unsafe.Pointer
}
```
### 空接口的内部结构可以简化理解为：
```
type eface struct {
    _type *_type
    data  unsafe.Pointer
}
```

|字段|概念作用|
|---|---|
|tab|保存接口与具体类型之间的关联及方法信息|
|_type|保存具体类型信息|
|data|保存或指向具体值的相关数据|

这些属于运行时实现细节，不是 Go 语言规范保证不变的公共结构。
# 六、空接口 interface{} 与 any
## 1. 空接口
```go
interface{}
```
它没有定义任何方法。既然没有方法要求，那么==任何类型都满足它==。
```go
package main

import "fmt"

func main() {
    var data interface{}

    data = 100
    fmt.Println(data)

    data = "Hello Go"
    fmt.Println(data)

    data = true
    fmt.Println(data)

    data = []int{1, 2, 3}
    fmt.Println(data)
}
```
输出：
```go
100
Hello Go
true
[1 2 3]
```
## 2. any
从 Go 1.18 开始，Go 引入了 `any`。它实际上是空接口的类型别名：
```go
type any = interface{}
```
因此下面两种写法完全等价：
```go
var data interface{}
var data any
```
现代 Go 项目中，通常会使用更加简洁的 `any`。
### any 作为函数参数
```go
func printData(data any) {
    fmt.Println(data)
}
```
调用：
```go
printData(100)

printData("Hello")

printData(true)

printData([]int{1, 2, 3})
```
由于 any 没有任何方法要求，所以可以接收不同类型的数据。

实际上，我们之前一直使用的：
```go
fmt.Println()
```
就涉及 any。
它的函数签名是：
```go
func Println(a ...any) (n int, err error)
```
其中：
```go
...any
```
表示可以接收任意数量的 any 类型参数。

所以才能这样写：
```go
fmt.Println("年龄：", 22, "是否成年：", true)
```
## 3. any 与 JavaScript 动态类型的区别
JavaScript：
```js
let data = 100

data = "Hello"

console.log(data.length)
```

Go：
```go
var data any = "Hello"

fmt.Println(len(data))
```
Go 中这段代码会编译失败。
因为 data 的静态类型是 any，编译器不能直接将其作为字符串使用。
虽然它内部保存的是字符串，但需要先获取具体类型。
因此：**any 并没有让 Go 变成动态类型语言，Go 依然是静态类型语言。**
# 七、类型断言 Type Assertion
## 1. 为什么需要类型断言？
```go
var data any = "Hello Go"
```
想调用：
```go
len(data)
```
但是 data 的静态类型是 any。
因此需要告诉 Go：希望将接口中保存的具体值作为 string 类型取出来。
这就需要类型断言。
## 2. 类型断言语法
```go
value := 接口变量.(目标类型)
```
例如：
```go
package main

import "fmt"

func main() {
    var data any = "Hello Go"

    str := data.(string)

    fmt.Println(str)
    fmt.Println(len(str))
}
```
输出：
```
Hello Go
8
```
这里：
```go
data.(string)
```
表示断言 data 的动态类型是 string，并取出对应的值。
## 3. 类型断言失败
```go
var data any = 100

str := data.(string)

fmt.Println(str)
```
这段代码可以通过编译，但运行时会发生 panic。
因为 data 的实际动态类型是 int，而不是 string。
![](assets/Interface接口.png)
## 4. 安全的类型断言
实际开发中，更推荐使用双返回值形式：
```go
value, ok := data.(string)
```

完整示例：
```go
package main

import "fmt"

func main() {
    var data any = 100

    value, ok := data.(string)

    if ok {
        fmt.Println("字符串：", value)
    } else {
        fmt.Println("data 不是 string 类型")
    }
}
```
输出：
```
data 不是 string 类型
```

| 返回值   | 含义                   |
| ----- | -------------------- |
| value | 断言成功后的具体值，失败时为目标类型零值 |
| ok    | 断言是否成功               |
这种写法叫作 **comma-ok idiom**。
与Map 查询非常相似：
```go
value, ok := scores["Tom"]
```
## 5. 类型断言与类型转换的区别
类型转换：
```go
var a int = 100

b := float64(a)
```
类型断言：
```go
var a any = 100

b := a.(int)
```

| 对比   | 类型转换         | 类型断言          |
| ---- | ------------ | ------------- |
| 语法   | `T(x)`       | `x.(T)`       |
| 作用   | 将值转换为另一种类型   | 检查并提取接口中的值    |
| 操作对象 | 满足转换规则的值     | 接口值           |
| 失败情况 | 不合法的转换通常编译失败 | 合法的断言可能在运行时失败 |
特别注意：
```go
var data any = 100

value, ok := data.(float64)
```
这里的 `ok` 是 false。
虽然 int 可以转换成 float64，但==类型断言不会自动执行类型转换==。
# 八、Type Switch 类型选择
如果接口变量可能保存很多种类型，连续使用类型断言就比较麻烦。
```go
if v, ok := data.(int); ok {
    fmt.Println(v)
} else if v, ok := data.(string); ok {
    fmt.Println(v)
} else if v, ok := data.(bool); ok {
    fmt.Println(v)
}
```
Go 提供了专门的类型选择语法。
## 1. 基本语法
```go
switch v := data.(type) {
case int:
    // 处理 int

case string:
    // 处理 string

case bool:
    // 处理 bool

default:
    // 处理其他类型
}
```
## 2. 完整示例
```go
package main

import "fmt"
//接收一个接口类型
func printData(data any) {

    switch v := data.(type) {

    case int:
        fmt.Println("整数：", v)

    case string:
        fmt.Println("字符串：", v)
        fmt.Println("字节长度：", len(v))

    case bool:
        fmt.Println("布尔值：", v)

    case float64:
        fmt.Println("浮点数：", v)

    case nil:
        fmt.Println("空接口值")

    default:
        fmt.Printf("未知类型：%T\n", v)
    }
}

func main() {
    printData(100)
    printData("Hello")
    printData(true)
    printData(3.14)
    printData(nil)
}
```
输出：
```
整数：100
字符串：Hello
字节长度：5
布尔值：true
浮点数：3.14
空接口值
```
注意：
```go
data.(type)
```
这种特殊语法只能用于 Type Switch 的类型选择表达式中。
不能单独写：
```go
t := data.(type)
```
Type Switch 在 JSON 数据处理、通用工具函数以及需要根据具体类型进行处理的业务中比较常见。
# 九、接口组合 Interface Composition
Go 强调组合，而不是传统的类继承。接口也可以进行组合。
## 1. 定义两个小接口
```go
type Reader interface {
    Read()
}

type Writer interface {
    Write()
}
```
现在需要一个同时具有读和写能力的接口，可以这样定义：
```go
type ReadWriter interface {
    Reader
    Writer
}
```
等价于：
```
type ReadWriter interface {
    Read()
    Write()
}
```
关系如下：
```
Reader              Writer
  │                    │
Read()               Write()
  │                    │
  └─────────┬──────────┘
            │
        ReadWriter
            │
       ┌────┴────┐
       │         │
     Read()    Write()
```
## 2. 实现组合接口
```go
package main

import "fmt"

type Reader interface {
    Read()
}

type Writer interface {
    Write()
}

type ReadWriter interface {
    Reader
    Writer
}

type File struct{}

func (f File) Read() {
    fmt.Println("读取文件")
}

func (f File) Write() {
    fmt.Println("写入文件")
}

func main() {
    var rw ReadWriter = File{}

    rw.Read()
    rw.Write()
}
```
输出：
```
读取文件
写入文件
```
## 3. 接口隔离原则
假设定义一个特别大的接口：
```go
type Worker interface {
    Work()
    Eat()
    Sleep()
    Drive()
    Swim()
}
```
所有实现 Worker 的类型都必须实现这五个方法。
但是机器人可能只需要 Work，并不需要 Eat 和 Sleep。更合理的设计是：
```go
type Worker interface {
    Work()
}

type Eater interface {
    Eat()
}

type Sleeper interface {
    Sleep()
}
```
然后根据需要进行组合。这体现了接口隔离原则（Interface Segregation Principle）。Go 项目通常倾向于使用小接口，让每个接口只描述调用方真正需要的行为。
# 十、nil 接口陷阱
## 1. 普通 nil 接口
```go
var data any

fmt.Println(data == nil)
```
输出：
```go
true
```
因为此时接口没有动态类型，也没有动态值。
```
data
┌──────────────────┐
│ 动态类型：nil     │
│ 动态值：nil       │
└──────────────────┘
```
## 2. 保存 nil 指针的接口
```go
package main

import "fmt"

type User struct {
    Name string
}

func main() {
    var user *User = nil

    var data any = user

    fmt.Println(user == nil)
    fmt.Println(data == nil)
}
```
输出：
```
true
false
```
为什么 user 是 nil，将 user 赋值给 data 后，data 不是 nil？
原因在于接口内部包含动态类型和动态值。
```
user 指针：
值：nil

data 接口：
┌────────────────────┐
│ 动态类型：*User     │
│ 动态值：nil         │
└────────────────────┘
```
虽然动态值是 nil，但动态类型已经存在。所以 data 不是 nil 接口。
核心结论：**只有当接口的动态类型和动态值都为空时，接口才等于 nil。**
## 3. error 中的 nil 陷阱
```go
type error interface {
    Error() string
}
```
error 本身就是接口，因此也存在这个问题。
```go
package main

import "fmt"

type MyError struct {
    Message string
}

func (e *MyError) Error() string {
    return e.Message
}

func doSomething() error {
    var err *MyError = nil

    return err
}

func main() {
    err := doSomething()

    fmt.Println(err == nil)
    fmt.Printf("动态类型：%T\n", err)
}
```
输出：
```
false
动态类型：*main.MyError
```
虽然 `doSomething()` 返回的是 nil 指针，但转换成 error 接口后：
```
error
├── 动态类型：*MyError
└── 动态值：nil
```
因此：
```go
if err != nil {
    // 会进入这里
}
```
这会导致程序误以为发生了错误。
正确做法：
```go
func doSomething() error {
    return nil
}
```
实际项目中，如果没有发生错误，应当==返回真正的 nil 接口==，而不是一个带有具体类型的 nil 指针。
# 十一、Go 标准库中的 Interface
## 1. error 接口
```go
type error interface {
    Error() string
}
```
![](assets/Interface接口-1.png)
## 2. io.Reader 接口
```go
type Reader interface {
    Read(p []byte) (n int, err error)
}
```
只要求实现一个 `Read` 方法：
- `p []byte`：调用者传进去的字节切片(slice)，用来存放读到的数据
- `n`：本次实际读到的字节数量（`0 ≤ n ≤ len(p)`）
- `err`：错误，常见两种：
    - `nil`：正常读到数据，还可以继续读
    - `io.EOF`：读到末尾了（正常结束，不是故障）；也可能同时 `n>0`，代表读完剩下一点数据之后才到末尾
它描述的是一种读取数据的能力。以下对象都可以提供这种能力：

| 类型                | 数据来源     |
| ----------------- | -------- |
| `*os.File`        | 文件       |
| `*strings.Reader` | 字符串      |
| `*bytes.Buffer`   | 内存缓冲区    |
| `net.Conn`        | 网络连接     |
| HTTP Request Body | HTTP 请求体 |
因此，可以定义一个通用的数据读取函数：
```go
package main

import (
    "fmt"
    "io"
    "strings"
)
// readData 接收 io.Reader 接口类型
func readData(r io.Reader) {
	// io.ReadAll：一直读，直到EOF或者出错，把全部内容读到data
    data, err := io.ReadAll(r)

    if err != nil {
        fmt.Println("读取失败：", err)
        return
    }
	// 字节切片转字符串打印
    fmt.Println(string(data))
}

func main() {
	// strings.NewReader返回一个*strings.Reader它实现了io.Reader
    reader := strings.NewReader("Hello Go Interface")
	// 传入 readData，符合接口，参数可以直接传
    readData(reader)
}
```
输出：
```
Hello Go Interface
```
`readData()` 不关心数据来自文件、网络还是字符串，只关心传入对象是否具有读取能力。
## 3. io.Writer 接口
```go
type Writer interface {
    Write(p []byte) (n int, err error)
}
```
它描述写入数据的能力。
```go
package main

import (
    "fmt"
    "io"
    "os"
)

func writeData(w io.Writer) {
	// 字符串要先转成 `[]byte`，因为 `Write` 接收字节切片
    _, err := w.Write([]byte("Hello Go\n"))

    if err != nil {
        fmt.Println("写入失败：", err)
    }
}

func main() {
	// os.Stdout必须是一个实现了Write方法的对象
    writeData(os.Stdout)
}
```
输出：
```
Hello Go
```
同一个 `writeData()` 函数可以用于向文件、终端、网络连接等不同目标写入数据。
## 4. http.ResponseWriter 接口
HTTP Server：
```go
http.HandleFunc("/info",
    func(w http.ResponseWriter, r *http.Request) {

        name := "张三"
        age := 18

        fmt.Fprintf(w, "姓名：%s，年龄：%d", name, age)
    },
)
```
简单理解 w 是响应写入器。现在可以进一步理解它的定义：
```go
type ResponseWriter interface {
    Header() Header

    Write([]byte) (int, error)

    WriteHeader(statusCode int)
}
```
它要求实现三个方法：

| 方法            | 作用          |
| ------------- | ----------- |
| Header()      | 获取响应头       |
| Write()       | 写入响应体       |
| WriteHeader() | 设置 HTTP 状态码 |
再看看 `fmt.Fprintf()` 的函数签名：
```go
func Fprintf(
    w io.Writer,
    format string,
    a ...any,
) (n int, err error)
```
这里第一个参数需要的是 `io.Writer`。而 `http.ResponseWriter` 恰好包含：
```go
Write([]byte) (int, error)
```
满足 `io.Writer` 的方法要求。
所以才能这样写：
```go
fmt.Fprintf(w, "Hello Go")
```
整个关系如下：
```
fmt.Fprintf()
      │
      │ 需要 io.Writer
      ▼
io.Writer 接口
      │
      │ 要求 Write()
      ▼
http.ResponseWriter
      │
      │ 包含 Write()
      ▼
具体 HTTP 响应写入器
      │
      ▼
HTTP Response
      │
      ▼
浏览器
```
## 5. http.Handler 接口
Go HTTP 服务中还有一个非常重要的接口：
```go
type Handler interface {
    ServeHTTP(ResponseWriter, *Request)
}
```
任何实现了 `ServeHTTP()` 方法的类型，都可以作为 HTTP 请求处理器。
```go
http.ListenAndServe(":8080", nil)
```
它的函数签名：
```go
func ListenAndServe(addr string, handler Handler) error
```
第二个参数就是 Handler 接口。
甚至可以自己实现一个 Handler：
```go
package main

import (
    "fmt"
    "log"
    "net/http"
)

type MyHandler struct{}

func (h MyHandler) ServeHTTP(
    w http.ResponseWriter,
    r *http.Request,
) {
    fmt.Fprintln(w, "Hello Interface Server!")
}

func main() {
    handler := MyHandler{}

    log.Fatal(
        http.ListenAndServe("127.0.0.1:8080", handler),
    )
}
```
运行：
```
go run .
```
浏览器访问本机 8080 端口，预期显示：
```
Hello Interface Server!
```
没有使用 `http.HandleFunc()` 注册路由，而是自己实现了 Handler 接口。
# 十二、接口与依赖注入（Dependency Injection）
## 1. 什么是耦合？
假设开发一个用户注册功能，注册成功后需要发送邮件通知。
```go
type EmailSender struct{}

func (e EmailSender) Send(message string) {
    fmt.Println("发送邮件：", message)
}

type UserService struct {
    Sender EmailSender
}
```
这里的 UserService 直接依赖 EmailSender。如果以后需要改为短信通知，就必须修改 UserService 的字段类型及相关代码。
```
UserService
     │
     ▼
EmailSender
```
这种直接依赖具体实现的方式，会降低代码的扩展性。
## 2. 使用接口解耦
定义一个消息发送接口：
```go
type Sender interface {
    Send(message string)
}
```
然后实现两种发送方式：
```go
type EmailSender struct{}

func (e EmailSender) Send(message string) {
    fmt.Println("发送邮件：", message)
}

type SMSSender struct{}

func (s SMSSender) Send(message string) {
    fmt.Println("发送短信：", message)
}
```
修改 UserService：
```go
type UserService struct {
    sender Sender
}
```
现在 UserService 不再直接依赖 EmailSender，而是依赖 Sender 接口。
```
                UserService
                     │
                     ▼
                Sender 接口
                     ▲
           ┌─────────┴─────────┐
           │                   │
       EmailSender          SMSSender
```
## 3. 通过构造函数注入依赖
```go
func NewUserService(sender Sender) *UserService {
    return &UserService{
        Sender: sender,
    }
}
```
定义注册方法：
```go
func (u *UserService) Register(username string) {
    fmt.Println("用户注册成功：", username)

    u.Sender.Send("欢迎注册，" + username)
}
```

使用邮件通知：
```go
service := NewUserService(EmailSender{})

service.Register("Tom")
```

使用短信通知：
```go
service := NewUserService(SMSSender{})

service.Register("Jerry")
```
UserService 本身不需要修改。这种从外部传入对象所依赖的组件的方式，就叫作**依赖注入（Dependency Injection，DI）**。
接口不是实现依赖注入的必要条件，但它可以让依赖更加容易替换。

后端项目分层时，会大量使用类似的设计：
```
Handler 层
     │
     ▼
Service 接口
     │
     ▼
Service 实现
     │
     ▼
Repository 接口
     │
     ├── MySQL 实现
     ├── Redis 实现
     └── Mock 测试实现
```
# 综合实验

## 项目：可扩展的用户通知系统

|知识点|项目中的应用|
|---|---|
|Struct|定义用户与通知组件|
|Slice|保存多个通知器|
|Method|实现发送通知的方法|
|error|处理发送失败|
|指针|创建服务对象|
|Interface|统一不同通知方式|
|依赖注入|从外部传入通知器|
这里的邮件和短信发送仅通过终端输出进行模拟，不涉及真实的第三方服务。
## 1. 项目需求
实现一个用户注册通知系统，支持：
- 邮件通知。
- 短信通知。
- 同时发送多种通知。
- 检查用户信息是否合法。
- 使用 error 返回错误。
- 可以增加新的通知方式，而不修改注册业务的核心逻辑。
## 2. 完整参考代码
```go
package main

import (
    "errors"
    "fmt"
)

// 用户结构体
type User struct {
    Username string
    Email    string
    Phone    string
}

// 通知接口
type Notifier interface {
    Notify(user User, message string) error
}

// 邮件通知器
type EmailNotifier struct{}

func (e EmailNotifier) Notify(
    user User,
    message string,
) error {

    if user.Email == "" {
        return errors.New("邮箱地址不能为空")
    }

    fmt.Printf(
        "[邮件通知] %s: %s\n",
        user.Email,
        message,
    )

    return nil
}

// 短信通知器
type SMSNotifier struct{}

func (s SMSNotifier) Notify(
    user User,
    message string,
) error {

    if user.Phone == "" {
        return errors.New("手机号码不能为空")
    }

    fmt.Printf(
        "[短信通知] %s: %s\n",
        user.Phone,
        message,
    )

    return nil
}

// 用户服务
type UserService struct {
    notifiers []Notifier
}

// 构造函数
func NewUserService(
    notifiers []Notifier,
) *UserService {

    return &UserService{
        notifiers: notifiers,
    }
}

// 注册用户
func (s *UserService) Register(user User) error {

    if user.Username == "" {
        return errors.New("用户名不能为空")
    }

    fmt.Println("用户注册成功：", user.Username)

    message := "欢迎注册，" + user.Username

    for _, notifier := range s.notifiers {

        err := notifier.Notify(user, message)

        if err != nil {
            fmt.Println("通知发送失败：", err)
        }
    }

    return nil
}

func main() {

    // 创建接口切片
    notifiers := []Notifier{
        EmailNotifier{},
        SMSNotifier{},
    }

    // 注入通知组件
    service := NewUserService(notifiers)

    // 创建用户
    user := User{
        Username: "Tom",
        Email:    "tom@example.com",
        Phone:    "13800000000",
    }

    // 注册用户
    err := service.Register(user)

    if err != nil {
        fmt.Println("注册失败：", err)
        return
    }
}
```
## 3. 运行结果
预期输出：
```
用户注册成功： Tom
[邮件通知] tom@example.com: 欢迎注册，Tom
[短信通知] 13800000000: 欢迎注册，Tom
```
![](assets/Interface接口-2.png)
## 4. 核心代码分析

### ① 定义统一的通知规范
```go
type Notifier interface {
    Notify(user User, message string) error
}
```
它规定所有通知器都必须实现 Notify 方法。
### ② 接口类型的切片
```go
notifiers := []Notifier{
    EmailNotifier{},
    SMSNotifier{},
}
```
切片中的元素虽然具有不同的具体类型，但它们都实现了 Notifier 接口，因此可以存储在同一个切片中。
```
[]Notifier
┌─────────────────────────┐
│ [0] EmailNotifier{}     │
├─────────────────────────┤
│ [1] SMSNotifier{}       │
└─────────────────────────┘
```
### ③ 注入依赖
```go
service := NewUserService(notifiers)
```
UserService 不负责创建具体的通知器，而是从外部接收通知器。
### ④ 多态调用
```go
for _, notifier := range s.notifiers {

    err := notifier.Notify(user, message)

    if err != nil {
        fmt.Println("通知发送失败：", err)
    }
}
```
第一次循环执行 EmailNotifier 的 Notify 方法。
第二次循环执行 SMSNotifier 的 Notify 方法。
虽然代码只有一份，但实际执行的行为不同。
这里采用了一个业务设计：通知失败只记录错误，不影响用户注册成功。真实项目可以根据业务需求选择重试、返回错误或通过消息队列异步通知。

# Interface 常见错误总结

| 常见错误                         | 原因            | 解决方式         |
| ---------------------------- | ------------- | ------------ |
| does not implement interface | 缺少接口要求的方法     | 补充完整方法       |
| wrong type for method        | 方法签名不匹配       | 检查参数和返回值     |
| pointer receiver 编译错误        | 值类型的方法集不满足接口  | 传入对应指针       |
| 类型断言 panic                   | 动态类型与断言类型不匹配  | 使用 comma-ok  |
| nil 接口判断异常                   | 接口保存了带类型的 nil | 无错误时直接返回 nil |
| any 无法直接运算                   | 静态类型不支持对应操作   | 使用类型断言       |
| 接口过于庞大                       | 接口职责过多        | 拆分为小接口       |
| 到处使用 any                     | 丢失静态类型约束      | 优先使用明确类型     |

## 练习一：动物接口（基础）

定义接口：
```
type Animal interface {
    Speak() string
}
```
定义三个结构体：
```
type Dog struct{}

type Cat struct{}

type Duck struct{}
```
要求：
1. 分别实现 Speak 方法。
2. 定义 `[]Animal` 接口切片。
3. 将三个动物对象添加到切片。
4. 使用 range 遍历切片。
5. 调用每个动物的 Speak 方法。
预期输出：
```
汪汪
喵喵
嘎嘎
```
## 练习二：图形面积计算（进阶）
定义接口：
```
type Shape interface {
    Area() float64
    Perimeter() float64
}
```
定义结构体：
```
type Circle struct {
    Radius float64
}

type Rectangle struct {
    Width  float64
    Height float64
}
```
要求分别实现面积和周长计算，并定义统一的输出函数：
```
func PrintShape(s Shape) {
    // 输出面积与周长
}
```
圆形的计算可以使用标准库中的：
```
math.Pi
```

## 练习三：类型断言
定义函数：
```
func process(data any)
```
要求：

|输入类型|处理方式|
|---|---|
|int|输出整数的两倍|
|string|输出字符串字节长度|
|bool|输出取反结果|
|float64|输出平方|
|其他类型|输出不支持的类型|

测试数据：
```
process(10)
process("Hello")
process(true)
process(3.14)
process([]int{1, 2, 3})
```
要求使用 Type Switch 实现。
