---
created: 2026-12-14
type: knowledge
status: learning
tags:
  - 指针
  - 内存
  - nil指针
---
# 一、指针
## 1. 为什么需要指针？
```go
package main

import "fmt"

func main() {
    age := 22

    fmt.Println(age)
}
```
这里定义了一个整数变量：
```go
age := 22
```
变量在程序运行时需要占用内存。可以简单理解为：
```
内存
┌──────────────┐
│              │
│   age = 22   │
│              │
└──────────────┘
```
现在有一个问题：**如果想知道age这个变量在内存中的位置，应该怎么办？**
Go 提供了一个运算符：& 叫作取地址运算符。
## 2. &：取地址
```go
package main

import "fmt"

func main() {
    age := 22

    fmt.Println(age)
    fmt.Println(&age)
}
```
输出可能是：
```
22
0xc0000120a0
```
这里：age表示获取变量的值。
而：&age表示获取变量的内存地址。
注意：每次运行程序，变量的内存地址可能不同
## 3. 指针
指针本质上是一个==保存内存地址的变量==。
```go
package main

import "fmt"

func main() {
    age := 22

    var p *int

    p = &age

    fmt.Println("age:", age)
    fmt.Println("age的地址:", &age)
    fmt.Println("p保存的地址:", p)
}
```
输出类似：
```
age: 22
age的地址: 0xc0000120a0
p保存的地址: 0xc0000120a0
```
p = &age：
1. `&age` 获取 age 的内存地址。
2. 将这个地址赋值给 p。
3. p 现在保存了 age 的地址。
因此：**p 就是一个指针变量，它指向 age。**
# 二、Go 指针的基本语法
## 1. 指针变量声明
Go 中使用 `*` 声明指针类型。
```go
var p *int
```
表示：声明一个指向 int 类型的指针变量 p。
常见指针类型：

| 声明         | 含义                |
| ---------- | ----------------- |
| `*int`     | 指向 int 的指针        |
| `*string`  | 指向 string 的指针     |
| `*float64` | 指向 float64 的指针    |
| `*bool`    | 指向 bool 的指针       |
| `*Student` | 指向 Student 结构体的指针 |

```go
var a int = 10
var p *int = &a
```
这里：
- a 是 int 类型。
- p 是 *int 类型。
- p 保存 a 的内存地址。
注意：`*int` 和 `int` 是两种不同的类型。
## 2. 解引用
p = &age表示让 p 指向 age。那么，如果想通过 p 获取 age 的值呢？
使用：
```
*p
```
这叫作解引用。
```go
package main

import "fmt"

func main() {

    age := 22

    p := &age

    fmt.Println("age:", age)
    fmt.Println("p:", p)
    fmt.Println("*p:", *p)
}
```
输出：
```
age: 22
p: 0xc0000120a0
*p: 22
```
## 3. 通过指针修改变量
指针最重要的作用之一，就是通过地址修改原变量。
```go
package main

import "fmt"

func main() {

    age := 22

    p := &age

    *p = 25

    fmt.Println(age)
}
```
输出：
```
25
```
因为：p := &age 让 p 指向 age。
而：
```
*p = 25
```
表示修改p指向的内存位置中的值。由于p指向 age，所以age也变成了 25。
# 三、nil 指针
## 1. 什么是 nil？
Go 中的指针如果没有指向任何有效对象，其零值就是：nil
```go
package main

import "fmt"

func main() {

    var p *int

    fmt.Println(p)
}
```
输出：
```
<nil>
```
这说明：p 是一个指针变量，但它目前没有指向有效的 int 变量。
## 2. nil 指针不能解引用
```go
package main

import "fmt"

func main() {

    var p *int

    fmt.Println(*p)
}
```
运行后：程序发生 panic。
因为：
```go
*p
```
试图访问一个 nil 指针指向的值。但是 nil 并没有指向有效的变量。
所以会出现：
```
panic: runtime error: invalid memory address or nil pointer dereference
```
这叫作空指针解引用。
## 3. 避免 nil 指针
在使用指针之前，先判断：
```go
package main

import "fmt"

func main() {

    var p *int

    if p != nil {
        fmt.Println(*p)
    } else {
        fmt.Println("指针为空")
    }
}
```
输出：
```
指针为空
```
在实际开发中，这种判断非常重要。
```go
if user == nil {
    return errors.New("用户不存在")
}
```
# 四、指针与函数
## 1. 普通变量作为函数参数
```go
package main

import "fmt"

func changeAge(age int) {
    age = 30
}

func main() {

    age := 22

    changeAge(age)

    fmt.Println(age)
}
```
输出：22
原因：调用changeAge(age) 实际上传递的是 age 的值的副本。
## 2. 使用指针作为函数参数
```go
package main

import "fmt"

func changeAge(age *int) {
    *age = 30
}

func main() {

    age := 22

    changeAge(&age)

    fmt.Println(age)
}
```
输出：30
函数定义：
```go
func changeAge(age *int)
```
表示接收一个指向 int 的指针。
调用：changeAge(&age)传入 age 的地址。
函数内部：
```
*age = 30
```
修改指针指向的值。因此原变量被修改。

