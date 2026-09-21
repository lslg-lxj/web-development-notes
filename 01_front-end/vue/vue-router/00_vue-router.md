---
created: 2026-09-17
type: knowledge
status: learning
tags:
  - vue-router
  - route
  - router
---

# router,route

## 一、是什么？
网络工程中的路由与路由器
>路由（Route）是一条路线/规则
>路由器（Router）是负责管理和执行这条路线的工具
>路由器（Router）维护ip地址和mac地址之间的映射关系

vue-router中的router
>管理url地址和vue页面组件之间对应关系的工具

比如我们的网站有以下页面：首页 关于 用户中心  商品详情.......
且页面和url有如下的对应关系：
```js
/          → 首页 (Home.vue)
/about     → 关于(About.vue)
/user      → 用户中心(User.vue)
```
映射表中的一条就是一个**路由 Route**。映射表就可以称为**Router**

二者的关系可以画成：

```
                 Router（路由器）
                       │
             管理 / 匹配 / 跳转
                       │
       ┌───────────────┼───────────────┐
       ↓               ↓               ↓
     Route           Route           Route
       │               │               │
    /首页            /about          /user
       ↓               ↓               ↓
   Home.vue         About.vue       User.vue
```

> **一个 Router 可以管理很多 Route。**


## 二、代码中Route 和 Router 区别？

🍪`router` 可以理解为：**路由管理器**

>它负责：跳转  返回  前进  获取路由配置  注册守卫

例如：router.push('/about')   ==> 跳转到 `/about

🍪`route` 可以理解为：**当前这一次路由的信息**

例如当前 URL：/user/123?name=tom

那么 route 里面可能有：route.path/route.params/route.query

例如：route.path = /user/123

## 三、为什么需要？

Vue Router 是 Vue 官方提供的路由管理库，用来实现单页面应用（SPA）中的页面导航
SPA：

>SPA： Single Page Application，单页面应用。

传统网站：每次都要向服务器发送请求

```
访问 /  
↓  
服务器返回 index.html  
​  
点击 /about  
↓  
浏览器重新向服务器请求 about.html  
​  
点击 /user  
↓  
浏览器重新请求 user.html
```

而 Vue SPA 通常是：

```
浏览器  
  ↓  
index.html  
  ↓  
Vue 应用  
  ↓  
Vue Router  
  ↓  
根据 URL 切换组件

页面不需要整体刷新。
```
## 四、核心知识

- [[vue-router基本用法]]
- [[路由导入与分包技巧]]
- [[SPA页面不刷新的两种方式]]
- [[router的API]]
- [[路由参数：params，query，meta]]
- [[嵌套路由]]
- [[导航守卫]]

