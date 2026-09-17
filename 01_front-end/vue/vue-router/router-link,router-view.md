---
created: 2026-09-17
type: knowledge
status: learning
tags:
  - programming
modify: 2026-09-17T18:14:00
---

# 一、router-view
在[[router,route]]中，引入了router，创建了routes(url地址与vue页面组件之间的映射表)

/       → Home.vue  
/about  → About.vue

那么**Home.vue 到底显示在哪里？**
答案就是：<RouterView />

<template>  
  <div>  
    <h1>我的网站</h1>  
​  
    <RouterView />  
  </div>  
</template>
`RouterView` 可以理解成一个：**页面占位符。**

> **RouterView = 路由组件显示的位置。**

---
# 二、RouterLink 是干什么的？

假设我们想做一个导航：首页 | 关于 | 用户
可能会写：```
```js
<a href="/">首页</a>  
<a href="/about">关于</a>
```
但是在 Vue Router 中，更推荐：
```js
<RouterLink to="/">首页</RouterLink>
<RouterLink to="/about">关于</RouterLink>
``` 
<template>  
  <div>  
    <nav>  
      <RouterLink to="/">首页</RouterLink>  
      <RouterLink to="/about">关于</RouterLink>  
    </nav>  
​  
    <RouterView />  
  </div>  
</template>
---
RouterLink 和普通 a 标签有什么区别？

`RouterLink` 会交给 Vue Router 处理导航。

在SPA中它可以避免传统意义上的整页重新加载，并让Router根据新URL更新对应组件。

所以一般 Vue Router 项目中：

> **项目内部页面跳转，优先使用 RouterLink。**

router-link的属性