> [!NOTE]
> 注意一个细节：Go 依然是值传递。
> 传递指针时，复制的是指针本身的值，也就是内存地址。
> 由于复制后的指针仍然指向同一块内存，因此能够修改原变量。
# 五、指针与 Struct
## 1. 定义结构体
```go
type Student struct {
    Name string
    Age  int
}
```
创建一个 Student：
```go
student := Student{
    Name: "张三",
    Age:  22,
}
```
现在获取结构体的地址：
```go
p := &student
```
此时 p 的类型是：Student。也就是指向 Student 的指针。
```go
package main

import "fmt"

type Student struct {
    Name string
    Age  int
}

func main() {

    student := Student{
        Name: "张三",
        Age:  22,
    }

    p := &student

    fmt.Println(p)
    fmt.Println(*p)
}
```
## 2. 使用指针访问结构体字段
```
fmt.Println((*p).Name)
```
意思是：
1. `*p` 获取指针指向的结构体。
2. `.Name` 获取结构体中的 Name 字段。

不过 Go 提供了更简洁的写法：
```go
fmt.Println(p.Name)
```
两者等价。
```go
p.Age = 25
```
也可以直接修改结构体字段。
完整示例：
```go
package main

import "fmt"

type Student struct {
    Name string
    Age  int
}

func main() {

    student := Student{
        Name: "张三",
        Age:  22,
    }

    p := &student

    p.Age = 25

    fmt.Println(student.Age)
}
```
输出：25
这里 Go 自动帮我们处理了指针解引用。这是 Go 一个非常方便的语法设计。
## 3. 创建结构体指针
### 方式一：使用 &
```go
p := &Student{
    Name: "张三",
    Age:  22,
}
```
### 方式二：使用 new
```go
p := new(Student)
```
new(Student)会分配一块用于存储Student的内存并返回指向该内存的指针。
此时：
```go
p.Name = "张三"
p.Age = 22
```
可以直接赋值。因为 Student 的字段最初都是零值。
对比：

| 写法             | 返回类型     | 初始状态        |
| -------------- | -------- | ----------- |
| `Student{}`    | Student  | 零值结构体       |
| `&Student{}`   | *Student | 指向初始化结构体的指针 |
| `new(Student)` | *Student | 指向零值结构体的指针  |
# 六、指针接收者与值接收者
## 1. 值接收者
```go
type Student struct {
    Name string
    Age  int
}

func (s Student) SetAge(age int) {
    s.Age = age
}
```
调用：
```go
student := Student{
    Name: "张三",
    Age:  22,
}

student.SetAge(25)

fmt.Println(student.Age)
```
输出：22
原因：值接收者接收到的是结构体值的副本。修改副本不会直接修改原对象。
## 2. 指针接收者
```go
func (s *Student) SetAge(age int) {
    s.Age = age
}
```
调用：
```go
student.SetAge(25)
```
输出：25
因为指针接收者能够修改原结构体。

