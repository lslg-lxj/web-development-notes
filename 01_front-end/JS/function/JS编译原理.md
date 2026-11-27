---
created: 2026-11-17
type: knowledge
status: learning
tags:
  - programming
---

# JavaScript 中的经典问题：

- 为什么 JavaScript 不需要像 C/C++ 一样手动编译，就可以直接运行？
- 浏览器是如何理解 `let`、`const`、`function` 这些代码的？
- JavaScript 中的变量是如何被识别和存储的？
- 什么是词法分析、语法分析、抽象语法树（AST）？
- 什么是解释执行、JIT 编译和机器码？
- 为什么 JavaScript 是动态类型语言，却能够获得很高的执行性能？

这些问题都属于 **JavaScript 编译原理（Compilation Principles）** 的范畴。

# JavaScript 是如何运行的

## **1. JavaScript 为什么需要编译？**
```js
const a = 10;
const b = 20;

function add(x, y) {
    return x + y;
}

const result = add(a, b);

console.log(result);
```

这是 JavaScript 源代码。但是，CPU 并不能直接理解：
```js
const result = add(a, b);
```
CPU 最终只能执行底层的机器指令，例如加载数据、执行加法、比较、跳转等操作。
因此，中间需要一个过程：
![](assets/JS编译原理.png)
这个过程就是编译与执行过程。
## 2. JavaScript 是编译型语言还是解释型语言？

对比三种语言的执行方式：

| 类型         | 典型代表       | 主要执行方式              |
| ---------- | ---------- | ------------------- |
| 编译型语言      | C、C++      | 通常提前编译为机器码          |
| 传统解释型语言    | 早期 BASIC 等 | 通过解释器逐步执行           |
| JavaScript | JS         | 解析、解释执行，并可进行 JIT 编译 |
需要注意：**JavaScript 不能简单地归类为纯解释型语言。**

现代 JavaScript 引擎通常采用混合执行策略：

1. 解析 JavaScript 源代码。
2. 生成内部表示。
3. 通过解释器快速执行。
4. 对经常执行的代码进行热点识别。
5. 使用 JIT（即时编译）将热点代码编译为优化机器码。
6. 如果运行时假设不再成立，可能进行反优化（Deoptimization）。
    
这也是 JavaScript 能够兼顾启动速度和执行性能的重要原因。

## 3. JavaScript 引擎是什么？

JavaScript 引擎（JavaScript Engine）是负责解析、编译和执行 JavaScript 代码的软件。
常见引擎：

| 引擎             | 使用场景                          |
| -------------- | ----------------------------- |
| V8             | Chrome、Node.js、Edge（Chromium） |
| SpiderMonkey   | Firefox                       |
| JavaScriptCore | Safari                        |
| Hermes         | React Native 常用引擎             |
### **V8引擎**
V8引擎是一个强大的JS引擎，解析，执行JavaScript代码
V8是用C++编写的，用于node.js和chrome中
V8可以独立运行，也可以嵌入到任何C++应用程序中


# 二、JavaScript 编译执行的完整流程

先建立一个整体框架。现代 V8 的执行流程可以简化为：
![](assets/JS编译原理-1.png)

这是一张帮助理解的简化流程图。
实际 V8 会根据代码类型、执行频率和运行时情况采用不同路径，不是所有代码都必须完整经历每一个阶段。

## 第一阶段：词法分析（Lexical Analysis）
### **什么是词法分析**？
词法分析是编译器处理源代码的第一步。它的任务是：
>把一连串字符拆分成具有独立含义的最小语法单元，也就是 Token（词法单元）。

例如：
```js
const age = 18;
```
对于人来说，这段代码很容易理解。但是对于编译器来说，最开始它只是一个字符序列：
```js
c o n s t   a g e   =   1 8 ;
```
词法分析器需要识别：

- `const`：关键字
- `age`：标识符
- `=`：赋值运算符
- `18`：数字字面量
- `;`：分号

