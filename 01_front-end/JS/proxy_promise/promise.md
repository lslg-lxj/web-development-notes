---
created: 2026-10-12
type: knowledge
status: learning
tags:
  - promise
---

Promise的应用：
- **Axios 返回 Promise**
- **Vue3 生命周期大量使用异步 Promise**
- **fetch API 基于 Promise**
- **async/await 本质上也是 Promise 的语法糖**

# 一、Promise 出现的历史背景
## 1. JavaScript 为什么需要异步？
**JavaScript 是单线程语言。** 浏览器中的 JavaScript 代码执行时：
同一时间只能做一件事情。
例如：
```js
console.log("开始");
let result = getData();
console.log(result);
console.log("结束");
```
如果：
```js
getData()
```
需要访问服务器：
```js
浏览器
   |
   请求服务器
   |
 等待返回
```

假设服务器需要 5 秒：
如果 JS 一直等待，整个网页会：
- 卡死
- 无法点击
- 无法滚动

所以 JavaScript 设计了： **异步机制**
例如：
```js
console.log("开始");
setTimeout(()=>{
    console.log("数据返回");
},3000);
console.log("结束");
```
执行顺序：
```js
开始
 |
结束
 |3秒后
数据返回
```
这就是异步。

# 二、早期解决异步的方法：回调函数 Callback
在 Promise 出现之前，JavaScript 使用：==**回调函数**==
例如：
```js
// 异步任务
// 传入一个回调函数 监听异步操作
function exeCode(counter, successCallback, failCallback) {
	// 延迟执行
	setTimeout(() => {
	  console.log('Hello World');
	  console.log('hello Code');
	  
	  if (counter > 0) {
		let total = 0;
		for (let i = 0; i < counter; i++) {
		  total += i;
		}
		console.log(total);
	
		// 执行回调函数
		// 在异步操作完成后调用回调函数
		successCallback(total);
	  } else {
		failCallback(`${counter}<=0，直接返回`);
	  }
	}, 3000);
}	

// 执行异步函数	
exeCode(
	10,
	(value) => {
	  console.log('callback调用，异步函数执行完毕');
	  console.log('异步操作的结果是：', value);
	},
	(error) => {
	  console.log('callback调用，异步函数执行失败');
	  console.log('异步操作的错误是：', error);
	}
);

// ES5之前，处理异步的代码都是这样封装的
```
执行流程：
```js
调用exeCode
↓
执行异步操作
↓
执行callback
↓
处理数据value
```
但随着项目变复杂，出现了一个灾难： ==**回调地狱 Callback Hell**==
例如有以下需求：
1. 登录
2. 获取用户信息
3. 获取订单
4. 获取商品
代码实现：
```js
login(function(user){
    getUserInfo(user,function(info){
        getOrders(info,function(orders){
            getProducts(orders,function(products){
                console.log(products);
            });
        });
    });
});
```
执行流程：
```js
                login
                  |
            getUserInfo
                  |
              getOrders
                  |
            getProducts
```
代码越来越向右缩进：
```js
	回调
	  回调
		回调
		  回调
```

这就是：==Callback Hell（回调地狱==

问题：
1. 可读性差代码难维护。
2. 错误处理困难:每一层都需要：
```js
if(error){...}
```
3. 流程控制困难:同时请求
```js
用户信息
商品列表
订单信息
```
等待全部完成,回调很难写。

# 三、Promise 
## 1. Promise 的概念
Promise ：
英文含义：承诺
意思："我现在不能马上给你结果，但是我保证未来给你一个结果。"

## 2. Promise 本质
Promise 是一个：表示异步操作最终完成或失败的对象。
也就是说：Promise 包装一个异步任务。
结构：
```js
Promise对象
    |
异步任务
    |
未来结果

成功  resolve

失败  reject
```
## 3.Promise 基本结构
```js
function exeCode(counter) {
    // 参数中的回调函数立即执行
    const promise = new Promise((resolve, reject) => {
      // 立即执行
      setTimeout(() => {
        if (counter > 0) {
          let total = 0;
          for (let i = 0; i < counter; i++) {
            total += i;
          }

          // 成功的回调
          resolve(total);
        } else {
          // 失败的回调
          reject(`${counter}<=0，直接返回`);
        }
      }, 3000);

    });

    // 执行完成：返回一个凭证（promise）
    return promise;
  }

  exeCode(10)

    // 成功的监听
    .then((value) => {
      console.log('promise调用，异步函数执行完毕');
      console.log('异步操作的结果是：', value);
    })
    
    // 失败的监听
    .catch((error) => {
      console.log('promise调用，异步函数执行失败');
      console.log('异步操作的错误是：', error);
    });
```

