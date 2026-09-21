---
created: 2026-09-21
type: knowledge
status: learning
tags:
  - API
---

# 一、如何在 Vue 组件中使用 router？

Vue 3 Composition API 中：创建Router实例

```js
import { useRouter } from 'vue-router'
const router = useRouter()
```
然后：
```js
router.push('/about')
```
例：
```vue
<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

function goAbout() {
  router.push('/about')
}
</script>

<template>
  <button @click="goAbout">
    去关于页面
  </button>
</template>
```

#  二、router的API
## 1.router.push()
```js
router.push('/about')
```
功能：跳转到 `/about
也可以传对象：
```js
router.push({
  path: '/about'
})
```
## 2.router.replace()
```js
router.replace('/about')
```
功能：跳转到 `/about

```js
router.push('/about')
```

和router.push()的区别：
>push会增加浏览器历史记录。
>replace会替换当前历史记录。

常见场景：

> 登录成功以后不希望用户点击返回又回到登录页。

可以使用：
```js
router.replace('/home')
```

## 3.router.go()
```js
router.go(-1)
```

相当于：浏览器后退一步。
```js
router.go(1)
```
表示前进一步。

## 4.router.back()
```js
router.back()
```

功能： 返回上一页。

```vue
<button @click="router.back()">
  返回
</button>
```
