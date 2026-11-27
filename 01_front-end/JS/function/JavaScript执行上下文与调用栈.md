---
created: 2026-11-27
type: knowledge
status: learning
tags:
  - programming
---
[JS编译原理](JS编译原理.md)：
```
JavaScript 源代码
      ↓
	词法分析
      ↓
	语法分析
      ↓
	 AST
      ↓
  字节码生成
      ↓
解释执行 / JIT 优化
```
**Q：JavaScript 引擎生成了可执行代码之后，如何运行这些代码的？**
```js
const name = "Tom";

function sayHello() {
    const message = "Hello " + name;
    console.log(message);
}

sayHello();
```
当 JavaScript 引擎执行这段代码时：
- `name` 存储在哪里？
- `sayHello` 函数是如何被调用的？
- 函数内部为什么能够访问外部的 `name`？
- 函数执行时，变量是如何管理的？
- 一个函数调用另一个函数时，引擎如何记录执行位置？
- 函数执行结束后，它的执行环境如何处理？

两个核心概念：
1. **执行上下文（Execution Context）**
2. **调用栈（Call Stack）**
# 一、执行上下文（Execution Context）
```js
const a = 10;

function add(x, y) {
    const result = x + y;
    return result;
}

const sum = add(20, 30);
```
JavaScript 引擎执行这段代码时，需要知道：
- 当前正在执行哪一段代码？
- 当前有哪些变量？
- 每个变量对应什么值？
- 当前函数的 `this` 指向哪里？
- 如果遇到函数调用，应该从哪里继续执行？

引擎需要一个机制来管理这些信息。这个机制就是执行上下文。

## 1.执行上下文的定义

执行上下文（Execution Context）是 JS引擎执行代码时所使用的一种内部运行环境。
它记录了当前代码执行所需要的信息。
可以理解为：**执行上下文就是 JavaScript 代码运行时的工作环境。**
```js
const name = "Tom";

function sayHello() {
    const message = "Hello";
    console.log(message);
}

sayHello();
```
这里涉及：
- 全局代码的执行环境。
- `sayHello()` 函数内部的执行环境。
它们对应不同的执行上下文。

## 2. JavaScript中的执行上下文

| 类型                   | 说明                  |
| :------------------- | ------------------- |
| 全局执行上下文（Global EC）   | 执行全局代码时创建           |
| 函数执行上下文（Function EC） | 每次调用函数时创建           |
| Eval 执行上下文           | 执行 `eval()` 中的代码时涉及 |
### **① 全局执行上下文**
当 JavaScript 程序开始执行时，会建立全局执行上下文。
```js
const name = "Tom";

function hello() {
    console.log("Hello");
}

console.log(name);
```

这段代码最外层的代码属于全局代码。引擎需要建立全局执行上下文来管理它的执行。
在浏览器中，全局环境与全局对象、全局 `this` 等机制有关；
在 Node.js 中，顶层代码的环境规则与浏览器脚本不同，不能直接把两者混为一谈。
### **② 函数执行上下文**
每当函数被调用时，就会创建一个新的函数执行上下文。
```js
function add(a, b) {
    const result = a + b;
    return result;
}

add(10, 20);
add(30, 40);
```
这里调用了两次 `add()`。因此会产生两次独立的函数执行上下文。
![](assets/JavaScript执行上下文与调用栈.png)
**Note:** 函数定义时不会因为定义本身就创建一个普通函数执行上下文；函数真正被调用时，才会创建对应的函数执行上下文。
## 3.执行上下文内部
核心概念：
- Variable Environment（变量环境）
- Lexical Environment（词法环境）
- This Binding（this 绑定）
- Environment Record（环境记录）
- Outer Environment Reference（外部环境引用）
![](assets/JavaScript执行上下文与调用栈-1.png)

