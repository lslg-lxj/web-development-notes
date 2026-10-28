---
created: 2026-10-26
type: knowledge
status: learning
tags:
  - programming
---


# async/await
## 1.JavaScript异步处理方案：[Generator](Generator.md)
JavaScript 经常需要执行一些不能立即获得结果的任务，例如：

- 向服务器请求数据；
- 读取文件；
- 查询数据库；
- 等待定时器；
- 读取其他异步资源。

假设一个请求需要 2 秒才能完成。
```js
const result = getData();
console.log(result);
```
如果 `getData()` 返回 Promise，那么 `result` 得到的是 Promise 对象，而不是 2 秒后才会到达的数据。我们需要一种机制，既不阻塞整个 JavaScript 线程，又能让代码方便地处理未来才会得到的结果。
## 2. async
async/await是基于 Promise 的异步编程语法，可以用同步代码的方式编写异步逻辑。
- `async`：声明一个异步函数，让函数调用始终返回 Promise。
- `await`：等待一个表达式的结果，并暂停当前异步函数后续代码的执行，直到该结果可用。
例如：
```js
async function test() {
  const result = await Promise.resolve(100);
  console.log(result);
}

test();
```
输出：
```js
100
```

这里，`Promise.resolve(100)` 创建了一个已经成功兑现的 Promise，`await` 取出它的结果 `100`，然后把结果赋值给 `result`。
### 1. async 的基本语法
![](assets/ansyc_await.png)

这里的 `async` 放在函数声明前面，表示这是一个异步函数。
### 2. async 函数的返回值规则
==调用 async 函数，返回值始终是 Promise。==

**情况一：返回普通值**
![](assets/ansyc_await-1.png)


**情况二：没有写 return**
函数正常结束后，返回的 Promise 会以 `undefined` 成功兑现。
![](assets/ansyc_await-2.png)
**情况三：返回一个 Promise**
async 函数返回的 Promise 会采用这个 Promise 的最终状态与结果。
![](assets/ansyc_await-3.png)


**Note** :`async` 函数返回 Promise，不意味着它内部的每条语句都会自动变成异步任务。函数体在调用时仍然会立即开始执行，直到正常结束、抛出异常，或者执行到第一个尚未完成的 `await`。

**情况四：返回一个thenable对象**
![](assets/ansyc_await-4.png)
### 3. async 函数抛出异常
异步函数执行过程中出现异常，异步函数会返回一个状态为rejected的Promise对象
这个异常不会立刻被浏览器捕获，而是会被Promise对象的catch方法捕获
![](assets/ansyc_await-6.png)
![](assets/ansyc_await-7.png)
![](assets/ansyc_await-5.png)

虽然函数内部使用的是 `throw`，但调用者拿到的是一个被拒绝的 Promise。
这意味着可以使用：test().catch(...);
也可以在另一个 async 函数中使用 `try...catch` 等待和捕获错误。

## 3. await
await关键字只能在异步函数中使用
### 1.基本语法：
```js
const result = await 表达式;
```
可以先将它理解为：
> 等待 表达式 的最终结果，然后将成功结果交给 `result`。

> [!NOTE]
> 通常情况下，await关键字后面跟随的是一个Promise对象
> await关键字会让异步函数暂停执行，等待Promise对象的状态变为fulfilled或rejected
![](assets/async_await-01.gif)
### 2. await 执行过程
根据截图，可以把代码整理成下面这样：
```js
function requestData(url) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(url + '请求数据成功');
      // reject(url + '请求数据失败');
    }, 5000);
  });
}

async function testAwait() {
  console.log('test函数开始执行');

  const res1 = await requestData('test1');

  console.log('111111111');
  console.log('res1:', res1);

  const res2 = await requestData('test2');

  console.log('222222222');
  console.log('res2:', res2);

  console.log('test函数执行结束');
}

testAwait();
```
上面的gif展示的执行过程：
**第一步：调用 testAwait()**

进入异步函数后，首先执行：
```js
console.log('test函数开始执行');
```
因此，控制台立即输出：
```js
test函数开始执行
```

为什么立即输出？
>因为 `async` 并不意味着整个函数一开始就异步执行。调用 `testAwait()` 时，函数体会立即开始运行，直到遇到第一个需要等待的 `await`。

**第二步：执行第一次 await**
```js
const res1 = await requestData('test1');
```
先拆解里面的 `requestData()`。
1. 创建 Promise
2. 启动定时器
3. await 暂停当前异步函数

第一次请求尚未完成：所以 `testAwait()` 暂停在这里。

**Note:** 暂停的是 `testAwait()` 后续代码的执行，不是整个 JavaScript 程序。

此时下面的代码都还不会执行：

**第三步：5 秒后，第一次请求完成**

大约 5 秒后，定时器回调执行：
```js
resolve(url + '请求数据成功');
```
Promise 成功兑现，结果为：
```js
test1请求数据成功
```
接下来，`await` 获取这个结果，并将它赋值给 `res1`：
```js
const res1 = 'test1请求数据成功';
```

然后，`testAwait()` 恢复执行。
于是接下来两条日志依次输出：
```js
111111111
res1: test1请求数据成功
```
**第四步：执行第二次 await**
```js
const res2 = await requestData('test2');
```

这与第一次请求的原理完全相同。只不过这一次传入的参数变成了：'test2'
第二次请求会创建一个新的 Promise，并启动一个新的 5 秒定时器。
在第二次请求完成之前，下面的代码不会执行

大约再过 5 秒，定时器执行：
```js
resolve('test2请求数据成功');
```
于是：
```js
const res2 = 'test2请求数据成功';
```
异步函数恢复执行，输出：
```js
222222222
res2: test2请求数据成功
test函数执行结束
```
### 3.await等待时间
上面的代码执行过程中，两次请求是顺序执行的。
```js
const res1 = await requestData('test1');
const res2 = await requestData('test2');
```
第二次请求必须等第一次请求完成后才会开始。
请求 1：约 5 秒
请求 2：约 5 秒
总耗时：约 5 + 5 = 10 秒。

如果两个请求互不依赖，可以使用Promise.all()统一等待：
```js
async function main() {
  const promiseA = delay();
  const promiseB = delay();

  const [a, b] = await Promise.all([
    promiseA,
    promiseB
  ]);

  console.log(a, b);
}
```

这时两个定时器会几乎同时启动，总耗时通常约为 5 秒，而不是 10 秒。

但是如果第二次请求必须使用第一次请求的结果，就不能随意并发执行。

最后记住：`await` 不会让整个程序停下来，而是让当前异步函数在这里等待结果。结果到达后，函数再从暂停的位置继续执行。

### 4. await 遇到失败的 Promise 
![](assets/ansyc_await-8.png)

当 `await` 等待的 Promise 被拒绝时，`await` 会在当前函数中抛出对应的异常。
如果没有在函数内部捕获，async 函数就会异常结束，返回一个被拒绝的 Promise。

这与普通代码中的 `throw` 相似。
因此，可以使用 `try...catch` 处理错误。