最终得到一系列 Token。

### **Token 是什么？**
Token 是编译器能够识别的基本语法单元。
```js
let a = 10;
let b = 20;

console.log(a + b);
```
可以简化成：

| 源代码       | Token 类型               |
| --------- | ---------------------- |
| `let`     | Keyword（关键字）           |
| `a`       | Identifier（标识符）        |
| `=`       | Punctuator（标点符号）       |
| `10`      | Numeric Literal（数字字面量） |
| `;`       | Punctuator             |
| `console` | Identifier             |
| `.`       | Punctuator             |
| `log`     | Identifier             |
| `(`       | Punctuator             |
| `a`       | Identifier             |
| `+`       | Punctuator             |
| `b`       | Identifier             |
| `)`       | Punctuator             |

这里需要区分：
- 字符（Character）：组成代码的单个字符。
- Token：具有语法意义的词法单元。
- AST：进一步描述代码结构的树形结构。
### **词法分析器如何识别 Token？**
假设有：
```js
const number = 100;
```

词法分析器从左到右读取字符：

**第一步：识别 const**
读取 `c`、`o`、`n`、`s`、`t`，发现它符合 JavaScript 关键字规则。
因此识别为：
```js
Keyword: const
```
**第二步：识别 number**
继续读取字符，发现 `number` 符合标识符规则。
```js
Identifier: number
```
**第三步：识别 =**
```js
Punctuator: =
```
**第四步：识别 100**
```js
NumericLiteral: 100
```
**第五步：识别分号**
```
Punctuator: ;
```
至此，词法分析完成。

### **词法分析会检查代码错误吗？**
会检查部分词法层面的错误。
例如：
```js
const a = @;
```
`@` 在这里不能作为合法的 JavaScript 表达式使用，因此可能产生词法或后续语法错误。

但下面这段代码：
```js
const a = 10;
const b = a + 20;
```
词法分析阶段并不会计算 `a + 20` 的结果。它只负责识别 Token。

**NOTE：词法分析解决的是代码由什么组成，而不是代码应该如何执行。**

## 第二阶段：语法分析（Syntax Analysis）

词法分析完成之后，得到了一系列 Token。但是这些 Token 还没有明确的结构关系。
例如：
```js
let a = 10 + 20;
```
我们已经知道：
- `let` 是关键字。
- `a` 是标识符。
- `=` 是赋值运算符。
- `10` 和 `20` 是数字。
- `+` 是加法运算符。

但是：
- `10 + 20` 是一个整体。
- 整个表达式是赋值语句的一部分。
- `a` 是变量声明的名称。

这些关系需要通过语法分析建立。
### **1. 什么是语法分析？**

语法分析（Parsing）：**根据JS的语法规则，把Token组织成具有层次结构的语法树。**
这棵树叫作 AST(Abstract Syntax Tree),即抽象语法树。

### **2. AST 是什么？**
```js
const a = 10 + 20;
```
它的结构可以表示为：
![](assets/JS编译原理-2.png)

这张图是为了理解 AST 而简化的结构，并非完整 ESTree 节点字段。

AST 会明确告诉引擎：
1. 这是一条变量声明语句。
2. 变量名称是 `a`。
3. 初始化表达式是一个二元运算表达式。
4. 左边是数字 `10`。
5. 右边是数字 `20`。
6. 运算符是 `+`。

这比单纯的字符序列更容易处理。

### **3. 为什么需要 AST？**

AST 有几个重要用途：

- 帮助引擎理解代码结构。
- 为后续生成字节码提供依据。
- 为代码优化提供结构信息。
- 支持代码检查、转换和压缩。

实际上，我们平时使用的很多前端工具都依赖 AST。
例如：