创建 Promise：
```js
const promise = new Promise((resolve,reject)=>{});
```

它接收一个函数：(resolve,reject)=>{}，这个函数叫： ==executor 执行器函数==
>执行new Promise()时，executor 会立即执行。

> [!NOTE]
>Promise 本身不是异步。
> Promise 是管理异步结果的工具。

## 4.Promise 三种状态
```js
	// 创建一个promise
	const promise = new Promise((resolve, reject) => {
	// 立即执行
	// 1.初始状态：待定状态
	console.log('当前处于pending状态');
	
	// 2.执行resolve时，处于fulfilled状态(兑现状态)
	// 调用resolve,then方法中的第一个回调函数就会被调用
	resolve('成功的回调');
	
	// 3.执行reject时，处于rejected状态（拒绝状态）
	// 调用reject,catch方法中的回调函数就会被调用
	reject('失败的回调');
	
	// Note: Promise的状态一旦改变就不能再改变了
	// 状态只能从pending变为fulfilled或者rejected
	});
	
	
	// 监听promise的状态
	promise
		.then((value) => {
			console.log('成功的回调');
		})
	
		.catch((error) => {
			console.log('失败的回调');
		});
```
![promise-1](assets/promise-1.png)

## 5.Promise 模拟网络请求
```js
const request = new Promise((resolve,reject)=>{
    let success=true;
    setTimeout(()=>{
        if(success){
            resolve("服务器返回数据");
        }else{
            reject("服务器错误");
        }
    },2000);
});

request
.then(result=>{
    console.log(result);
})
.catch(error=>{
    console.log(error);
});
```

执行流程：

```js
创建Promise，并立刻执行参数中的回调函数
↓
↓等待2秒
↓
成功
↓
执行then
```
# 四、promise细节
## 1.promise的resolve值
1️⃣resolve的值可以是任意类型的值，包括基本类型、对象、数组、函数等
![promise-2](assets/promise-2.png)

![promise-3](assets/promise-3.png)

2️⃣resolve的值也可以是一个promise对象
**Note**：当前promise对象的状态会跟随传入的promise对象的状态而改变
![promise-4](assets/promise-4.png)        
3️⃣.resolve的值也可以是一个thenable对象（具有then方法的对象）
![promise-5](assets/promise-5.png)
## 2.promise的then方法
![promise-6](assets/promise-6.png)
### 第一部分：Promise 链式调用
```js
const promise = new Promise((resolve, reject) => {
  // 对当前 Promise 对象进行决议
  resolve('异步操作成功的回调');
});

promise
  .then((res) => {
    console.log('第一个then方法', res);
    return '第一个then方法的返回值';
  })
  .then((res) => {
    console.log('第二个then方法', res);
    return '第二个then方法的返回值';
  })
  .then((res) => {
    console.log('第三个then方法', res);
  })
  .catch((err) => {
    console.log('error:', err);
  });
```
### 第二部分：单独给原始 Promise 添加 then
```js
promise.then((res) => {
  console.log('添加第二个then方法', res);
});
```

注意：这里使用的仍然是最初的 `promise`，并不是第一部分中某个 `then()` 返回的新 Promise。
![promise-7](assets/promise-7.png)

**第一步：创建 Promise 并调用 resolve()**
```js
const promise = new Promise((resolve, reject) => {
  resolve('异步操作成功的回调');
});
```
当JavaScript 执行 `new Promise()` 时，传入的执行器函数会立即执行。
因此，执行顺序是：
执行 `new Promise(...)`===>立即执行执行器函数===>调用 `resolve('异步操作成功的回调')`===>Promise 状态变为 fulfilled，成功结果被确定
此时：
- Promise 的状态是 `fulfilled`(已兑现)。
- Promise 保存的成功结果是字符串 `'异步操作成功的回调'`。
- 之后为它注册的成功回调，会以微任务的形式执行。

**Note**：调用 `resolve()` 不会立即执行 `then()` 里的回调， `then()` 的回调会在当前同步代码执行完成后，通过微任务机制执行。

