---
created: 2026-09-21
type: knowledge
status: learning
tags:
  - params
  - query
  - meta
---

# 路由参数：params，query，meta
# 一、params参数
假设有用户详情页面：
```js
/user/100  
/user/200  
/user/300
```
我们希望：
```js
/user/100 → 展示用户100的详情页面  
/user/200 → 展示用户200的详情页面   
/user/300 → 展示用户300的详情页面 
```
 
我们可以使用动态路由：
```js
{  
  path: '/user/:id',  
  component: User  
}
```

> **:id就是动态参数。
## 如何获取 params？

Vue 3：
```js
import { useRoute } from 'vue-router'   
const route = useRoute()  
​  
console.log(route.params.id)
```
route可以获取到当前路由的信息，params就是动态参数相关的信息

---
## useRoute 和 useRouter 有什么区别？

```js
useRouter()  
    ↓  
拿到 router  
    ↓  
负责跳转  
```


```js
useRoute()  
    ↓  
拿到 route  
    ↓  
负责读取当前路由信息
```
# 二、query 参数
```js
/user?id=100
```

**?id=100**叫：**Query 参数**

例如：
```js
/products?page=2&keyword=手机
```
这里：page=2  keyword=手机都是 query。

>读取 query参数
```js
const route = useRoute()  
​  
console.log(route.query.page)  
console.log(route.query.keyword)
```
得到：
route.query.page  // 2  
​  route.query.keyword  // 手机
## params 和 query 的区别

params的URL：/user/100

路由：
```js
{  
  path: '/user/:id'  
}
```

获取：route.params.id

---
query的URL：/user?id=100

路由：
```js
{  
  path: '/user'  
}

```

获取：route.query.id

**使用场景**
通常：params更适合表达：

> “这是哪个资源”

例如：
```js
/user/100  
/article/123  
/product/456
```

query更适合表达：

> “怎么筛选、搜索、分页”

例如：
```js
/products?page=2  
/products?keyword=手机  
/products?sort=price
```

---
## 动态路由切换问题

假设：/user/100切换到：/user/200
它们其实还是同一个组件：User.vue

只是：route.params.id变了。

所以如果在
```js
<script setup>
```
里面，只在初始化的时候读取一次某些数据，就要注意：

> **路由参数变化时，组件可能会被复用，而不是重新创建。**

这时候经常会用：
```js
watch(
  () => route.params.id,
  (newId) => {
    // 根据新的 id 获取数据
  }
)
```

# 三、meta参数
```js

{
  path: '/admin',
  component: Admin,
  meta: {
    requiresAuth: true,
    title: '后台管理'
  }
}
```
功能：**给路由附加一些额外信息**。
获取meta参数
```js
route.meta.requiresAuth
```
就是：
```text
true
```

再深入一点：
```js
{  
  path: '/admin',  
  component: Admin,  
  meta: {  
    title: '管理后台',  
    requiresAuth: true,  
    roles: ['admin']  
  }  
}
```

它实际上非常灵活，例如可以在导航守卫中：
```js
router.beforeEach((to) => {  
  document.title = to.meta.title || '我的网站'  
})
```

于是：
首页 → 浏览器标题：首页  
用户 → 浏览器标题：用户  
订单 → 浏览器标题：订单
