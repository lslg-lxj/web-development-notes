---
created: 2026-10-08
type: knowledge
status: learning
tags:
  - programming
---

# axios四种请求

Axios 最常见的4种请求：

| 请求     | Axios            | 常见用途 |
| ------ | ---------------- | ---- |
| GET    | `axios.get()`    | 查询数据 |
| POST   | `axios.post()`   | 新增数据 |
| PUT    | `axios.put()`    | 修改数据 |
| DELETE | `axios.delete()` | 删除数据 |

也就是我们经常说的：

> **CRUD**

```text
Create  创建
Read    查询
Update  修改
Delete  删除
```
## 一、GET 请求

获取用户
```js
axios.get('/users')
```

如果需要传参数：
```js
axios.get('/users', {
  params: {
    page: 1,
    size: 10
  }
})
```

实际上发送的请求类似：
```js
/users?page=1&size=10
```

# 第七关：params

现在进入 Axios 非常重要的一个知识点。

假设你想查询：

```text
第 1 页
每页 10 条
```

你可能会看到：

```js
axios.get('/users', {
  params: {
    page: 1,
    size: 10
  }
})
```

这里的：

```js
params
```

是什么意思？

它表示：

> **URL 查询参数。**

最终类似于：

```text
/users?page=1&size=10
```

------

# 十八、为什么叫 params？

因为：

```js
params: {
  page: 1,
  size: 10
}
```

Axios 会把它转换成：

```text
?page=1&size=10
```

所以：

```js
axios.get('/users', {
  params: {
    keyword: '张三'
  }
})
```

类似于：

```text
/users?keyword=张三
```

------

# 十九、params 的典型使用场景

### 搜索

```js
axios.get('/users', {
  params: {
    keyword: '张三'
  }
})
```

### 分页

```js
axios.get('/users', {
  params: {
    page: 1,
    size: 10
  }
})
```

### 筛选

```js
axios.get('/products', {
  params: {
    category: '手机',
    minPrice: 1000,
    maxPrice: 5000
  }
})
```

------

# 二十、params 和 data 的区别

这个是 Axios 的**超级重点**。

你会经常看到：

```js
params
```

和：

```js
data
```

它们不要混。

------

## GET 通常使用 params

```js
axios.get('/users', {
  params: {
    page: 1
  }
})
```

最终：

```text
/users?page=1
```

------

## POST 通常使用 data

```js
axios.post('/users', {
  name: '张三',
  age: 20
})
```

这里：

```js
{
  name: '张三',
  age: 20
}
```

就是请求体数据。

------

可以简单记：

```text
GET
 ↓
params
 ↓
URL 后面

POST
 ↓
data
 ↓
请求体
```

------

# 二十一、但是注意一个细节

你可能会看到：

```js
axios.post('/users', {
  name: '张三'
})
```

这里第二个参数没有写：

```js
data:
```

为什么？

因为 Axios 的 POST 写法进行了简化。

实际上你可以理解成：

```js
axios.post('/users', data)
```

第二个参数就是请求数据。

也可以使用配置对象：

```js
axios.post('/users', {
  name: '张三'
}, {
  headers: {
    ...
  }
})
```

后面学习请求头的时候会再讲。

## 二、POST 请求

注册用户：
```js
axios.post('/users', {
  name: '张三',
  age: 20
})
```
即：向 /users 发送 POST 请求并且把下面的数据交给后端

发送的数据：
```json
{
  "name": "张三",
  "age": 20
}
```

# GET 和 POST 的区别

这是必须掌握的。

### GET

```js
axios.get('/users')
```

主要用于：

```text
查询数据
```

例如：

```text
获取用户列表
获取商品
获取文章
查询订单
```

------

### POST

```js
axios.post('/users', {
  name: '张三'
})
```

主要用于：

```text
提交/创建数据
```

例如：

```text
注册
登录
新增用户
发布文章
创建订单
```

------

## 三 、PUT 请求

修改用户：
```js
axios.put('/users/1', {
  name: '李四',
  age: 22
})
```
即：修改 id = 1 的用户

## 四、DELETE 请求

删除用户：
```js
axios.delete('/users/1')
```

即：删除 id = 1 的用户

# 五、什么是 URL？

比如：

```text
https://example.com/users/123
```

可以拆成：

```text
https://
   ↓
协议

example.com
   ↓
服务器地址

/users/123
   ↓
接口路径
```

在前后端项目里，你会经常看到：

```text
/api/users
/api/products
/api/orders
/api/login
```

这些通常就是后端提供的 API 接口。

------

# 六、什么是 API？

API 是：

```text
Application Programming Interface
应用程序编程接口
```

你现在不用死记英文。

简单理解：

> **API 就是后端提供给前端使用的“入口”。**

例如后端提供：

```text
GET    /api/users
POST   /api/users
GET    /api/users/1
PUT    /api/users/1
DELETE /api/users/1
```

这些都是 API。

于是 Vue 可以通过 Axios：

```js
axios.get('/api/users')
```

去调用后端。


