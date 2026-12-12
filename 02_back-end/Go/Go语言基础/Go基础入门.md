---
created: 2026-12-12
type: knowledge
status: learning
tags:
  - programming
---
# 一、Go语言介绍
Go（Golang）是 Google 开发的一门静态类型、编译型编程语言。
它诞生于 2009 年，主要设计目标包括：
1. 语法简洁，降低开发复杂度。
2. 编译速度快，提高开发效率。
3. 原生支持并发编程。
4. 拥有完善的标准库。
5. 适合构建高性能网络服务和后端系统。
6. 
**Go应用场景**

|应用领域|典型用途|
|---|---|
|Web 后端|RESTful API、Web 服务|
|微服务|微服务架构、RPC|
|云原生|容器、服务编排|
|网络编程|TCP、UDP、HTTP 服务|
|分布式系统|分布式存储、消息队列|
|网络安全|网络代理、安全服务、流量处理|

# 二、创建Go 项目
在学习目录下执行：
```powershell
go mod init day1
```
会看到类似输出：
```
go: creating new go.mod: module day1
```
![](assets/Go基础入门.png)
![](assets/Go基础入门-1.png)
## go mod
`go mod` 是 Go Modules 的简称。
它主要负责：
- 管理项目依赖。
- 管理第三方库版本。
- 确定 Go 项目的模块路径。
- 保证项目依赖的一致性。
执行：go mod init day1
会生成一个 `go.mod` 文件。
![](assets/Go基础入门-2.png)
这里的 `1.XX` 以本机 Go 版本对应生成的内容为准。
**module day1**：表示当前项目的模块名称。
**go 1.XX**：表示该模块声明使用的 Go 语言版本。
## Go常见项目文件
随着项目规模增大，会接触到：

| 文件      | 作用               |
| ------- | ---------------- |
| go.mod  | 管理模块和依赖          |
| go.sum  | 记录依赖校验信息         |
| main.go | Go 程序入口文件        |
| go.work | 管理多个本地 Go 模块的工作区 |
Node：`go.sum` 并不是执行 `go mod init` 就一定会生成，通常在引入依赖后产生。
## 创建 main.go
在 day1 目录下创建：main.go写入：
```go
package main

import "fmt"

func main() {
    fmt.Println("Hello Go!")
}
```
运行：go run .
输出：Hello Go!
![](assets/Go基础入门-3.png)
### **package main**
Go 使用 package（包）组织代码。每一个 Go 文件都必须声明自己所属的包。
Go 中比较常见的包有：

| 包名            | 作用         |
| ------------- | ---------- |
| main          | 可执行程序入口包   |
| fmt           | 格式化输入输出    |
| net/http      | HTTP 网络编程  |
| os            | 操作系统相关操作   |
| strings       | 字符串处理      |
| time          | 时间处理       |
| encoding/json | JSON 编码与解码 |
其中：`package main` 表示这是一个可以编译成可执行程序的主包。
###  **import "fmt"**
表示导入 Go 标准库中的 fmt 包。
类似于 C++：
```c++
#include <iostream>
```
也可以同时导入多个包：
```go
import (
    "fmt"
    "time"
    "strings"
)
```
### **func main()**
```go
func main() {
    fmt.Println("Hello Go!")
}
```
`func` 是 Go 中定义函数的关键字。`main()` 是程序的入口函数。
当 Go 程序启动时，会从 main 包中的 main 函数开始执行。
对比 C++：
```c++
int main() {
    cout << "Hello C++";
    return 0;
}
```
Go 不需要显式编写 `return 0`。
# 三、Go 基本数据类型
Go 是静态类型语言。意味着变量的类型在编译时就需要确定。
## 1. 变量声明
### **方式一：var 声明**
```go
package main

import "fmt"

func main() {
    var name string = "Tom"
    var age int = 22

    fmt.Println(name)
    fmt.Println(age)
}
```
语法：
```go
var 变量名 类型 = 值
```
### **方式二：类型推导**
```go
var name = "Tom"
var age = 22
```
Go 可以根据赋值内容自动推导变量类型。
### **方式三：短变量声明**
```go
name := "Tom"
age := 22
```
这是 Go 开发中非常常见的写法。
注意：`:=` 只能在函数内部使用，不能直接用于包级变量声明。
## 2. 基本数据类型
Go 常见基本数据类型：

