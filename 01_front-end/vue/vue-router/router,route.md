---
created: 2026-09-17
type: knowledge
status: learning
tags:
  - vue-router
  - router
  - routes
  - route
  - 懒加载
---

# 一、router,routes,route

## 一、是什么？
在[[vue-router]]中有关于router和route的介绍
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
这是两者最核心的关系。

代码中Route 和 Router 区别？
## `router` 可以理解为：**路由管理器**

>它负责：跳转  返回  前进  获取路由配置  注册守卫

例如：router.push('/about')   ==> 跳转到 `/about

## `route` 可以理解为：**当前这一次路由的信息**

例如当前 URL：/user/123?name=tom

那么 route 里面可能有：route.path  route.params  route.query

例如：route.path = /user/123


# 二、基本用法
1.main.js 中注册 Router
```js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)

app.use(router)

app.mount('#app')
```

2.创建：src/router/index.js
[[useRouter和useRoute]]`
```js
import { createRouter, createWebHashHistory, createWebHistory } from 'vue-router';

%%方案1：直接import%%
// import Home from '@/components/Home.vue';

// import About from '@/components/About.vue';

%%方案2：分包技巧+魔法注释%%
const Home = () => import(/*webpackChunkName:"home"*/ '@/components/Home.vue');

const About = () => import(/*webpackChunkName:"about"*/ '@/components/About.vue');


// 创建路由:维护一组映射关系

const router = createRouter({

  // 1.指定采用hash模式

  history: createWebHashHistory(),

  // 2.指定采用history模式

  // history: createWebHistory(),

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

      children: [

        {

          path: '/common',

          component: () => import('../components/homeCommon.vue')

        }

      ]

    },

    {

      path: '/about',

      component: About

    },

    {

      path: '/user/:id',

      component: () => import('../components/User.vue')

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

## 补充1：import的两种方式
方式一：直接 import
```
import Home from '@/components/Home.vue'
import About from '@/components/About.vue'
```
方式二：动态 import
```
const Home = () => import('@/components/Home.vue')
const About = () => import('@/components/About.vue')
```

区别在于：

- **方式一：直接 `import`** → 项目启动/构建时就把组件引入
- **方式二：动态 `import()`** → 真正需要这个组件时，再加载它，即异步加载这个模块

而方式二通常就叫：

> **动态导入（Dynamic Import） / 懒加载（Lazy Loading）**

## 补充2：懒加载与分包
组件懒加载是一个更大的概念；动态import就是组件懒加载
路由懒加载是组件懒加载在 Vue Router 中常见的一种应用。
```js
{
  path: '/common',
  component: () => import('../components/homeCommon.vue')
}
```
可以理解成：
```
                懒加载
                  │
          ┌───────┴────────┐
          ↓                ↓
     组件懒加载          路由懒加载
          │                │
          ↓                ↓
普通组件按需加载      页面按需加载
```

实际上：**路由懒加载，本质上也是利用动态 `import()` 实现组件的按需加载。**

区别主要在于：
### 组件懒加载
针对：

```
components/
```

里面的普通组件。例如：

```
UserPanel.vue
CommentList.vue
Chart.vue
```

---
### 路由懒加载
针对：
```
views/
```

里面的页面组件。例如：

```
Home.vue
User.vue
Order.vue
About.vue
```
---

为什么页面组件特别适合懒加载？
想象一个大型后台管理系统：
```
首页 用户管理
商品管理
订单管理
权限管理
数据分析
日志管理
系统设置
```

可能有：50+ 个页面
如果用户打开网站首页：50 个页面全部下载下来。显然没有必要。
使用路由懒加载：
```
用户打开首页
       ↓
只加载首页相关代码

用户点击用户管理
       ↓
加载用户管理相关代码

用户点击订单管理
       ↓
加载订单管理相关代码
```

那么 Vite 到底做了什么？这个问题就进入你截图里：

```
import('@/components/Home.vue')
```
假设：
```
const Home = () => import('@/views/Home.vue')
```
Vite 在构建项目的时候看到：
```
import()
```

它知道：**这是一个动态模块依赖。**

于是构建的时候，它可以把这个模块单独拆出来。

---
什么叫 Chunk？
> **Chunk = 打包之后的一份 JavaScript 代码文件。**

例如你的项目：
```
src/
├── main.js
├── App.vue
└── views/
    ├── Home.vue
    ├── About.vue
    └── User.vue
```
构建(npm run build)之后可能类似：
```
dist/
├── index.html
└── assets/
    ├── index-xxxxx.js
    ├── Home-xxxxx.js
    ├── About-xxxxx.js
    └── User-xxxxx.js
```
这里：
```
Home-xxxxx.js
About-xxxxx.js
User-xxxxx.js
```

就可以理解为不同的 Chunk。
**实际文件名和拆分方式由 Vite/Rollup 的构建结果决定，不要把这个示例文件名当成固定规则。**

---
为什么动态 import 能产生 Chunk？
```
import Home from './Home.vue'
```
它属于： 静态 import。
```
import('./Home.vue')
```
属于：动态 import。

构建工具看到动态 import：
```
import('./Home.vue')
       ↓
发现这是一个异步边界
       ↓
可以进行代码分割
       ↓
Home.vue 相关代码可以被拆成独立 chunk
```
---
什么叫“代码分割”？

假设你有：100KB的 JavaScript。如果全部放在一起：
```
app.js
└── 100KB
```
用户打开网站：下载 100KB
而通过代码分割：
```
app.js
├── 首页代码 30KB
├── 用户代码 30KB
├── 订单代码 20KB
└── 设置代码 20KB
```
用户只打开首页：下载首页需要的代码
进入用户页面：再下载用户相关代码

这就是：
> **Code Splitting（代码分割）**

---
注意：动态 import ≠ 自动等于“立刻创建一个独立文件”
严格来说：
> **动态 `import()` 给构建工具提供了代码分割的边界，最终如何拆分 chunk、哪些模块被合并、文件叫什么，由构建工具及其配置决定。**
---

整个过程到底发生了什么？
```
{
  path: '/user',
  component: () => import('@/views/User.vue')
}
```
用户访问：
```
http://localhost:5173/user
```
整个过程可以理解为：
```
                浏览器
                   │
                   │ URL
                   ↓
              /user
                   │
                   ↓
              Vue Router
                   │
                   │ 匹配 Route
                   ↓
        component: () => import(...)
                   │
                   ↓
             执行 import()
                   │
                   ↓
             请求 chunk
                   │
                   ↓
             User.vue 相关代码
                   │
                   ↓
              User 组件
                   │
                   ↓
              RouterView
                   │
                   ↓
             页面显示
```



# 三、总结

> 用一句话总结这个知识点。