Note：这里使用的是 ECMAScript 规范中的概念模型。现代 JavaScript 引擎可能采用不同的内部数据结构和优化方式实现这些功能。
### **① 词法环境（Lexical Environment）**
词法环境是 JavaScript 管理标识符与变量绑定的重要机制。
**词法环境负责记录当前作用域中可以访问的变量、函数等标识符。**
```js
const name = "Tom";
let age = 20;

function sayHello() {
    const message = "Hello";
}
```
全局环境中存在：
```text
name → "Tom"
age  → 20
sayHello → 函数对象
```
当执行 `sayHello()` 时，会创建函数对应的局部环境，其中存在：
```text
message → "Hello"
```
因此，局部环境与全局环境并不相同。
### **② Environment Record（环境记录）**
环境记录是词法环境的重要组成部分。它负责记录标识符和对应的绑定。
```js
const username = "Alice";
let age = 18;

function test() {
    const score = 100;
}
```
![](assets/JavaScript执行上下文与调用栈-2.png)
ECMAScript 中存在不同类型的环境记录，例如：
- Declarative Environment Record：声明式环境记录。
- Object Environment Record：对象式环境记录。
- Function Environment Record：函数环境记录。
- Global Environment Record：全局环境记录。
它们的具体行为有所区别。
### **③ Outer Environment Reference**
它决定了 JavaScript 如何访问外部作用域中的变量。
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
当 `inner()` 执行时，它自己的环境中有：c → 300
但是，没有：a b

它会根据外部环境引用查找。
![](assets/JavaScript执行上下文与调用栈-3.png)
这是作用域链的基础。

Note:外部环境引用==依据函数定义时==的词法位置建立，而不是依据函数调用时的位置决定。
# 二、执行上下文的创建与执行
**Q:JavaScript 引擎什么时候创建变量？变量什么时候获得具体的值？**
两个重要的阶段：
1. 创建阶段（Creation Phase）
2. 执行阶段（Execution Phase）
## **1. 创建阶段（Creation Phase）**
当 JS 准备执行一段代码时，会先建立对应的执行上下文，并完成必要的环境初始化。
创建阶段主要任务：
- 创建词法环境。
- 创建变量环境。
- 建立标识符绑定。
- 确定相应的 `this` 绑定（适用于需要进行 this 绑定的执行上下文）。
```js
var name = "Tom";

function sayHello() {
    var message = "Hello";
    console.log(message);
}
```
在全局代码执行之前，引擎需要处理其中的声明。
![](assets/JavaScript执行上下文与调用栈-4.png)
特别注意：`var`、`let`、`const` 和函数声明的初始化规则并不相同。
## 2. 执行阶段（Execution Phase）
创建阶段完成之后，JavaScript 开始逐行执行代码。
```js
var name = "Tom";

function sayHello() {
    var message = "Hello";
    console.log(message);
}

sayHello();
```
执行过程：
**第一步：** var name = "Tom";
将 `name` 赋值为 `"Tom"`。

**第二步：**
```js
function sayHello() {
    // ...
}
```
函数声明本身在创建阶段已经完成相应的绑定，这里不需要再像普通赋值表达式那样执行一次函数创建。

**第三步：** sayHello();
调用函数，创建新的函数执行上下文。

**第四步：** var message = "Hello";
进入函数内部，执行赋值。

**第五步：** console.log(message);
输出：Hello

创建阶段负责准备执行环境，执行阶段负责真正执行代码。
# **三、变量提升（Hoisting）
## 1. var 的变量提升
```js
console.log(a);

var a = 10;

console.log(a);
```
output：
```
undefined
10
```
第一次输出不报错？
 `var` 声明的变量在相关环境建立时就会创建绑定，并初始化为 `undefined`。

执行过程：
![](assets/JavaScript执行上下文与调用栈-5.png)
## 2. let 和 const 的变量提升
```js
console.log(a);

let a = 10;
```
运行结果：
```text
ReferenceError
```
 let声明的变量同样会在相关词法环境建立时创建绑定，但是在执行到声明之前，它并没有完成初始化。这个阶段称为：**暂时性死区（Temporal Dead Zone，TDZ）。**
```js
{
    // 暂时性死区开始

    console.log(a); // ReferenceError

    let a = 10;

    // 暂时性死区结束
}
```
注意：TDZ 不是说变量不存在，而是变量绑定已经存在，但尚未初始化，不能访问。
## 3. var、let、const 的区别