实际开发一般可以遵循以下原则：

|场景|推荐|
|---|---|
|需要修改结构体字段|指针接收者|
|结构体比较大|通常使用指针接收者|
|不需要修改对象且结构体较小|可以使用值接收者|
|希望保持方法接收者的一致性|尽量统一使用指针接收者|

Note：指针接收者不代表所有情况下都必须使用指针。应该根据实际需求选择。
# 七、Go 内存基础
**Go 程序中的变量究竟存储在哪里？** 涉及栈、堆、垃圾回收和逃逸分析。
## 1.栈
栈（Stack）是一种内存管理区域。在函数调用过程中，程序需要保存：
- 局部变量。
- 函数参数。
- 返回地址。
- 函数执行所需的其他信息。
可以简单理解为：
```
程序执行：

main()
  |
  v
funcA()
  |
  v
funcB()
```
函数调用时，会形成调用栈。
```
        栈顶
     ┌─────────┐
     │ funcB   │
     ├─────────┤
     │ funcA   │
     ├─────────┤
     │ main    │
     └─────────┘
```
当 funcB 执行结束，它对应的调用栈空间就可以被释放或复用。
## 2. 堆
堆（Heap）也是==程序使用的内存区域==。
它主要用于存储==生命周期不能简单绑定在某个函数调用栈上的对象==。
```go
package main

import "fmt"

func createStudent() *Student {

    student := Student{
        Name: "张三",
        Age:  22,
    }

    return &student
}

type Student struct {
    Name string
    Age  int
}

func main() {

    p := createStudent()
    fmt.Println(p.Name)
}
```
这里：

```go
return &student
```
将局部变量 student 的==地址==返回给外部。
Question：createStudent 函数执行结束后，student 变量怎么办？
如果它所在的内存立即被释放，外部的 p 就会指向无效内存。
Go 编译器会通过==逃逸分析==判断这种情况，并确保需要继续使用的数据拥有足够长的生命周期。

这个例子中，student 通常会逃逸到堆上。
Note：**不要认为局部变量一定在栈上，或者使用 new 创建的变量一定在堆上。** Go 编译器会根据实际情况决定变量的分配位置。
## 3. 垃圾回收 GC
GC 是 Garbage Collection 的缩写。
在 C/C++ 中，经常需要手动管理内存。
```C++
int* p = new int(10);

delete p;
```
如果忘记释放内存，可能发生内存泄漏。
Go 则提供了自动垃圾回收机制。
```go
package main

func main() {

    p := new(int)
    *p = 100
}
```
当 p 不再被使用，并且它指向的对象也不再能被程序访问时，这块内存未来就可能被 GC 回收。
Go GC 的核心目标是：**自动回收不再使用的堆内存，降低开发者手动管理内存的负担。**

Note：GC 不是在变量离开作用域时立刻回收内存，也不是程序每次运行到某一行就立即执行。垃圾回收由 Go 运行时负责调度。
## 4. 逃逸分析
Escape Analysis，简称逃逸分析。
它的作用是：**判断变量是否需要在当前函数执行结束后继续存在。**
```go
package main

func createValue() *int {

    x := 100

    return &x
}

func main() {

    p := createValue()

    println(*p)
}
```
变量 x 的地址被返回到了函数外部。因此它需要在函数返回后继续存在。
这种情况下，x 通常会逃逸到堆上。
```go
func calculate() int {

    x := 100

    return x + 10
}
```
这里 x 没有逃逸的必要，编译器通常可以将其安排在栈上，甚至直接优化掉变量。
### 查看逃逸分析
Go 提供了编译器参数：
```powershell
go build -gcflags="-m" .
```
可以在项目目录中执行。可能看到类似：
```
./main.go:8:2: moved to heap: x
```
这表示编译器判断变量 x 需要分配到堆上。
实际输出会根据代码、Go 版本和编译器优化情况变化。
# 八、Go 指针与 C/C++ 指针的区别

