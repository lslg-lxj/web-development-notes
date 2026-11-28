---
created: 2026-11-27
type: knowledge
status: learning
tags:
  - vue
---


# Vue及创建一个vue项目
## 1. Vue 的本质
Vue 是一个用于构建用户界面的 **JavaScript 渐进式框架**。

简单理解：
> **Vue 帮开发者更方便地使用 JavaScript 操作网页。**

普通 JavaScript：
```js
document.querySelector('#app').innerHTML = '你好 Vue'
```
Vue：
```
<template>
  <h1>你好 Vue</h1>
</template>
```
Vue 把很多复杂的 DOM 操作封装起来了。

## 2.为什么要学习 Vue
假设有一个学生数量：
```js
let count = 10
```
页面：
```html
<h1>学生数量：10</h1>
```
如果：
```js
count = 20
```
传统 JavaScript 中，需要考虑：
```text
数据改变
 ↓
找到页面元素
 ↓
修改 DOM
 ↓
重新显示数据
```
而 Vue 关注的是：
```text
数据改变
 ↓
Vue 检测到数据改变
 ↓
自动更新页面
```
这是 Vue 最重要的思想之一：**数据驱动视图**
![](assets/vue基本概念-7.png)

## 3.Vue 的三个核心特点
### **①响应式（Reactivity）**
```js
const count = ref(0)

count.value = 10
```
当 `count` 发生变化时，Vue 能够追踪这个变化，并更新依赖它的页面内容。
响应式相关：
- `ref()`
- `reactive()`
- `computed()`
- `watch()`
- `watchEffect()`
### **② 组件化（Component-based）**
组件化就是把一个复杂页面拆分成多个独立的小模块。
![](assets/vue基本概念-8.png)
好处：
- 代码结构更加清晰。
- 不同模块可以独立开发。
- 相同组件可以重复使用。
- 后期维护更加方便。
### **③声明式编程（Declarative Programming）**
传统 JavaScript 更偏向命令式编程：
```js
// 怎么做
const element = document.querySelector('#app')
element.innerHTML = '<h1>Hello</h1>'
```
Vue 更偏向声明式编程：
```vue
<template>
  <h1>{{ message }}</h1>
</template>

<script setup>
const message = 'Hello'
</script>
```
区别：

| 命令式        | 声明式             |     |
| ---------- | --------------- | --- |
| 告诉程序怎么做    | 描述想要什么结果        |     |
| 需要手动操作 DOM | 由 Vue 管理 DOM 更新 |     |
| 关注操作步骤     | 关注数据和页面状态       |     |
**Vue 的核心不是更方便地操作 DOM，而是通过管理数据来管理页面。**
## 4.创建Vue 3 项目（Vite+Vue3) 
### **1.node.js**
Node.js 是一个基于 V8 JavaScript 引擎的 JavaScript 运行时环境。
理解：
- 浏览器：可以运行 JavaScript。
- Node.js：让 JavaScript 能够脱离浏览器，在操作系统环境中运行。
### **2. npm**
npm(Node Package Manager):主要负责 JavaScript 项目的包管理。
开发一个 Vue 项目，可能需要：
- Vue：构建用户界面。
- Vite：启动开发服务器、构建项目。
- Vue Router：实现页面路由。
- Pinia：管理状态。
如果这些工具都需要自己下载、配置和管理，会非常麻烦。npm 就是帮助管理这些依赖的工具。

常见 npm 命令：

|命令|作用|
|---|---|
|`npm install`|安装项目依赖|
|`npm install vue`|安装 Vue|
|`npm uninstall vue`|卸载 Vue|
|`npm run dev`|执行开发脚本|
|`npm run build`|执行生产构建脚本|
### **3. Vite**
Vite 是一个现代化的前端构建工具。
主要：
- 创建前端项目。
- 启动本地开发服务器。
- 处理 Vue 单文件组件。
- 支持开发期间的热更新。
- 将项目构建成可以部署的静态资源。
可以把它理解成 Vue 项目的开发工具箱。

**补充：vite热更新 HMR**
HMR(Hot Module Replacement),热模块替换。
Vite 非常实用的功能。
实验：
1. 保持 `npm run dev` 运行。
2. 打开 `src/App.vue`。
3. 找到页面标题。
4. 把标题修改成：
```vue
<template>
  <h1>new title</h1>
</template>
```
5. 保存文件（Ctrl + S）。
6. 回到浏览器观察。
页面自动发生变化，不需要手动刷新。这就是 HMR。
基本过程：
```text
修改 App.vue
     ↓
保存文件
     ↓
Vite 检测文件变化
     ↓
更新相关模块
     ↓
浏览器更新页面
```
Note：HMR 并不是每次都重新加载整个网页。它会尽可能只替换发生变化的模块。
### **4.创建命令**
```Linux
npm create vue@latest
```
![](assets/vue基本概念.png)
### Vue 项目目录结构
![](assets/vue基本概念-2.png)
## 5.项目文件解析
### **①node_modules**
存放项目安装的依赖包。
不需要手动创建它，也不需要手动修改里面的文件。
npm install会自动拉取依赖包
### **②public**
存放不需要经过模块构建处理的静态资源。
例如：
```text
public/
├── favicon.ico
└── robots.txt
```
### **③src**
这是最重要的开发目录。绝大多数 Vue 代码都会写在这里。
```text
src/
├── assets/
├── components/
├── App.vue
└── main.js
```
- `assets`：存放图片、字体等资源。
- `components`：存放可复用组件。
- `App.vue`：根组件。
- `main.js`：JavaScript 入口文件。
### **④index.html**
整个项目的 HTML 入口文件。
![](assets/vue基本概念-9.png)
重点：
- `#app`：Vue 应用最终挂载的容器。
- `main.js`：整个 Vue 应用的 JavaScript 入口。
### **⑤package.json**
![](assets/vue基本概念-10.png)