**第二步：第一个 then()**
```js
promise.then((res) => {
  console.log('第一个then方法', res);

  return '第一个then方法的返回值';
});
```

这里的 `res`来自最初调用的：resolve('异步操作成功的回调');
因此，第一个 `then()` 中的 `res` 就是：'异步操作成功的回调'

所以控制台输出：
```js
第一个then方法 异步操作成功的回调
```

这里`return` 并不是直接把字符串返回给整个程序，而是决定 `then()` 所返回的新 Promise 的成功结果。

例如：
```js
// .then方法返回一个promise对象
const p2 = promise.then((res) => {
  return '第一个then方法的返回值';
});
```
此时可以这样理解：
```js
原始 Promise：promise
成功结果：异步操作成功的回调
	      ↓
        then()
          ↓
新 Promise：p2
成功结果：第一个then方法的返回值
```

当下一个 `then()` 执行时，拿到的就不是最初的字符串，而是第一个 `then()` 返回的字符串。

**第三步：第二个 then() 为什么拿到的是另一个值？**
```js
.then((res) => {
  console.log('第二个then方法', res);

  return '第二个then方法的返回值';
})
```

它接收的是紧挨着它前面的 `then()` 所产生的新 Promise 的结果。
```js
return '第一个then方法的返回值';
```
会成为第二个 `then()` 的参数 `res`。
控制台输出：
```js
第二个then方法 第一个then方法的返回值
```
接着，第二个 `then()` 又返回：
```js
'第二个then方法的返回值'
```
这个值就会传给第三个 `then()`。

第三个 `then()` 没有写 `return`：
```js
.then((res) => {
  console.log('第三个then方法', res);
})
```
因此，这个回调返回 `undefined`，对应的新 Promise 也会以 `undefined` 作为成功结果兑现。如果后面还有一个 `then()`，它的参数就会是 `undefined`。

**第四步：为什么单独添加的 then() 先执行？**
```js
promise.then((res) => {
  console.log('添加第二个then方法', res);
});
```
这个新回调直接操作了原始 Promise。

它接收到的仍然是：
```js
'异步操作成功的回调'
```
而不是第一个 `then()` 返回的字符串。

 Promise 的回调会进入微任务队列，并且按照注册顺序安排执行。

代码先注册了链式调用的第一个回调：
```js
promise.then(/* 第一个 then */);
```
接着注册了第二个回调：
```js
promise.then(/* 添加第二个 then 方法 */);
```

两个回调都依赖已经兑现的原始 Promise，所以它们会先后进入微任务队列。

但第一个回调执行完后，它返回的结果还需要传递给下一个 Promise，第二个链式回调要等前面的 Promise 兑现(fullfilled)后才能执行。

> [!NOTE]
> > Promise 链式调用不是把所有 `then()` 回调一次性放进队列，而是前一个回调执行并确定结果后，后一个回调才能接着执行。

**第五步：为什么 catch() 没有执行？**
```js
.catch((err) => {
  console.log('error:', err);
});
```

`catch()` 用来处理 Promise 链中向后传递的拒绝状态，例如：

- 某个 Promise 被 `reject()`。
- 某个 `then()` 回调抛出异常。
- 某个 `then()` 返回的 Promise 最终失败。

代码中：
```js
resolve('异步操作成功的回调');
```

已经让原始 Promise 成功兑现。

后续三个 `then()` 也都正常执行，没有抛出异常，所以 `catch()` 不会执行。

> [!NOTE]
> `catch()` 不是用来处理所有类型的错误。
> 例如，在某个完全独立的回调中发生的错误，不一定会被当前这条 Promise 链捕获。
> 
## 3.promise的catch 方法
![promise-8](assets/promise-8.png)
![promise-9](assets/promise-9.png)
## 4.finally 方法
![promise-10](assets/promise-10.png)

应用场景：
- loading关闭
- 清理资源

# 五、Promise 静态方法

区分promise的实例方法和类方法（静态方法）:

promise的实例方法:
>先要new Promise()创建一个promise对象，然后才能调用promise的实例方法

promise的类方法:
>promise的类方法是直接通过Promise构造函数调用的方法，而不是通过promise实例调用的方法