| 类型      | 说明        | 示例      |
| ------- | --------- | ------- |
| int     | 整数        | 100     |
| int8    | 8 位有符号整数  | 100     |
| int16   | 16 位有符号整数 | 100     |
| int32   | 32 位有符号整数 | 100     |
| int64   | 64 位有符号整数 | 100     |
| uint    | 无符号整数     | 100     |
| float32 | 单精度浮点数    | 3.14    |
| float64 | 双精度浮点数    | 3.14    |
| bool    | 布尔类型      | true    |
| string  | 字符串       | "hello" |
### 整数类型
```go
var age int = 22

var a int8 = 10
var b int16 = 100
var c int32 = 1000
var d int64 = 10000
```
注意：`int` 的位数取决于目标平台，通常为 32 位或 64 位。
### 浮点数
```go
var price float32 = 3.14
var score float64 = 99.5
```
Go 中直接写：
```go
var score float64 = 99.5
```
比起 C++，Go 不需要额外使用 `f` 后缀来表示 float32，但这里要注意：浮点数字面量默认推导为 float64。
### 布尔类型
```go
var isLogin bool = true

fmt.Println(isLogin)
```
布尔类型只有两个值：
```go
true
false
```
注意：Go 不允许将整数直接当成布尔值使用。
```go
if 1 {
    fmt.Println("hello")
}
```
这是错误的。必须写：
```go
if true {
    fmt.Println("hello")
}
```
### 字符串
```go
var name string = "Tom"

fmt.Println(name)
```
字符串拼接：
```go
firstName := "Tom"
lastName := "Smith"

fullName := firstName + " " + lastName

fmt.Println(fullName)
```
输出：
```
Tom Smith
```
字符串长度：
```go
fmt.Println(len("Hello"))
```
输出：
```
5
```
注意：Go 的 `len()` 计算字符串的字节数，不一定等于字符数量。
```go
fmt.Println(len("你好"))
```
UTF-8 编码下输出：
```
6
```
因为一个汉字通常占 3 个字节。
## 3. 零值机制
如果声明变量时没有赋初值，Go 会自动赋予该类型的零值。

| 类型      | 零值    |
| ------- | ----- |
| int     | 0     |
| float64 | 0     |
| bool    | false |
| string  | ""    |
| 指针      | nil   |

![](assets/Go基础入门-4.png)
为什么需要理解零值？
因为 Go 很强调变量的安全初始化。在实际项目中，会大量遇到结构体字段、切片、Map 等变量的零值问题。
# 四、常量与类型转换
## 1. 常量 const
常量使用 `const` 声明。
```go
const PI = 3.1415926

const (
    A = 10
    B = 20
    C = 30
)
```
常量的特点：
- 声明时必须能够确定常量值。
- 运行过程中不能修改。
- 可以使用类型明确的常量，也可以使用无类型常量。
```go
const age = 22

fmt.Println(age)
```
## 2. 类型转换
Go 不会像某些语言一样随意进行隐式类型转换。
```go
var a int = 10
var b float64 = 3.14

fmt.Println(a + b)
```
这段代码会编译失败。因为 int 和 float64 不能直接进行加法运算。
正确写法：
```go
var a int = 10
var b float64 = 3.14

fmt.Println(float64(a) + b)
```
常见类型转换：
```go
var a int = 10

var b float64 = float64(a)

fmt.Println(b)
```
Note：类型转换不等于解析字符串。
```go
var a int = int(3.14)
```
结果为：3
但如果想把字符串 `"123"` 转换成整数，需要使用 `strconv` 包：
```go
import "strconv"

num, err := strconv.Atoi("123")

if err != nil {
    fmt.Println("转换失败")
} else {
    fmt.Println(num)
}
```
这里的 `err` 是 Go 的错误处理机制
# 五、Go 流程控制
Go 中主要使用：
- if
- switch
- for
特别注意：**Go 只有 for 循环，没有 while 和 do while 关键字。**
## 1. if 条件判断
```go
package main

import "fmt"

func main() {
    age := 22

    if age >= 18 {
        fmt.Println("成年人")
    } else {
        fmt.Println("未成年人")
    }
}
```
两个值得注意的地方：
①条件表达式不需要小括号。
②左花括号必须与条件语句保持在同一行。
错误示例：
```go
if age >= 18
{
    fmt.Println("成年人")
}
```
Go 不允许这样写。
### if 支持初始化语句
```go
if age := 22; age >= 18 {
    fmt.Println("成年人")
}
```
这里的 age 只在 if 语句及其对应的 else 分支范围内有效。
这种写法在 Go 中比较常见。
## 2. switch
```go
package main

import "fmt"

func main() {
    day := 3

    switch day {
    case 1:
        fmt.Println("星期一")
    case 2:
        fmt.Println("星期二")
    case 3:
        fmt.Println("星期三")
    default:
        fmt.Println("其他日期")
    }
}
```
输出：星期三
这里有一个和 C/C++ 非常重要的区别：**Go 的 switch 默认不会发生 case 穿透。**
也就是说，执行完匹配的 case 后，就会自动退出 switch。
如果需要继续执行下一个 case，可以使用 `fallthrough`。
```go
switch day {
case 3:
    fmt.Println("星期三")
    fallthrough
case 4:
    fmt.Println("星期四")
}
```
输出：
```
星期三
星期四
```
## 3. for 循环
Go 中的 for 循环有三种常见形式。
### 第一种：传统 for 循环
```go
for i := 0; i < 5; i++ {
    fmt.Println(i)
}
```
输出：
```
0
1
2
3
4
```
结构：
```go
for 初始化语句; 条件表达式; 后置语句 {
    // 循环体
}
```
### 第二种：类似 while 的循环
```go
i := 0

for i < 5 {
    fmt.Println(i)
    i++
}
```
这相当于 C++：
```c++
while (i < 5) {
    cout << i;
    i++;
}
```
### 第三种：无限循环
```
for {
    fmt.Println("循环执行")
}
```
这种写法经常用于服务端程序。
例如：网络服务器需要持续运行，等待客户端请求。
当然，实际服务端通常会使用 HTTP Server 自带的监听机制，而不是自己写一个无限循环。
## 4. break 和 continue
break：结束整个循环。
```go
for i := 0; i < 10; i++ {
    if i == 5 {
        break
    }

    fmt.Println(i)
}
```
continue：跳过当前循环，进入下一轮。
```go
for i := 0; i < 5; i++ {
    if i == 2 {
        continue
    }

    fmt.Println(i)
}
```
输出：
```
0
1
3
4
```
# 六、编写第一个 Go HTTP Server

