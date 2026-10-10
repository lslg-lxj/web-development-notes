---
created: 2026-10-08
type: knowledge
status: learning
tags:
  - axios
---

# 00_axios

## 一、是什么？
Axios 是一个 **HTTP 客户端库**
简单理解：**Axios 是 Vue 前端和后端服务器之间沟通的工具。**
流程图：

```js
Vue  
 │  
 │ Axios GET 请求  
 ↓  
http://localhost:8080/users  
 │  
 ↓  
Node.js 后端  
 │  
 ↓  
MySQL 数据库  
 │  
 ↑  
返回用户数据  
 │  
 ↑  
Axios  
 │  
 ↓  
Vue  
 │  
 ↓  
页面显示用户
```

## 二、为什么需要？
Vue 本身主要负责(决定页面长什么样子)：
```text
页面
组件
数据绑定
用户交互
路由
状态管理
```
但是用户数据可能在：MySQL/其他数据库
Vue 不能直接操作 MySQL。

于是中间需要axios负责“把数据传给后端/从后端获取数据”：
```js
Vue  
 ↓  
Axios  
 ↓  
后端 Node.js  
 ↓  
MySQL
```

## 三、基本用法
1.安装 Axios：
```js
npm install axios
```

2.引入
```js
import axios from 'axios'
```

3.使用
比如获取用户（前提是已经配置好了baseURL）
```js
axios.get('/users')
```
意思就是：
> 使用 GET 请求访问 `/users`。

完整一点的写法：
```js
axios.get('/users')
  .then(response => {
    console.log(response)
  })
```

axios.get('/users')就是发送 GET 请求
而.then(response => {})表示：服务器返回结果以后，执行这里面的代码
**Note:返回一个promise对象**

# 第一关：先搞懂 HTTP

如果你完全不懂 HTTP，那么直接学 Axios 会非常容易懵。

所以我们先把 HTTP 搞懂。

------

## 2.1 什么是 HTTP？

HTTP 全称：

```text
HyperText Transfer Protocol
超文本传输协议
```

名字很吓人，其实你可以把它理解成：

> **浏览器和服务器之间交流的一套规则。**

例如你在浏览器输入：

```text
https://www.example.com
```

浏览器就需要告诉服务器：

```text
服务器，我想访问 example.com
```

服务器收到之后：

```text
好的，这是你要的网页。
```

这就是一次 HTTP 通信。

------

# 三、Request 和 Response

HTTP 通信最核心的两个概念：

```text
Request
请求

Response
响应
```

可以把它想象成你去餐厅。

你：

> 服务员，我要一份炒饭。

这就是：

```text
Request 请求
```

服务员：

> 好的，这是你的炒饭。

这就是：

```text
Response 响应
```

所以：

```text
客户端
  │
  │ Request
  ↓
服务器
  │
  │ Response
  ↓
客户端
```

在 Vue 项目中：

```text
Vue
 │
 │ Request
 ↓
Node.js
 │
 │ Response
 ↓
Vue
```

Axios 就是帮助 Vue 完成这个过程的工具。

------

# 四、HTTP 请求里面有什么？

一个 HTTP 请求并不是简单的一句话。

例如：

```http
GET /users HTTP/1.1
Host: example.com
```

这里面有几个非常重要的概念。


# 八、response 是什么？

这是 Axios 学习中的一个重点。

假设后端返回：

```json
{
  "id": 1,
  "name": "张三"
}
```

Axios 收到之后，`response` 通常类似：

```js
{
  data: {
    id: 1,
    name: "张三"
  },
  status: 200,
  statusText: "OK",
  headers: {},
  ...
}
```

其中最重要的是：

```js
response.data
```

也就是说：

```js
axios.get('/users')
  .then(response => {
    console.log(response.data)
  })
```

你真正关心的后端数据，通常就在：

```js
response.data
```

------

## 九、一定要记住这个关系

以后看到：

```js
response
```

不要认为它就是后端返回的数据。

实际上：

```text
response
│
├── data        ← 后端真正返回的数据 ⭐
├── status      ← HTTP 状态码
├── headers     ← 响应头
├── statusText
└── ...
```

所以最常见的是：

```js
response.data
```

------


## 四、核心知识
- [[axios四种请求]]
- [[axios响应]]
- [[axios中的异步]]
- [[在vue中使用axios]]
- 
- [[axios封装]]