|对比项目|C/C++|Go|
|---|---|---|
|指针声明|`int* p`|`var p *int`|
|获取地址|`&a`|`&a`|
|解引用|`*p`|`*p`|
|空指针|nullptr / NULL|nil|
|指针运算|支持部分指针算术|不允许普通指针算术|
|内存释放|常见情况需要手动管理|自动 GC|
|指针传递|传递指针值|传递指针值|
|指针与结构体|`p->field`|`p.field`|

特别注意两个区别。
### 区别一：Go 不支持普通指针运算
```c++
int arr[3] = {1, 2, 3};

int* p = arr;

p++;
```
Go 不允许直接这样对普通指针进行加减运算。这是 Go 为了简化内存操作、减少错误（指针越界访问）而作出的设计。
### 区别二：Go 不需要手动释放普通对象内存
```C++
int* p = new int(100);

delete p;
```

```go
p := new(int)

*p = 100
```
Go 使用垃圾回收机制管理不再使用的堆对象。
不过，文件、网络连接、数据库连接等外部资源，仍然需要主动关闭，通常使用 defer。
# 九、综合实验
## 用户信息修改服务
目标：使用指针和 Struct，实现用户信息的修改。
### 1. 项目需求
定义一个 User：
```go
type User struct {
    ID       int
    Username string
    Age      int
}
```

实现三个方法：

| 方法         | 功能     |
| ---------- | ------ |
| PrintInfo  | 输出用户信息 |
| UpdateAge  | 修改用户年龄 |
| UpdateName | 修改用户名  |

要求：
1. 使用 Struct 定义用户。
2. 使用指针创建用户。
3. 使用指针接收者修改用户信息。
4. 使用 nil 判断避免空指针访问。
### 2. 参考代码
```go
package main

import (
  "errors"
  "fmt"
) 

// 定义用户结构
type User struct {
  ID       string
  Username string
  Age      int
}
  
// 输出用户信息
func (u *User) PrintInfo(msg string) {
  if u == nil {
    fmt.Println(msg, "用户不存在")
    return
  }
  fmt.Printf("%s 用户ID: %s, 用户名: %s, 年龄: %d\n", msg, u.ID, u.Username, u.Age)
} 

// 创建新用户
func CreateUser(id string, username string, age int) (User, error) {
  p := new(User) 
  if id == "" || username == "" || age <= 0 {
    return *p, errors.New("参数错误")
  }
  p.ID = id
  p.Username = username
  p.Age = age
  return *p, nil
}

// 修改用户年龄
// 这个方法是一个指针接收者方法
// 它可以直接修改调用它的User实例的Age字段，而不需要返回新的User实例
// 相当于面向对象里 “给 User 这个类型加一个成员方法”
func (u *User) UpdateAge(age int) {
  if u == nil {
    fmt.Println("用户不存在")
    return
  }  
  u.Age = age
}  

// 修改用户名
func (u *User) UpdateName(username string) error {
  if username == "" {
    return errors.New("用户名不能为空")
  }
  u.Username = username
  return nil
}

func main() {
  // 创建新用户
  user, err := CreateUser("1", "Alice", 25)
  if err != nil {
    fmt.Println("创建用户失败", err)
    return
  }

  user.PrintInfo("创建用户成功")
  p := &user

  // 修改用户年龄
  p.UpdateAge(30)
  p.PrintInfo("修改年龄成功")  

  // 修改用户名
  err = p.UpdateName("Bob")
  if err != nil {
    fmt.Println("修改用户名失败", err)
    return
  }
  p.PrintInfo("修改用户名成功")
  
  // 测试nil指针调用方法
  var nilUser *User
  nilUser.PrintInfo("nil用户信息")
}
```
### 3. 代码核心
第一：创建了一个结构体指针。
```go
user := &User{}
```

第二：使用指针接收者。创建结构Method
```go
func (u *User) UpdateAge(age int)
```

第三：通过指针修改原结构体。
```go
u.Age = age
```

第四：防止空指针访问。
```go
if u == nil
```
### 4.运行结果
![](assets/Go指针与内存基础.png)