| 对比              | var         | let  | const |
| --------------- | ----------- | ---- | ----- |
| 创建绑定            | 是           | 是    | 是     |
| 创建时初始化          | `undefined` | 未初始化 | 未初始化  |
| 暂时性死区           | 无           | 有    | 有     |
| 是否允许重复声明（同一作用域） | 允许部分情况      | 不允许  | 不允许   |
| 是否允许重新赋值        | 允许          | 允许   | 不允许   |
## 4. 函数声明提升
```js
sayHello();

function sayHello() {
    console.log("Hello JavaScript");
}
```
output：
```text
Hello JavaScript
```
可以在函数声明之前调用？
因为函数声明对应的函数对象会在相应的环境初始化过程中建立绑定。

可以理解为：
```js
function sayHello() {
    console.log("Hello JavaScript");
}

sayHello();
```
**Note：** 函数表达式不具有完全相同的提升行为。
```js
sayHello();

var sayHello = function () {
    console.log("Hello");
};
```
运行结果：
```text
TypeError: sayHello is not a function
```
因为创建阶段：var sayHello;对应的值是 `undefined`，而不是函数对象。

**变量提升不是代码文本移动，而是执行上下文创建过程中对声明绑定进行处理的结果。**
# 四、调用栈（Call Stack）
Question：假设函数 A 调用函数 B，函数 B 又调用函数 C。当 C 执行完成之后，JavaScript 引擎如何知道应该回到 B 的什么位置继续执行？
## 1. 调用栈
调用栈（Call Stack）是 JavaScript 引擎管理函数调用过程的一种重要机制。
它具有一个特点：**后进先出（LIFO，Last In First Out）。**

即：
- 最后进入调用栈的函数，最先执行结束。
- 最先进入调用栈的函数，最后执行结束。
```js
function a() {
    console.log("执行 a");
}

function b() {
    console.log("执行 b");
}

a();
b();
```
执行过程：
```text
执行全局代码
    ↓
调用 a()
    ↓
a() 执行结束
    ↓
调用 b()
    ↓
b() 执行结束
    ↓
全局代码执行结束
```
## 2. 调用栈的结构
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
执行到 `c()` 内部时，调用栈可以简化为：
![](assets/JavaScript执行上下文与调用栈-6.png)

**第一步：执行全局代码**
调用栈：
![](assets/JavaScript执行上下文与调用栈-7.png)

**第二步：调用 a()**
创建 `a()` 对应的函数执行上下文。
![](assets/JavaScript执行上下文与调用栈-8.png)

**第三步：a() 调用 b()**
此时创建 `b()` 对应的执行上下文。
![](assets/JavaScript执行上下文与调用栈-9.png)

**第四步：b() 调用c()**
此时创建 `c()` 对应的执行上下文。
![](assets/JavaScript执行上下文与调用栈-10.png)

**第五步：执行c**
`c()` 从调用栈中退出。
![](assets/JavaScript执行上下文与调用栈-11.png)

**第六步：执行b()**
`b()` 退出调用栈。
![](assets/JavaScript执行上下文与调用栈-12.png)

**第七步：执行a()**
`a()` 退出调用栈。
![](assets/JavaScript执行上下文与调用栈-13.png)
最后，全局代码执行完成。

**Q：为什么函数结束后可以回到原来的位置？**
因为函数调用过程中，引擎需要保留恢复执行所需要的信息。

执行 `b()` 之前，`a()` 的执行状态需要保留。
当 `b()` 返回后，引擎才能从 `a()` 中调用 `b()` 后面的语句继续执行。

在底层，这涉及调用帧、返回地址、寄存器状态等信息。
**调用栈不仅记录当前有哪些函数正在执行，也帮助引擎管理函数调用与返回过程。**
## 3.栈溢出
运行报错：Maximum call stack size exceeded
```js
function count(n) {
    if (n === 0) {
        return;
    }
    console.log(n);
    count(n - 1);
}

count(3);
```
输出：
```text
3
2
1
```
这里 `count()` 不断调用自身。这个过程就叫递归。
递归就是函数在自己的执行过程中再次调用自己。
![](assets/JavaScript执行上下文与调用栈-14.png)
```js
function test() {
    test();
}

test();
```
函数一直调用自身，没有任何终止条件。调用栈会不断增长：
```text
test()
test()
test()
test()
test()
...
```
最终超出引擎能够支持的调用栈限制。浏览器或 Node.js 中通常会出现：
```text
RangeError: Maximum call stack size exceeded
```
这就是栈溢出（Stack Overflow）。

 **避免栈溢出:**