重点理解三个部分：
**scripts：项目命令**
```json
"scripts": {
  "dev": "vite",
  "build": "vite build",
  "preview": "vite preview"
}
```

|命令|实际作用|
|---|---|
|`npm run dev`|启动 Vite 开发服务器|
|`npm run build`|构建生产版本|
|`npm run preview`|本地预览生产构建结果|
**dependencies：项目运行依赖**
```json
"dependencies": {
  "vue": "^3.x.x"
}
```
Vue是项目运行所需的主要依赖。

**devDependencies：开发依赖**
```json
"devDependencies": {
  "vite": "^x.x.x"
}
```
Vite 主要用于开发和构建。

Note：开发依赖不代表生产构建完全不需要它们，而是指它们不是最终应用运行时直接依赖的业务库。
### **⑥package-lock.json**
记录 npm 解析后的依赖版本信息，帮助不同环境更一致地安装依赖。
```text
package.json
    ↓
声明依赖

package-lock.json
    ↓
锁定依赖解析结果
```
###  **⑦main.js文件**
main.js是 Vue 项目的入口。
![](assets/vue基本概念-3.png)
①导入 Vue：import { createApp } from 'vue'
得到：createApp函数。 
`createApp` 是 Vue 提供的应用创建函数。它负责创建 Vue 应用。



②导入 App.vue：import App from './App.vue'
意思：把 App.vue 这个组件导入进来。
这里的 App不是普通的 HTML 文件，而是一个 Vue 单文件组件经过构建工具处理后形成的组件模块。Vite 配合 `@vitejs/plugin-vue` 处理 `.vue` 文件，将它转换成浏览器可以执行的 JavaScript 模块。

③创建 Vue 应用：createApp(App)
可以理解成：使用 App 组件创建一个 Vue 应用实例。
```text
创建一个 Vue 应用
        ↓
使用 App.vue 作为根组件
```
④挂载：.mount('#app')
意思：把 Vue 应用挂载到 HTML 中 id 为 app 的元素。

整个过程：
```text
createApp(App)
       ↓
创建 Vue 应用
       ↓
.mount('#app')
       ↓
找到 HTML 中的 #app
       ↓
将 Vue 应用渲染到这里
```
### **⑧App.vue文件**
.vue文件属于：**单文件组件 SFC（Single File Component）**
所谓单文件组件，就是把一个组件需要的：
- HTML 结构
- JavaScript 逻辑
- CSS 样式
组织在同一个 `.vue` 文件中。

典型结构：
![](assets/vue基本概念-4.png)
![](assets/vue基本概念-12.png)

#### **template**
`template` 负责：**页面结构 / HTML**
这里主要写：HTML/Vue 模板语法
![](assets/vue基本概念-13.png)
这里写的内容看起来与 HTML 相似。但不完全等同于普通 HTML。
因为 Vue 在 HTML 的基础上增加了模板语法。

Vue 模板语法：
- 插值表达式 `{{ }}`
- 属性绑定 `v-bind`
- 事件绑定 `v-on`
- 条件渲染 `v-if`
- 列表渲染 `v-for`

**Q:为什么 `template` 可以直接使用 `script setup` 中的变量？**
因为 Vue 的 `<script setup>` 会将顶层声明的变量、函数等暴露给模板使用。

**Q:template 可以有多个根元素吗？**
可以。这是 Vue 3 与早期 Vue 2 使用习惯中的区别。
```vue
<template>
  <h1>标题</h1>

  <p>内容</p>

  <button>按钮</button>
</template>
```
Vue 3 支持多个根节点，也就是 Fragment（片段）。不再要求所有内容必须放在同一个根 `div` 中。

#### **script**
`script` 负责： **页面的逻辑和数据**
![](assets/vue基本概念-14.png)
这里定义：
```text
变量
函数
数据
响应式状态
计算属性
生命周期
组件
.....
```
**Q:什么是 script setup？**
`<script setup>` 是 Vue 3 提供的一种编写单文件组件的语法糖。
> 能够更直接地使用 Composition API 编写组件逻辑，减少一些传统组件配置代码。

例如传统写法：
```vue
<script>
export default {
  setup() {
    const name = '张三'

    function sayHello() {
      console.log('Hello')
    }

    return {
      name,
      sayHello
    }
  }
}
</script>
```
使用 `<script setup>`：
```vue
<script setup>
const name = '张三'

function sayHello() {
  console.log('Hello')
}
</script>
```
可以发现：
- 不需要手动编写 `setup()` 函数。
- 不需要手动 `return` 暴露给模板的变量。
- 顶层声明的变量和函数可以直接在模板中使用。
#### **style**
`style` 负责： **页面样式**
**Q:scoped 是什么？**
```vue
<style scoped>
h1 {
  color: red;
}
</style>
```
scoped的作用是：
> 限制当前组件中的 CSS 样式，使其主要作用于当前组件的元素。

一个 Vue 页面可以简单理解成：
![](assets/vue基本概念-5.png)

![](assets/vue基本概念-15.png)
### 完整执行过程
```powershell
npm run dev
```
浏览器访问：
```url
http://localhost:5173/
```
过程：
1. npm 执行 Vite 开发服务器。
2. 浏览器向 Vite 请求 `index.html`。
3. 浏览器通过入口脚本加载 `main.js`。
4. `main.js` 导入 Vue 和 `App.vue`。
5. Vite 将 `.vue` 文件转换为浏览器可以处理的模块。
6. `createApp(App)` 创建 Vue 应用。
7. `.mount('#app')` 将根组件挂载到页面。
8. Vue 渲染组件，浏览器显示页面。
