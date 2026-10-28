---
created: 2026-10-16
type: knowledge
status: learning
tags:
  - Generator
---

# 一、生成器
## 1.什么是生成器
生成器是ES6中新增的一种函数控制，使用的方案，它可以让我们更加灵活的控制函数什么时候继续执行，暂停执行等

生成器也是一个函数，但是和普通函数有一些区别：
1. 生成器函数需要在function的后面加一个符号：*
2. 生成器函数可以通过yield关键字来控制函数的执行流程
3. 生成器函数的返回值是一个Generator（生成器）
		>生成器事实上是一种特殊的迭代器
![](assets/Generator.png)

区分yield和return 

![](assets/Generator-1.png)

函数执行过程中传参
![](assets/Generator-2.png)

Note：第一次执行传参直接传给函数

生成器提前结束：.return()方法
![](assets/Generator-3.png)

抛异常结束，浏览器直接报错
抛出异常后可以在生成器函数中捕获异常，但在catch语句中不能继续使用yield新的值，但在catch语句外可以使用yield继续函数的执行
![](assets/Generator-4.png)

## 2.生成器应用场景
```js
// 生成器应用场景
// 应用1.优化迭代器

const names = ['abc', 'cba', 'nba', 'nba', 'nba', 'nba', 'nba', 'nba', 'nba', 'nba'];
const nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];

// 传统迭代器
// function createIterator(arr) {
//   let index = 0;
//   return {
//     next() {
//       if (index < arr.length) {
//         return { value: arr[index++], done: false };
//       } else {
//         return { value: undefined, done: true };
//       }
//     }
//   };
// }

// 生成器是特殊的迭代器
// 用生成器函数重构迭代器
function* createIterator(arr) {
	// 每次yield返回arr[i]之后，代码暂停执行	
	// for (let i = 0; i < arr.length; i++) {	
	//   yield arr[i];	
	// }	
	// return undefined;

	// yield语法糖	
	// yield* 依次迭代这个可迭代对象，并返回每次迭代的值
	yield* arr;
}

const nameIterator = createIterator(names);
console.log(nameIterator);
console.log(nameIterator.next());
console.log(nameIterator.next());
console.log(nameIterator.next());
console.log(nameIterator.next());

// 应用2：用生成器函数生成某个范围的值
function* generateRange(start, end) {
	for (let i = start; i <= end; i++) {	
	  yield i;	
	}
}

const rangeIterator = generateRange(1, 10);
console.log(rangeIterator.next());
console.log(rangeIterator.next());
console.log(rangeIterator.next());


// 应用4：替换类中迭代器的实现
class Person {
	constructor(name, age, height, friends) {
	  this.name = name;
	  this.age = age;
	  this.height = height;
	  this.friends = friends;
	}
	
	// 添加实例方法
	// 条件1：生成器函数
	// 条件2：yield* 可迭代对象
	*[Symbol.iterator]() {
	  // yield* this.friends;
	  // yield* Object.values(this);
	  yield* Object.entries(this);
	}
}
```
# 三、异步处理方案
## 1.回调地狱
![](assets/Generator-5.png)

随着请求数量增加，回调会不断向内嵌套，代码缩进越来越深。
如果还要处理错误、加载状态、请求取消等逻辑，代码会更加难以维护。
这就是==回调地狱（Callback Hell）==。

## 2.解决方案1：Promise 链式调用
![](assets/Generator-6.png)
![](assets/Generator-7.png)
解析：
### 1.返回值
每次的请求返回的是一个新的 Promise，而不是直接返回字符串。
后面的 `.then()` 会等待这个 Promise 成功或失败。

### 2.链式调用
`res2` 并不是第一次请求的结果。
而是第一个 `then()` 返回的 Promise 最终成功时提供的结果。

也就是说：
```js
return requestData(...);
```
相当于告诉 Promise 链：

> 当前步骤还没有完成，先等待这个请求结束，再把它的结果交给下一步。

以上代码的可读性差，我们想要实现以下结构的代码：
![](assets/Generator-8.png)

## 3.解决方案2：生成器
![](assets/Generator-9.png)

生成器函数getData()只定义了生成器的执行逻辑，并不会自动等待 Promise。

它的工作过程是：
1. 第一次 `next()`，生成器执行到第一个 `yield`，返回一个 Promise。
2. 等待这个 Promise 成功。
3. 调用 `next(res1)`，把成功结果传回生成器。
4. 生成器继续执行，直到下一个 `yield`。
5. 重复上述过程。

![](assets/Generator-10.png)
const res1 = yield requestData('url1');
**执行过程**：yield 先把 Promise 交给外部，然后暂停生成器。
![](assets/Generator-11.png)
当外部调用generator.next(res1)时，res1 才会成为上一次 yield 表达式的结果，赋值给生成器内部的 const res1。

Note：Generator 本身并不知道 Promise 什么时候完成。必须由外部代码负责等待 Promise，并在完成后恢复生成器。

Generator调用的作用就是手动协调 Promise 和 Generator。

逐步拆解：

第一次：
generator.next()执行生成器，停在：yield requestData('url1')
generator.next().value 是第一次请求返回的 Promise。

接着：generator.next().value.then((res1) => { // ...});
等待第一次请求成功（resolve才执行then），得到 res1。

第二次：
generator.next(res1)把第一次请求的结果传回生成器。

生成器从第一个 yield 后面继续执行，打印第一次结果，然后执行第二次请求，停在第二个 yield。

因此：generator.next(res1).value是第二次请求的 Promise。

第三次：
generator.next(res2)把第二次请求的结果传回生成器，生成器再执行到第三个 yield，等待第三次请求。

第三次请求成功后，再调用：
generator.next(res3);

生成器继续执行，打印第三次结果，并结束。

## 4.解决方案3：async/await
async/await`是这三种方案中最容易阅读和维护的一种，相当于Generator语法糖`。
![](assets/Generator-12.png)
### 1. async
```js
async function getData() {}
```
`async` 用于声明异步函数。
调用这个函数时，返回一个 Promise。
函数内部可以使用 `await` 等待 Promise 的结果。

### 2. await 
```js
const res1 = await requestData('url1');
```
执行流程：
1. 调用 `requestData('url1')`，得到一个 Promise。
2. 等待 Promise 成功或失败。
3. 如果成功，把成功结果赋值给 `res1`。
4. 继续执行下一行代码。
**Note**：`await` 并不会阻塞整个 JavaScript 线程。它会暂停当前 `async` 函数后续代码的执行，让其他任务有机会运行。

### 3. 为什么三个请求顺序执行
因为第二次请求写在第一次 `await` 之后：
```js
const res1 = await requestData('url1');
const res2 = await requestData('url2' + res1);
```
只有第一次请求成功并获得 `res1` 后，第二次请求才会发起。
第三次请求也是一样。

因此，如果每次请求都需要约 2 秒，三次请求依次执行，整个流程大约需要 6 秒，再加上少量 JavaScript 执行时间。

### 4. async/await 和 Promise 链区别

| 对比      | Promise 链式调用              | async/await              |
| ------- | ------------------------- | ------------------------ |
| 代码形式    | 多个 `.then()`              | 类似同步代码                   |
| 等待下一次请求 | `return requestData(...)` | `await requestData(...)` |
| 结果传递    | 下一个 `then` 的参数            | 赋值给变量                    |
| 错误处理    | `.catch()`                | `try...catch`            |
| 本质      | Promise                   | 仍然基于 Promise             |
`async/await` 并没有取代 Promise。只是让 Promise 的使用方式更加直观。
详细展开[ansyc_await](ansyc_await.md)