## 1. Promise.resolve()与 Promise.reject()
```js
// 快速创建成功Promise
Promise.resolve('成功的回调');
// 相当于
new Promise((resolve, reject) => {
	resolve('成功的回调');
});
```
应用场景：
1. 将一个普通值转换为promise对象 
2. 将一个thenable对象转换为promise对象
![promise-11](assets/promise-11.png)
reject方法的作用是将一个promise对象的状态变为rejected，并返回一个新的promise对象

> [!NOTE]
> Promise.reject()相当于主动抛出一个异步错误，
> 如果不写.catch()接住这个错误，浏览器控制台就会报红色的Uncaught (in promise) 警告

```js
Promise.reject('失败的回调');

// 相当于
new Promise((_, reject) => {
	reject('失败的回调')
})
```
## 2. Promise.all()
Promise.all方法的参数是一个数组
数组中可以是任意类型的值，包括基本类型、对象、数组、函数等

Promise.all方法的返回值是一个promise对象（将多个promise对象包装成一个新的promise对象）：
1. 所有的promise对象都成功，返回一个新的promise对象，状态为fulfilled，返回值是一个数组，数组中包含所有promise对象的返回值，顺序与传入的promise对象的顺序一致
2. 只要有一个promise对象失败，返回一个新的promise对象，状态为rejected，返回值是第一个失败的promise对象的返回值
![promise-12](assets/promise-12.png)

应用场景：
      1. 多个异步请求，只有所有的请求都成功，才进行下一步操作
      2. 多个异步请求，只要有一个请求失败，就不进行下一步操作
## 3. Promise.allSettled()
Promise.allSettled方法的参数是一个数组
数组中可以是任意类型的值，包括基本类型、对象、数组、函数等

Promise.allSettled方法的参数是一个promise对象,将多个promise对象包装成一个新的promise对象

Promise.allSettled方法的返回值是一个数组，数组中包含所有promise对象的状态和返回值，顺序与传入的promise对象的顺序一致

      1.所有的promise对象都成功，返回一个新的promise对象，状态为fulfilled，返回值是一个数组，数组中包含所有promise对象的状态和返回值，顺序与传入的promise对象的顺序一致

      2.只要有一个promise对象失败，返回一个新的promise对象，状态为fulfilled，返回值是一个数组，数组中包含所有promise对象的状态和返回值，顺序与传入的promise对象的顺序一致

可以在返回对象中查看所有promise对象的状态和返回值，进行相应的处理
![promise-13](assets/promise-13.png)
## 4. Promise.race()
竞速方法Promise.race
最先决议的promise对象的状态和返回值作为race方法返回的promise对象的状态和返回值
无论结果是成功还是失败，都会返回一个新的promise对象
![promise-14](assets/promise-14.png)

## 5.Promise.any方法
只要有一个promise对象成功，返回一个新的promise对象(第一个成功的promise对象的决议状态和返回值)；只有所有的promise对象都失败，返回一个新的promise对象，状态为rejected，返回值是一个AggregateError对象，包含所有失败的promise对象的返回值
![promise-15](assets/promise-15.png)
# 六、Promise的应用
## 1.Axios
```js
axios.get("/user")
	.then(res=>{
		console.log(res.data)
	})
	.catch(err=>{
		console.log(err)
	})
```
## 2.vue3
### 1. 生命周期
```js
onMounted(async()=>{

	const data =await axios.get("/api")
})
```
本质：
```js
axios Promise
	↓
await等待
	↓
获得结果
```
### 2. 组件异步加载

Vue Router：

```js
{
 path:'/user',

 component:()=>import('./User.vue')
}
```

动态 import：返回 Promise。
# 总结：Promise 底层执行流程
```js
new Promise((resolve)=>{
	resolve("数据")
})
.then(data=>{
	console.log(data)
})
```

执行流程：
```js
创建Promise
	↓
状态 pending
	↓
执行executor
	↓
调用resolve
	↓
状态 fulfilled
	↓
保存成功结果
	↓
进入微任务队列
	↓
执行then
	↓
输出数据
```

引入一个重要概念：==微任务 Microtask==
Promise.then 属于微任务。
执行优先级：
```js
同步代码
	↓
微任务(Promise.then)
	↓
宏任务(setTimeout)
```

例如：
```js
console.log(1);

Promise.resolve()
	.then(()=>{
		console.log(2)
	});


setTimeout(()=>{	
	console.log(3)
});

console.log(4);
```

输出：
```js
1
4
2
3
```