## 1. HTTP Server
回忆Web 请求流程：
```
浏览器
   |
   | HTTP Request
   |
   v
Go HTTP Server
   |
   | 处理请求
   |
   v
返回 HTTP Response
   |
   v
浏览器展示结果
```
浏览器访问：
```
http://localhost:8080
```
Go 服务接收到请求后，返回：
```
Hello Go Server!
```
## 2. 编写代码
main.go写入：
```go
package main

import (
    "fmt"
    "net/http"
)

func main() {

    // 注册路由
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {

        // 返回响应内容
        fmt.Fprintln(w, "Hello Go Server!")

    })

    // 启动 HTTP 服务
    fmt.Println("Server running at http://localhost:8080")

    err := http.ListenAndServe(":8080", nil)

    if err != nil {
        fmt.Println("Server start failed:", err)
    }
}
```
![](assets/Go基础入门-5.png)
打开浏览器：
```
http://localhost:8080
```
![](assets/Go基础入门-6.png)
## 3.理解核心代码
### ① 导入 net/http
```go
import "net/http"
```
`net/http` 是 Go 标准库中的 HTTP 网络编程包。
它提供了：
- HTTP 服务端。
- HTTP 客户端。
- 路由处理。
- 请求解析。
- 响应写入。
### ② 注册路由
```go
http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "Hello Go Server!")
})
```
三个重要概念：
1️⃣**HandleFunc**：用于注册 HTTP 请求处理函数。`"/"` 表示当前处理函数对应的 URL 路径。
2️⃣**http.ResponseWriter**：负责向客户端写入 HTTP 响应。
```go
fmt.Fprintln(w, "Hello Go Server!")
```
就是把响应内容写回浏览器。

3️⃣**http.Request**：代表客户端发送过来的 HTTP 请求。
```
r.Method
```
可以获取请求方法：
```
GET
POST
PUT
DELETE
```
### ③ 启动服务
```go
http.ListenAndServe(":8080", nil)
```
在本机的 8080 端口启动 HTTP 服务，持续监听客户端请求。
其中：
- `:8080`：监听端口。
- `nil`：使用默认的 ServeMux 路由器。

**ListenAndServe 是 Go 标准库启动 HTTP 服务的核心方法之一。** 后续会深入研究原生 HTTP Server 和 Handler。
# 七、综合实验

## 项目：Go 用户信息服务
启动一个 HTTP 服务，实现以下功能：

| URL       | 功能   | 返回内容           |
| --------- | ---- | -------------- |
| `/`       | 首页   | Welcome to Go  |
| `/hello`  | 问候   | Hello Go       |
| `/info`   | 用户信息 | Name、Age、Major |
| `/health` | 健康检查 | OK             |

```go
package main

import (
  "fmt"
  "net/http"
)

func main() {

  // 注册路由
  http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
    // / 在 Go 默认路由器中是一个兜底匹配规则
    // 如果请求的路径不是 /，则返回 404
    if r.URL.Path != "/" {
      http.NotFound(w, r)
      return
    } 

    // 返回响应内容
    fmt.Fprintln(w, "Hello Go Server!")
  })

  http.HandleFunc("/hello", func(w http.ResponseWriter, r *http.Request) {
    // 限制路由请求方法
    if r.Method != http.MethodGet {
      http.Error(w, "Method Not Allowed", http.StatusMethodNotAllowed)
      return
    }
    fmt.Fprintln(w, "hello world")
  })

  http.HandleFunc("/info", func(w http.ResponseWriter, r *http.Request) {
    name := "张三"
    age := 18
    major := "计算机科学与技术"
    fmt.Fprintf(w, "姓名: %s, 年龄: %d, 专业: %s", name, age, major)
  })

  http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    fmt.Fprintln(w, "OK")
  })
  
  // 启动 HTTP 服务
  fmt.Println("Server running at http://localhost:8080")

  err := http.ListenAndServe("127.0.0.1:8080", nil) 
  if err != nil {
    fmt.Println("Server start failed:", err)
  }
}
```
![](assets/Go基础入门-7.png)

![](assets/Go基础入门-8.png)

![](assets/Go基础入门-9.png)

![](assets/Go基础入门-10.png)

![](assets/Go基础入门-11.png)