1.为递归设置明确的终止条件：
```js
function factorial(n) {
    if (n <= 1) {
        return 1;
    }

    return n * factorial(n - 1);
}

console.log(factorial(5));
```
2.对于递归深度很大的问题，可以考虑使用循环：
```js
function factorial(n) {
    let result = 1;

    for (let i = 2; i <= n; i++) {
        result *= i;
    }

    return result;
}

console.log(factorial(5));
```
补充：尾调用优化（Tail Call Optimization）。
理论上，如果函数最后一步只是调用另一个函数，可以在某些实现条件下复用当前调用帧。

但不要认为普通 JavaScript 递归会自动进行尾调用优化。ECMAScript 对严格模式尾调用有相关规范要求，但现代主流引擎并没有普遍实现可依赖的尾调用优化。
# 五、this,Javascript,执行上下文,调用栈
## 1.执行上下文与调用栈的关系

|执行上下文|调用栈|
|---|---|
|描述代码执行所需的环境|管理函数调用的嵌套顺序|
|包含变量绑定等执行信息|保存函数调用所需的状态|
|每次函数调用创建新的函数执行上下文|函数调用时对应的执行帧进入调用栈|
|负责解释当前代码的执行环境|负责函数调用和返回的管理|
**执行上下文是函数运行的环境，调用栈是管理函数调用顺序的结构。**
## 2.this 与执行上下文的关系
this 是执行上下文中的重要信息
`this` 的指向取决于函数的调用方式，以及函数本身的类型。
参考：[this](this.md)
不能简单地说 this 就是词法环境中的一个普通变量,因为 `this` 有专门的绑定规则。
## 3.执行上下文与异步 JavaScript 的关系
```js
console.log("开始");

setTimeout(() => {
    console.log("定时器执行");
}, 0);

console.log("结束");
```
output：
```
开始
结束
定时器执行
```
因为 JavaScript 并不是遇到异步任务就立即暂停当前执行上下文。
**1. 同步代码执行**
console.log("开始");
接着：
```js
setTimeout(() => {
    console.log("定时器执行");
}, 0);
```
浏览器宿主环境接收定时器请求，计时器回调将在满足调度条件后进入任务队列。
当前 JavaScript 执行继续。
```js
console.log("结束");
```
**2. 异步回调进入调用栈**
当前同步代码执行完毕后，浏览器事件循环在合适的时机安排定时器回调执行。
这时回调函数被调用，创建对应的函数执行上下文。
![](assets/JavaScript执行上下文与调用栈-15.png)

**异步回调并不是一直停留在原来的函数执行上下文中等待。**
回调被调度执行时，会建立相应的函数执行上下文。

含Promise的异步代码：
```js
console.log("开始");

Promise.resolve().then(() => {
    console.log("Promise 回调");
});

console.log("结束");
```
执行流程：
1. `console.log("开始")` 同步执行。
2. `then()` 注册回调。
3. Promise 已经 fulfilled，因此对应的 reaction job 被安排到微任务队列。
4. 同步代码继续执行。
5. `console.log("结束")` 执行。
6. 当前同步执行栈清空后，事件循环处理微任务。
7. Promise 回调进入调用栈执行。

|概念|负责什么|
|---|---|
|执行上下文|管理当前代码执行环境|
|调用栈|管理函数调用和返回|
|任务队列|保存等待调度的任务|
|微任务队列|保存等待执行的微任务|
|事件循环|协调任务的调度与执行|
# 总结易错点
1. **函数定义和函数调用有什么区别？**
定义函数主要是创建函数对象及其相关信息；调用函数才会创建对应的函数执行上下文。
2. **变量提升是不是代码移动？**
 不是。它是声明绑定在环境初始化过程中的处理结果。
3. **let 声明的变量是否会提升？**
会建立绑定，但在初始化之前处于暂时性死区，不能访问。
4. **调用栈和作用域链有什么区别？**
调用栈管理函数调用顺序，作用域链负责标识符查找。
5. **函数执行结束后，局部变量一定被销毁吗？**
不一定。如果局部环境仍然被闭包等机制引用，它仍可能继续存活。
