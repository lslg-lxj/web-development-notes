---
created: 2026-10-08
type: knowledge
status: learning
tags:
  - programming
---

# axios响应

## 9.1 如果服务器返回数据

假设服务器返回：

```json
[
  {
    "id": 1,
    "name": "张三"
  },
  {
    "id": 2,
    "name": "李四"
  }
]
```

Axios 会得到一个响应对象。

```js
axios.get('/users')
  .then(response => {
    console.log(response)
  })
```

这里：

```js
response
```

不是单纯的数据。

而是一个响应对象。

------

# 十、response 到底是什么？

这是学习 Axios 的第一个大重点。

假设：

```js
const response = await axios.get('/users')
```

那么：

```text
response
│
├── data
├── status
├── statusText
├── headers
└── ...
```

最重要的是：

```js
response.data
```

------

## 10.1 data

服务器返回：

```json
[
  {
    "id": 1,
    "name": "张三"
  }
]
```

那么：

```js
response.data
```

就是：

```js
[
  {
    id: 1,
    name: '张三'
  }
]
```

所以：

```js
const response = await axios.get('/users')

console.log(response.data)
```

才是我们通常真正想要的数据。

------

# 十一、status 是什么？

例如：

```js
response.status
```

可能得到：

```text
200
```

HTTP 状态码非常重要。

常见的：

```text
200
请求成功

201
创建成功

400
请求错误

401
没有身份认证/登录状态有问题

403
没有权限

404
资源不存在

500
服务器内部错误
```

所以：

```js
response.status
```

可以告诉你：

> 服务器这次请求处理得怎么样。
