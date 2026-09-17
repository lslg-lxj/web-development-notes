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
>路由（Route）是一条路线/规则，路由器（Router）是负责管理和执行这条路线的工具
>路由器（Router）维护ip地址和mac地址之间的映射关系

vue-router中的router
>管理url地址和vue页面组件之间对应关系的工具

比如我们的网站有：

```
首页
关于我们
用户中心
商品详情
```

我们规定：

```
/          → 首页 
/about     → 关于我们
/user      → 用户中心
/product   → 商品详情
```

这些一条条：

```
/       → Home.vue
/about  → About.vue
/user   → User.vue
```

就是**路由 Route**。
负责管理这些路由、判断用户应该去哪、执行页面跳转的，就是**Router**

## 二、为什么需要？

Vue Router 是 Vue 官方提供的路由管理库，用来实现单页面应用（SPA）中的页面导航
SPA：

>SPA： Single Page Application，单页面应用。

传统网站：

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
## 三、核心知识

- [[router,route]]
- [[useRouter和useRoute]]
- [[SPA页面不刷新的两种方式]]
- [[router-link,router-view]]
- [[vue-router的API]]
- [[动态路由]]
- [[导航守卫]]

## 四、基本用法
安装：npm install vue-router

项目目录通常会变成：

src/  
├── main.js  
├── App.vue  
├── router/  
│   └── index.js  
└── views/  
    ├── Home.vue  
    ├── About.vue  
    └── User.vue

这里：router/index.js就是我们配置路由的地方。


