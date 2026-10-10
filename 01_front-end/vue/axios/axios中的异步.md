---
created: 2026-10-08
type: knowledge
status: learning
tags:
  - programming
---

# axios中的异步

 十六、你还必须学习 async / await

实际 Vue 项目中，你会大量看到这种写法：

```js
const getUsers = async () => {
  const response = await axios.get('/users')

  console.log(response.data)
}
```

这比：

```js
axios.get('/users')
  .then(response => {
    console.log(response.data)
  })
```

更常见。

你可以暂时把它理解成：

```js
await axios.get('/users')
```

就是：

> **等待服务器把数据返回。**

所以：

```js
const getUsers = async () => {
  const response = await axios.get('/users')

  console.log(response.data)
}
```

执行流程：

```text
getUsers()
   ↓
发送请求
   ↓
等待后端
   ↓
后端返回数据
   ↓
response 接收结果
   ↓
response.data 获取真正的数据
```

------

# 十七、为什么经常看到 try...catch？

因为网络请求可能失败。

例如：

```text
服务器关闭
网络断开
接口地址错误
服务器报错
权限不足
```

所以一般这样写：

```js
const getUsers = async () => {
  try {
    const response = await axios.get('/users')

    console.log(response.data)
  } catch (error) {
    console.log(error)
  }
}
```

你可以理解：

```text
try
 ↓
尝试请求

成功
 ↓
拿到数据

失败
 ↓
catch
 ↓
处理错误
```

------

# 第八关：Promise

现在开始进入一个很多小白容易卡住的地方：

```text
Promise
```

Axios 为什么经常和 Promise 一起出现？

因为：

> **网络请求不是瞬间完成的。**

例如：

```text
Vue
 ↓
发送请求
 ↓
网络传输
 ↓
服务器处理
 ↓
数据库查询
 ↓
服务器返回
 ↓
Vue 收到
```

这个过程可能需要：

```text
10ms
100ms
500ms
甚至更久
```

JavaScript 不能傻等着。

所以 Axios 返回的是一个：

```text
Promise
```

------

# 二十三、最简单理解 Promise

你可以暂时把 Promise 理解成：

> **“未来某个时间会给你结果的东西。”**

例如：

```js
const result = axios.get('/users')
```

此时：

```text
result
 ↓
Promise
 ↓
未来会得到服务器响应
```

所以不能简单地：

```js
console.log(result.data)
```

因为请求可能还没有完成。

------

# 二十四、then()

最早接触 Promise 通常是：

```js
axios.get('/users')
  .then(response => {
    console.log(response.data)
  })
```

可以理解：

```text
axios.get()
 ↓
发送请求
 ↓
等待
 ↓
服务器返回
 ↓
.then()
 ↓
执行里面的代码
```

所以：

```js
.then(response => {
})
```

意思就是：

> **请求成功拿到结果以后，执行这里的代码。**

------

# 二十五、catch()

如果请求失败：

```js
axios.get('/users')
  .then(response => {
    console.log(response.data)
  })
  .catch(error => {
    console.log(error)
  })
```

可以理解成：

```text
成功
 ↓
then

失败
 ↓
catch
```

------

# 二十六、第九关：async / await

现代 Vue 项目中，你会经常看到：

```js
const getUsers = async () => {
  const response = await axios.get('/users')

  console.log(response.data)
}
```

这是非常重要的写法。

------

## async 是什么？

```js
async function getUsers() {
}
```

表示：

> 这个函数里面可以使用 `await`。

------

## await 是什么？

```js
const response = await axios.get('/users')
```

可以先粗略理解：

> **等待 Axios 请求完成。**

所以：

```text
async
 ↓
允许函数里面使用 await

await
 ↓
等待 Promise 结果
```

------

# 二十七、为什么大家喜欢 async / await？

比较一下。

### Promise 写法

```js
axios.get('/users')
  .then(response => {
    console.log(response.data)
  })
  .catch(error => {
    console.log(error)
  })
```

### async / await

```js
try {
  const response = await axios.get('/users')

  console.log(response.data)
} catch (error) {
  console.log(error)
}
```

对于复杂业务来说：

```text
async / await
```

通常更容易阅读。

所以你以后看 Vue 项目源码，会经常看到：

```js
async
await
try
catch
```

------

# 二十八、try / catch

完整写法：

```js
const getUsers = async () => {
  try {
    const response = await axios.get('/users')

    console.log(response.data)
  } catch (error) {
    console.log(error)
  }
}
```

执行过程：

```text
getUsers()
   ↓
try
   ↓
发送请求
   ↓
成功？
 ↙     ↘
是       否
↓        ↓
继续     catch
↓        ↓
data     错误处理
```

------

# 二十九、