| 工具             | AST 的用途         |
| -------------- | --------------- |
| Babel          | JavaScript 语法转换 |
| ESLint         | 代码语法检查和规则检测     |
| Prettier       | 代码格式化           |
| Webpack 相关解析工具 | 模块依赖分析          |
| TypeScript     | 类型检查及代码转换       |

### **4. 查看 AST**
**AST Explorer**:在线查看 JavaScript 源代码对应的 AST。
以add函数为例：
```js
function add(a, b) {
    return a + b;
}
```
![](assets/JS编译原理-3.png)

重点观察：
- FunctionDeclaration
- Identifier
- BlockStatement
- ReturnStatement
- BinaryExpression

这些都是 AST 中常见的节点类型。

## 第三阶段：语义分析与静态信息处理

补充一个容易被忽略的概念。词法分析和语法分析主要回答：
- 代码由什么组成？
- 代码结构是否合法？

但它们并不能完全回答：
- 变量是否已经声明？
- 变量是否可以在当前位置访问？
- 标识符究竟指向哪个变量？
- 函数调用是否符合语言规则？

这些问题涉及语义分析（Semantic Analysis）和后续的名称解析等处理。
### **1. 语法正确!=代码一定正确**
```js
const a = 10;
console.log(b);
```

这段代码在语法上是合法的。
- `const` 使用正确。
- 变量声明结构正确。
- 函数调用结构正确。
- 括号和分号没有问题。

但是执行时会出现：
```js
ReferenceError: b is not defined
```
因为 `b` 并没有在当前可访问的作用域中声明。
这就说明：**语法检查和运行时错误不是一回事。**
```js
const a = 10;
a = 20;
```
语法结构同样合法，但是执行时会产生：
```js
TypeError: Assignment to constant variable.
```
因为 `const` 声明的变量不能重新赋值。

### **2. 变量名称解析（Identifier Resolution）**

这是理解 JavaScript 编译原理的重要内容。
```js
const name = "张三";

function sayHello() {
    const message = "你好，" + name;
    console.log(message);
}

sayHello();
```
引擎遇到：name。需要知道它究竟代表哪个变量。它会根据作用域规则查找标识符。
可以简化为：
![](assets/JS编译原理-4.png)

这就是作用域链查找的基本思想。
注意：
- 作用域链主要负责标识符的词法查找。
- `this` 有自己的绑定规则。
- 闭包使函数能够继续访问其定义时所在的词法环境。

这几个概念相互关联，但不是同一个机制。
### **3. 词法作用域与编译原理**
```js
const a = 100;

function outer() {
    const b = 200;

    function inner() {
        const c = 300;

        console.log(a, b, c);
    }

    inner();
}

outer();
```
`inner()` 可以访问：

- 自己作用域中的 `c`。
- 外层 `outer` 中的 `b`。
- 全局作用域中的 `a`。

这是因为 JavaScript 使用词法作用域（Lexical Scope）。
编译和运行过程中，引擎需要处理这些标识符与其绑定之间的关系。

注意：实际的作用域实现涉及作用域信息、上下文对象、寄存器槽位等，并不是所有变量都会简单地存放在一个对象里。

## 第四阶段：字节码生成（Bytecode Generation）

经过前面的处理，引擎已经能够理解代码结构。
接下来就要将 AST 转换成更接近机器执行的形式。
在 V8 中，这个阶段非常重要的组件叫作：**Ignition（点火器）**
它是 V8 的解释器，同时负责生成和执行字节码。

字节码可以跨平台

### **1. 什么是字节码？**

字节码（Bytecode）是一种介于高级语言和机器码之间的中间指令形式。
```js
const a = 10;
const b = 20;

const c = a + b;
```

它不会直接把这段代码原封不动地交给 CPU。而是转换成类似下面这种逻辑指令：
```js
加载数字 10
存储到变量 a

加载数字 20
存储到变量 b

读取 a
读取 b
执行加法
保存计算结果
```

注意，这只是帮助理解的伪字节码，不是 V8 的真实字节码。

