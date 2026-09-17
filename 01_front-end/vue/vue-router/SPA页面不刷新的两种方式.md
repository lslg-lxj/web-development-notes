---
created: 2026-09-17
type: knowledge
status: learning
tags:
  - SPA页面
  - Hash
  - History
  - 前端路由
  - 后端路由
---

# 一、SPA页面不刷新的两种方式

```
const router = createRouter({
  history: createWebHashHistory(),
  // history: createWebHistory(),
})
```

这里的 `history` **不是浏览历史记录本身**，而是告诉 Vue Router：

> **“用什么方式来设计 URL，以及浏览器如何管理路由地址。”**

Vue Router 常见的两种 URL 模式就是：
```
1. Hash 模式
2. History 模式
```
## 第一种：Hash 路由
createWebHashHistory()就是： **使用 Hash 模式。**

例如：http://localhost:5173/#/home
http://localhost:5173/ 是网站地址。

而：/home是 Hash。

**Hash 中的 `#` 是什么意思？**
例如：
```
http://localhost:5173/#/user
                       ↑
                      Hash
```

`#` 后面的内容：/user   叫做 URL 的 **fragment（片段）**。

浏览器对它有一个很重要的特点：

> **改变 `#` 后面的内容，一般不会重新向服务器请求整个 HTML 页面。**

## 第二种：History 模式
createWebHistory() 使用 History 模式。

URL 会变得更加简洁：
```
http://localhost:5173/
http://localhost:5173/about
http://localhost:5173/user
http://localhost:5173/product/100
```
---
History 模式为什么可以没有 `#`？
因为它使用的是浏览器提供的： **History API**

主要包括：
```
history.pushState()
history.replaceState()
history.back()
history.forward()
```
例如：
```
history.pushState({}, '', '/user')
```
浏览器地址栏可以从：
```
/
```
变成：
```
/user
```

但是：**不会因为 `pushState()` 就自动刷新整个网页。**

# 二、坑：History 模式的服务器配置问题

> “我本地开发明明没问题，部署以后刷新 `/user` 怎么 404 了？”

原因就是 **History 模式的服务器配置问题**。
## 为什么 History 模式部署以后可能 404？

假设使用：createWebHistory()
然后访问：https://example.com/user

第一次打开网站的时候，浏览器会向服务器请求：
```js
GET /user
```
服务器看到：
```js
/user
```

可能会说： “我服务器上没有 `/user` 这个文件啊。”
于是：404 Not Found

---
## 为什么 Hash 模式没有这个问题？

假设：https://example.com/#/user
浏览器真正向服务器请求的核心部分是：https://example.com/

`#/user` 是浏览器端的 URL fragment。服务器通常不会收到 `#` 后面的部分。

所以服务器只需要返回：index.html
然后：
```js
浏览器
 ↓
Vue
 ↓
Vue Router
 ↓
读取 #/user
 ↓
显示 User.vue
```

所以 Hash 模式部署起来通常简单一些。

---
## History 模式怎么解决？

服务器需要配置：

> **如果请求的路径不是一个真实存在的静态文件，就把请求交给 `index.html`。**

例如：
```
/user
/about
/order
/product/100
```
都返回：index.html
然后再由Vue Router根据 URL 决定显示哪个组件。

---
## 前端路由和后端路由的区别

例如：/user可能存在两种意义。
后端路由
```
浏览器
 ↓
服务器
 ↓
GET /user
 ↓
Node.js
 ↓
执行对应接口
```

比如：GET /api/users，服务器返回：

```
[
  {
    "id": 1,
    "name": "Tom"
  }
]
```

这是：**后端路由 / API 路由**

---
Vue Router
```
浏览器
 ↓
Vue Router
 ↓
/user
 ↓
User.vue
```

这是：**前端路由。**

---

## 为什么 SPA 能“不刷新”？

SPA： **Single Page Application** 单页面应用
注意： **“单页面”不是说网站只有一个页面。**

而是说：

> **整个应用通常以一个 HTML 文档作为基础，通过 JavaScript 动态切换页面内容。**

---
传统网站是什么样？

```
首页
 ↓
点击用户中心
 ↓
浏览器请求 /user
 ↓
服务器返回一个新的 HTML
 ↓
浏览器重新加载页面
```
过程：
```
浏览器
   │
   │ 请求 /
   ↓
服务器
   │
   ↓
index.html
   │
   ↓
浏览器显示首页

点击用户
   │
   │ 请求 /user
   ↓
服务器
   │
   ↓
新的 HTML
   │
   ↓
浏览器重新加载
```
所以页面会有：
```
刷新
白屏/加载
重新解析 HTML
重新加载资源
```

