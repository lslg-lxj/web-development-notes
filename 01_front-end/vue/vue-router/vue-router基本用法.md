---
created: 2026-09-21
type: knowledge
status: learning
tags:
  - RouterView
  - RouterLink
---

# 一、vue-router基本用法

## 1.安装：npm install vue-router
## 2.项目目录构建：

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
## 3.main.js 中注册 Router
```js
import { createApp } from 'vue'
import App from './App.vue'
%%引入%%
import router from './router'

const app = createApp(App)

app.use(router)

app.mount('#app')
```

## 4.创建：src/router/index.js`
```js
import { createRouter, createWebHashHistory } from 'vue-router';

%%引入组件%%
import Home from '@/components/Home.vue';
import About from '@/components/About.vue';

// 创建路由:维护一组映射关系
const router = createRouter({
  history: createWebHashHistory(),
  // 映射关系
  routes: [
    // 默认路径重定向
    {
      path: '/',
      redirect: '/home'
    },
    {
      name: 'home',
      path: '/home',
      component: Home,
    },

    {
      path: '/about',
      component: About
    },
    {
      // '组件匹配失败，展示NotFound界面'
      path: '/:pathMatch(.*)',
      component: () => import('../components/notFound.vue')
    }
  ]
});

export default router;
```

**Note:为什么推荐使用 name？**
假设有一条路由：
```
{
  path: '/user',
  name: 'User',
  component: User
}
```
跳转链接：
```
<RouterLink :to="{ name: 'User' }">
  用户
</RouterLink>
```
如果以后 URL 更改成：
```
{
  path: '/user-center',
  name: 'User',
  component: User
}
```
而以下的`RouterLink`不需要修改：
```
<RouterLink :to="{ name: 'User' }">
```
以下的RouterLink需要修改
```
<RouterLink to="/user">
```

所以：**大型项目中，使用 `name` 进行路由跳转通常更加灵活**（搭配router-link的to属性）


## 5.页面占位<RouterView />
<template>  
  <div>  
    <h1>我的网站</h1>  
​  
    <RouterView />  
  </div>  
</template>
`RouterView` 可以理解成一个：**页面占位符。**

> **RouterView = 路由组件显示的位置。**

## 6.RouterLink 跳转
一个导航：首页 | 关于 | 用户
原始写法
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
>`RouterLink` 会交给 Vue Router 处理导航。在SPA中它可以避免传统意义上的整页重新加载，并让Router根据新URL更新对应组件。

所以一般 Vue Router 项目中：**项目内部页面跳转，优先使用 RouterLink。**

# 二、router-link的属性
## 1.最核心的属性：to
```vue
<RouterLink to="/">首页</RouterLink>
<RouterLink to="/about">关于</RouterLink>
```
告诉 Vue Router： **要去哪里？**
to的值可以是字符串，也可以是一个对象(使用:to绑定)
```vue
<RouterLink :to="{ path: '/user', name: 'user' }"> 用户中心 </RouterLink>
```
## 2.params：传递动态参数（[[路由参数：params，query，meta]]]）
假设路由：
```
{
  path: '/user/:id',
  name: 'User',
  component: User
}
```
:id 表示：`id` 是动态的。
```
/user/100
/user/200
/user/300
```
RouterLink 传 params
```
<RouterLink
  :to="{
    name: 'User',
    params: {
      id: 100
    }
  }"
>
  用户100
</RouterLink>
```
最终url中显示：/user/100

## 3.query：传查询参数
假设：
```
<RouterLink
  :to="{
    path: '/search',
    query: {
      keyword: 'Vue',
      page: 2
    }
  }"
>
  搜索
</RouterLink>
```

最终 URL：

```
/search?keyword=Vue&page=2
```

**Note：params和query的区别**

![[Pasted image 20260921173854.png]]

## 4. replace 属性
某一次点击操作流程：
```
首页
 ↓
用户
 ↓
订单
```
浏览器历史记录：
```
/
 /user
 /order
```
点击浏览器返回：
```
/order
 ↓
/user
 ↓
/
```

如果：
```vue
<RouterLink to="/user" replace>用户</RouterLink>
```
相当于使用：
```js
router.replace('/user')
```

它会： **替换当前历史记录，而不是新增一条历史记录。**
## 5.active-class
```vue
<RouterLink to="/home">首页</RouterLink>
```

假设点击首页，当前路由就是：/home
Vue Router 会给这个 `RouterLink` 添加一个激活状态 class。

默认情况下常见的是：router-link-active
以及更精确的：router-link-exact-active
![[Pasted image 20260921175040.png]]

自定义 active-class
![[Pasted image 20260921175142.png]]
![[Pasted image 20260921175155.png]]
![[Pasted image 20260921175234.png]]

**active-class 和 exact-active-class 的区别**
假设：
```
/home
/home/detail
```
有：
```vue
<RouterLink to="/home">首页</RouterLink>
```
当进入：
```
/home/detail
```
`home` 是 `/home/detail` 的**父级路径匹配**，所以普通 `active` 匹配可能仍然生效。
exact-active-class更严格： **只有当前路由与这个链接对应的目标路由精确匹配时才生效。**

你可以简单记：
```js
active-class-->匹配相关路由
exact-active-class-->精确匹配当前路由
```
## 6、custom：自定义 RouterLink
```js
<RouterLink to="/user" custom v-slot="{ navigate, isActive }">
  <button @click="navigate" :class="{ active: isActive }">
    用户中心
  </button>
</RouterLink>
```

这里：custom意思是：

> **不要让 RouterLink 按默认 `<a>` 的形式渲染，我自己决定怎么渲染。**

你可以把它变成：button，甚至：div等。


## 7、RouterLink 和 `<a>` 的区别
```html
<a href="/user">用户</a>
```

点击后通常是：

```
浏览器
 ↓
请求 /user
 ↓
服务器
 ↓
返回页面
 ↓
页面重新加载
```

```vue
<RouterLink to="/user">用户</RouterLink>
```

Vue Router 会进行：

```
点击
 ↓
Vue Router 接管
 ↓
修改 URL
 ↓
匹配路由
 ↓
RouterView 更新
```

所以 SPA 中页面切换可以不进行整页刷新。