### **2. 字节码与机器码有什么区别？**

| 比较   | 字节码         | 机器码             |
| ---- | ----------- | --------------- |
| 执行对象 | 虚拟机/解释器     | CPU             |
| 指令形式 | 中间指令        | CPU 指令          |
| 可移植性 | 通常较强        | 与 CPU 架构有关      |
| 执行方式 | 通常由解释器处理    | CPU 直接执行        |
| 典型例子 | V8 Bytecode | x86-64、ARM64 指令 |
可以这样理解：
- JavaScript 源代码：告诉计算机我要做什么。
- 字节码：把操作转换成引擎能够高效处理的指令。
- 机器码：转换成 CPU 能够直接执行的指令。
### **3. V8 的 Ignition 是如何工作的？**
Ignition 是一个基于寄存器的解释器。它会：
1. 接收 AST。
2. 生成字节码。
3. 逐条读取字节码。
4. 找到对应的字节码处理程序。
5. 执行操作。
6. 继续处理下一条指令。

它还会在执行过程中收集类型、对象结构和属性访问等反馈信息，为后续优化提供依据。
V8 官方文档对 Ignition 的架构有详细介绍：[[https://github.com/v8/v8/blob/main/docs/interpreter/interpreter-ignition.md?utm_source=chatgpt.com]]
## **第五阶段：解释执行（Interpretation）**
### **1. 什么是解释执行？**
```js
const a = 10;
const b = 20;

console.log(a + b);
```
引擎生成字节码之后，解释器开始执行。可以把它理解成：
```js
第一条指令：加载 10
第二条指令：保存 a
第三条指令：加载 20
第四条指令：保存 b
第五条指令：读取 a
第六条指令：读取 b
第七条指令：执行加法
第八条指令：调用 console.log
```
实际执行还涉及寄存器、运行时调用、对象访问等机制，这里只是简化过程。

### **2. 为什么不直接生成机器码？**

 JS有一个非常重要的特点：**很多信息只有在程序运行时才能确定。**
```js
function add(a, b) {
    return a + b;
}
```
你看得出来，这个函数要做加法。但是，引擎并不知道：
```js
add(10, 20);
```
还是：
```js
add("Hello", "World");
```
甚至：
```js
add({}, []);
```

> [!NOTE]
> JavaScript 是动态类型语言
> 同一个函数可以接收不同类型的数据
> 如果一开始就对所有代码进行复杂的机器码优化，可能会浪费大量编译时间
> Ignition 先生成字节码并快速执行，是一种很好的折中方案
## 第六阶段：JIT 即时编译（Just-In-Time Compilation）
这一部分是现代 JavaScript 编译原理中最重要、也最有意思的内容。
### **1. 什么是 JIT？**

JIT 全称：Just-In-Time Compilation，即即时编译。
核心思想：**程序运行过程中，识别经常执行的代码，并将其编译成更高效的机器码。**

为什么需要这样做？假设有一个函数：
```js
function square(n) {
    return n * n;
}
```
如果它只执行一次：
```js
square(5);
```
引擎没有必要花费太多时间对它进行复杂优化。
但是，如果它被执行一百万次：
```js
for (let i = 0; i < 1000000; i++) {
    square(i);
}
```
那么对这个函数进行优化就很有价值。因为：
- 编译优化可能需要一定时间。
- 但是优化后的代码可能执行得更快。
- 如果函数被执行很多次，编译成本就可能被摊薄。

这就是 JIT 的基本思想。

### **2. 什么是热点代码（Hot Code）？**

热点代码指的是程序中被频繁执行的代码。
```js
function add(a, b) {
    return a + b;
}

for (let i = 0; i < 1000000; i++) {
    add(i, i + 1);
}
```

add()重复调用。引擎可通过运行时收集的信息判断它是否值得进行更高层次的编译优化。
注意：
>不是只有循环内部的代码才可能成为热点，频繁调用的函数同样可能成为热点。

### **3. V8 的多层编译架构**

V8 并不是简单地采用：
```js
解释执行 → JIT 编译
```
而是采用多层执行架构。
![](assets/JS编译原理-5.png)
#### **① Ignition：解释器**

负责：
- AST 转换为字节码。
- 执行字节码。
- 收集运行时类型反馈。
#### **② Sparkplug：基线编译器**

Sparkplug 是 V8 引入的基线编译器。它的特点：

- 编译速度快。
- 直接将 Ignition 字节码转换成机器码。
- 不进行复杂的高级优化。
- 减少解释器执行字节码时的调度开销。

可以理解为：Ignition 负责快速启动，Sparkplug 负责快速生成机器码。

#### **③ Maglev：中层优化编译器**

Maglev 是介于 Sparkplug 和 TurboFan 之间的优化编译器。它能够利用之前收集的运行时反馈，进行更加深入的优化。
例如：
- 推断常见数据类型。
- 优化对象属性访问。
- 消除部分不必要的操作。
- 内联部分函数调用。

#### **④ TurboFan / Turboshaft：高层优化编译器**

这是 V8 的高层优化编译体系。它可以执行更加复杂的优化，例如：
- 函数内联（Inlining）。
- 常量折叠（Constant Folding）。
- 死代码消除（Dead Code Elimination）。
- 公共子表达式消除。
- 类型特化。
- 控制流和数据流优化。

补充一个版本细节：TurboFan 是传统的高层优化编译器，而 Turboshaft 是 V8 正在采用的新一代中间表示和编译基础设施。不要把二者简单理解成完全独立、固定顺序的两个执行层。

以上架构可以参考 V8 官方执行流水线文档：
[[https://chromium.googlesource.com/v8/v8/%2B/9b369f97c824958e7c821c1f0fccaebe0a7562f0/docs/overview.md?utm_source=chatgpt.com]]

## **第七阶段：运行时反馈与优化机制**

为什么 JavaScript 引擎能够对动态类型代码进行优化？
关键就在于：**运行时反馈（Runtime Feedback）。**
### **1. 什么是类型反馈？**
```js
function add(a, b) {
    return a + b;
}

add(10, 20);
add(30, 40);
add(50, 60);
```
执行过程中，引擎发现：
```js
a：数字
b：数字
```

而且多次调用都是数字。于是，引擎可以推测：这个函数很可能经常处理数字。
因此，可以针对数字加法生成更高效的机器码。
### **2. 类型特化（Type Specialization）**
```js
function multiply(a, b) {
    return a * b;
}
```
如果引擎观察到：
```js
multiply(10, 20);
multiply(30, 40);
multiply(50, 60);
```

那么它可能针对数字类型进行优化。原本的 JavaScript 运算需要遵循动态类型规则。
优化后，如果运行时检查确认操作数符合预期，就可以采用更直接的数值运算路径。
注意：不是说 JavaScript 永远把a\b固定为数字，而是编译器基于观察结果作出的优化假设。

### **3. 隐藏类（Hidden Class）**
```js
const user = {
    name: "Tom",
    age: 20
};

console.log(user.name);
```

JavaScript 对象允许动态增加、删除属性。那么，引擎怎么快速找到 `user.name` 呢？
V8 会使用一种叫作 Hidden Class（隐藏类，也称 Map）的内部结构来描述对象的属性布局。
```js
const user1 = {
    name: "Tom",
    age: 20
};

const user2 = {
    name: "Jack",
    age: 25
};
```
这两个对象以相同的属性添加顺序创建，通常可以共享相同的隐藏类。
![](assets/JS编译原理-6.png)

这样，引擎就有机会利用固定的对象结构优化属性访问。
但如果对象的属性添加顺序不同：
```js
const user1 = {
    name: "Tom",
    age: 20
};

const user2 = {
    age: 25,
    name: "Jack"
};
```
它们通常会拥有不同的隐藏类。这就是为什么在某些性能敏感的场景下，保持对象结构相对稳定会有帮助。
### **4. 内联缓存（Inline Cache，IC）**
```js
function getName(user) {
    return user.name;
}
```
如果反复传入结构相同的对象：
```js
getName({ name: "Tom", age: 20 });
getName({ name: "Jack", age: 25 });
```
引擎可以记住这个属性访问点经常遇到的对象结构。下次访问时，就可以根据已经记录的结构信息快速判断如何读取属性。这就是内联缓存的基本思想。

可以理解为：**引擎把之前遇到过的属性访问情况记录下来，避免每次都从头处理。**

### **5. 反优化（Deoptimization）**

这也是 JIT 编译必须解决的问题。
```js
function add(a, b) {
    return a + b;
}

for (let i = 0; i < 100000; i++) {
    add(i, i + 1);
}
```
引擎发现：
```js
a 是数字
b 是数字
```
于是针对数字加法进行优化。但是，突然出现：
```js
add("Hello", "World");
```
这时：
```js
"Hello" + "World"
```
得到的是：
```js
HelloWorld
```
之前针对数字类型生成的优化代码可能不再适用。
这时引擎可能执行：**Deoptimization（反优化）。** 
也就是从优化后的机器码退回到较低层级的执行方式，恢复正确的语言语义。
之后引擎还可以根据新的运行情况重新收集反馈，并决定是否再次优化。
![](assets/JS编译原理-7.png)

JIT 优化不是简单地把代码翻译成机器码，而是基于运行时观察结果==作出假设==，并在假设失效时保证程序仍然符合 JavaScript 的语义。
# 三、编译原理与 JavaScript 内存、执行上下文的关系
三个重要概念：
1. 执行上下文（Execution Context）。
2. 调用栈（Call Stack）。
3. 堆内存（Heap）。
## **1. 执行上下文是什么？**
```js
const name = "Tom";

function sayHello() {
    const message = "Hello " + name;
    console.log(message);
}

sayHello();
```
执行这段代码时，会涉及不同的执行上下文。主要包括：
- 全局执行上下文。
- 函数执行上下文。
- Eval 执行上下文（较少使用）。

每个执行上下文都会维护执行所需的信息，例如当前执行的代码、变量绑定、`this` 等。

## **2. 调用栈是什么？**
```js
function a() {
    b();
}

function b() {
    c();
}

function c() {
    console.log("Hello");
}

a();
```
执行过程：
```js
调用 a()
    调用 b()
        调用 c()
            console.log("Hello")
        c() 执行结束
    b() 执行结束
a() 执行结束
```

调用栈变化：
![](assets/JS编译原理-8.png)
## **3. 堆内存是什么？**
```js
const user = {
    name: "Tom",
    age: 20
};
```

这里创建了一个对象。对象通常存放在堆内存中，变量绑定则保存着访问该对象所需的引用信息。
![](assets/JS编译原理-9.png)
## **4. 编译原理与执行上下文有什么关系？**

| 编译阶段   | 执行阶段      |
| ------ | --------- |
| 识别变量声明 | 创建变量绑定    |
| 分析作用域  | 根据作用域访问变量 |
| 解析函数结构 | 创建函数执行上下文 |
| 生成字节码  | 解释器执行字节码  |
| 优化函数代码 | 执行优化后的机器码 |
特别注意：**编译阶段负责准备可执行代码，执行阶段负责按照语言规则运行代码。**
二者不是完全割裂的，因为现代引擎会在运行过程中继续编译和优化。

# 四、编译原理与浏览器、Node.js 的关系
## **1. 浏览器中 JavaScript 的运行**

浏览器运行 JavaScript，需要两个部分协作：
- JavaScript 引擎：负责 JavaScript 代码的解析、编译和执行。
- 宿主环境：提供 DOM、定时器、网络请求、事件等功能。

例如：
```js
document.querySelector("#app");
```
这里：
- `document` 不是 JavaScript 核心语言自己提供的普通全局变量。
- 它是浏览器提供的 DOM API。
- JavaScript 引擎通过宿主环境提供的接口访问它。
## **2. Node.js 中 JavaScript 的运行**

Node.js 同样使用 V8，但宿主环境不同。
例如：
```js
const fs = require("node:fs");

fs.readFile("test.txt", "utf8", (err, data) => {
    console.log(data);
});
```

这里的 `require`、`fs` 等能力由 Node.js 运行环境提供。

|功能|浏览器|Node.js|
|---|---|---|
|JavaScript 引擎|V8 等|V8|
|DOM|有|默认没有|
|文件系统 API|没有通用本地文件访问权限|有|
|定时器|有|有|
|网络 API|浏览器提供|Node.js 提供相应 API|
|事件循环|浏览器宿主机制|Node.js 与 libuv 等协作|

MDN 对引擎和宿主环境的区别，以及执行上下文、调用栈、任务队列有很好的解释：
[[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Execution_model?utm_source=chatgpt.com]]

# 五、JavaScript 编译过程中常见的错误类型
## **1. 词法错误（Lexical Error）**
代码中的字符不符合词法规则。例如：
```js
const a = @;
```
这里的 `@` 不能作为这个位置的合法表达式。
## **2. 语法错误（Syntax Error）**
Token 本身可以识别，但是组织方式不符合 JavaScript 语法。例如：
```js
const a = ;
```
赋值运算符后面缺少表达式。
再例如：
```js
function add(a, b {
    return a + b;
}
```
函数参数列表缺少右括号。
## **3. 运行时错误（Runtime Error）**
代码通过了解析，但执行时出现错误。例如：
```js
const user = null;

console.log(user.name);
```
执行时出现：
```js
TypeError: Cannot read properties of null
```
## **4. 逻辑错误（Logical Error）**
代码可以正常解析，也可以正常执行，但结果不符合预期。例如：
```js
function add(a, b) {
    return a - b;
}

console.log(add(10, 20));
```
输出：
```js
-10
```
没有报错，但是程序逻辑错误。

|错误类型|发生阶段|示例|
|---|---|---|
|词法错误|词法分析|非法字符|
|语法错误|语法分析|缺少括号|
|语义相关错误|静态检查或执行时|未定义变量|
|运行时错误|执行阶段|null.name|
|逻辑错误|程序执行后|加法写成减法|

# 六、JavaScript 编译和 Babel 
## 1. Babel 是什么？
Babel 是一个 JavaScript 编译器，主要用于将较新的 JavaScript 语法转换为目标环境能够理解的 JavaScript 代码。例如：
```js
const add = (a, b) => a + b;
```
经过 Babel 转换后，可能变成：
```js
var add = function(a, b) {
    return a + b;
};
```
这叫作语法转换（Transpilation）。
## **2. Babel 和 V8 的区别**

| 比较     | Babel      | V8            |
| ------ | ---------- | ------------- |
| 主要目的   | 转换源代码      | 执行 JavaScript |
| 处理对象   | JS 源代码     | JS 源代码及内部表示   |
| 主要输出   | 转换后的 JS 代码 | 字节码、机器码等      |
| 主要使用阶段 | 开发构建阶段     | 程序运行阶段        |
| 典型用途   | 兼容旧浏览器     | 执行 JS 程序      |

使用 Vue3 开发项目，构建过程：
![](assets/JS编译原理-10.png)

Note：
- TypeScript 编译器主要负责类型检查及 TypeScript 到 JavaScript 的转换。
- Babel 主要负责 JavaScript 语法转换及相关插件处理。
- Vite 是开发与构建工具，不等于 JavaScript 引擎。
- V8 才是实际执行 JavaScript 的引擎。