Vue SPA 通常：
```
浏览器
 ↓
第一次访问
 ↓
index.html
 ↓
加载 Vue
 ↓
加载 JavaScript
 ↓
Vue 接管页面
```
之后：
```
点击用户中心
 ↓
Vue Router
 ↓
修改 URL
 ↓
匹配 User.vue
 ↓
RouterView 替换内容
```

注意： **没有重新请求整个 `index.html`。**
所以用户感觉： “页面没有刷新。”

---
这里最关键的就是[[router-link,router-view]]`
假设：App.vue
```
<template>
  <header>
    我的商城
  </header>

  <nav>
    <RouterLink to="/">首页</RouterLink>
    <RouterLink to="/user">用户</RouterLink>
    <RouterLink to="/about">关于</RouterLink>
  </nav>

  <main>
    <RouterView />
  </main>
</template>
```

这里：<RouterView />，可以把它理解成：

> **“页面组件应该显示在这里。”**

---
点击首页
```
{
  path: '/',
  component: Home
}
```
那么：
```
RouterView
   ↓
Home.vue
```
页面：
```
┌───────────────────────┐
│ 我的商城              │
│ 首页 | 用户 | 关于    │
├───────────────────────┤
│                       │
│       Home.vue        │
│                       │
└───────────────────────┘
```
点击用户
```
RouterView
   ↓
从 Home.vue
   ↓
切换成
   ↓
User.vue
```
页面：
```
┌───────────────────────┐
│ 我的商城              │
│ 首页 | 用户 | 关于    │
├───────────────────────┤
│                       │
│       User.vue        │
│                       │
└───────────────────────┘
```

整个浏览器页面没有重新加载。

---
所以“不刷新”的真正原因是什么？

不是： “Vue Router 让浏览器不刷新。”更准确地说，是：

```
Vue Router
+
浏览器 History API / Hash 机制
+
Vue 的响应式渲染
+
RouterView
```

共同实现了这种效果。
尤其是：
```
RouterLink / router.push()
       ↓
修改路由状态和 URL
       ↓
Vue Router 匹配新的 Route
       ↓
RouterView 更新组件
       ↓
Vue 只更新需要变化的 DOM
```
而不是：
```
重新请求 index.html
 ↓
重新启动整个 Vue
 ↓
重新渲染整个网页
```

---
`RouterLink` 是非常关键的
```
<RouterLink to="/user">
  用户中心
</RouterLink>
```
用户点击它。Vue Router 会接管这个点击行为。大致可以理解成：
```
点击 RouterLink
       ↓
Vue Router 拦截
       ↓
修改 URL
       ↓
不进行传统的整页跳转
       ↓
匹配 /user
       ↓
User.vue
       ↓
RouterView
       ↓
更新页面
```

所以： **SPA 里面不要把所有页面跳转都当成传统 `<a href>` 跳转。**
Vue Router 提供：
```
<RouterLink to="/user">
```
或者：
```
router.push('/user')
```

来进行客户端路由导航。

---
## Hash 模式的完整过程
假设：
```
history: createWebHashHistory()
```
点击：用户中心
URL：http://localhost:5173/#/user
过程：
```
点击
 ↓
Vue Router
 ↓
修改 Hash
 ↓
#/user
 ↓
Vue Router 发现 URL 变化
 ↓
匹配 /user
 ↓
User.vue
 ↓
RouterView
 ↓
页面更新
```

## History 模式的完整过程

假设：history: createWebHistory()
点击：用户中心
URL：http://localhost:5173/user
过程：
```
点击
 ↓
Vue Router
 ↓
History API
 ↓
pushState()
 ↓
URL = /user
 ↓
Vue Router 匹配 /user
 ↓
User.vue
 ↓
RouterView
 ↓
页面更新
```
同样： **不会整页刷新。**

---
区分“点击跳转”和“直接刷新”
假设 History 模式：http://localhost:5173/user

情况 A：从首页点击
```
首页
 ↓
点击“用户”
 ↓
RouterLink
 ↓
/user
```

这是 SPA 路由跳转： **通常不会整页刷新。**

 情况 B：浏览器地址栏输入 然后按 Enter。

这时候浏览器会：
```
浏览器
 ↓
请求服务器
 ↓
GET /user
```

这是一次新的页面请求。所以：**SPA 并不是说浏览器永远不会刷新。** 而是：

> **在应用内部进行客户端路由导航时，不需要重新加载整个 HTML 文档。**
