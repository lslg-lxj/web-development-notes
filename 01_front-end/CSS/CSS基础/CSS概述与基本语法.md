---
created: 2026-11-25
type: knowledge
status: learning
tags:
  - programming
---
内容：
- CSS 是什么，为什么需要 CSS？
- CSS 的发展历史
- CSS 的工作原理
- CSS 语法结构
- CSS 三种引入方式
- CSS 如何控制 HTML 元素

# 一、CSS 是什么

## **1. CSS 的定义**
CSS，全称是：**Cascading Style Sheets（层叠样式表）**
它是一种用于描述 HTML 文档表现形式的样式语言。

简单理解：
- HTML：决定网页有什么内容。
- CSS：决定网页内容如何显示。
- JavaScript：决定网页具有什么交互行为。

## 2. 为什么需要 CSS

假设开发一个 Vue3 后台管理系统。页面中可能存在：
- 顶部导航栏
- 左侧菜单栏
- 用户信息卡片
- 数据统计卡片
- 表格
- 登录按钮
- 弹窗
如果没有 CSS，浏览器只能按照默认的 HTML 样式展示这些内容。有CSS，就可以控制：

|控制方向|具体内容|
|---|---|
|颜色|字体颜色、背景颜色|
|尺寸|宽度、高度、字体大小|
|间距|内边距、外边距|
|布局|水平排列、垂直排列、网格布局|
|定位|固定导航栏、弹窗定位|
|动画|悬停效果、页面过渡|
|响应式|电脑、平板、手机适配|
**CSS 的本质是控制 HTML 元素的视觉表现与布局。**
# 二、CSS 的发展历史

| 时间      | 发展阶段       | 主要特点                   |
| ------- | ---------- | ---------------------- |
| 1994    | CSS 提出     | Håkon Wium Lie 提出 CSS  |
| 1996    | CSS1       | 第一版正式规范                |
| 1998    | CSS2       | 增加定位、媒体类型等能力           |
| 2011    | CSS2.1     | 修订和统一 CSS2 规范          |
| 2012 至今 | CSS3 模块化发展 | Flex、Grid、动画、媒体查询等陆续发展 |
**CSS3 并不是一个完整统一的大版本，而是采用模块化的标准发展方式。**
例如：
- CSS Flexible Box Layout：弹性布局。
- CSS Grid Layout：网格布局。
- CSS Animations：动画。
- Media Queries：媒体查询。

这些模块可以独立发展和更新。因此学习 CSS ，实际上是学一系列不断发展的 CSS 标准。
# 三、CSS 如何工作的
![](assets/CSS%20概述与基本语法.png)

浏览器处理 HTML 和 CSS 时，大致经历以下步骤：

**第一步：解析 HTML**
浏览器读取 HTML，构建 DOM 树。
```html
<body>
    <h1>Hello CSS</h1>
    <p>学习 CSS</p>
</body>
```
浏览器会根据这些 HTML 标签构建 DOM 节点及其父子关系。

**第二步：解析 CSS**
浏览器读取 CSS，构建 CSSOM（CSS Object Model） 树。
```css
h1 {
    color: red;
}

p {
    font-size: 20px;
}
```
浏览器会解析这些规则，确定它们适用于哪些元素。

**第三步：构建渲染树**
浏览器结合 DOM 和 CSSOM，确定需要参与渲染的节点及其样式。

**第四步：布局（Layout）**
计算元素的具体位置和尺寸。
- h1 在哪里？
- h1 的宽度是多少？
- p 与 h1 之间有多少距离？

**第五步：绘制（Paint）**
将背景、文字、边框等视觉内容绘制出来。

**第六步：合成（Composite）**
将不同图层组合，最终显示到屏幕上。
注意：实际浏览器还会根据情况进行优化，渲染过程不一定每次都完整执行所有步骤。
### **Question:**
假设修改了 CSS：
```css
.box {
    width: 200px;
    height: 100px;
}
```
然后又修改成：
```css
.box {
    width: 400px;
    height: 100px;
}
```
浏览器为什么需要重新计算页面布局？
答：因为宽度发生了变化，可能会影响元素的位置、周围元素的排列以及文字换行。

涉及三个重要概念：[浏览器渲染流程](../../JS/Browser/浏览器渲染流程.md)
- Reflow（重排）：重新计算元素几何布局。
- Repaint（重绘）：重新绘制视觉内容。
- Composite（合成）：合成图层。
# 四、CSS 基本语法结构
```js
选择器 {
    属性: 属性值;
}
```
```css
h1 {
    color: red;
    font-size: 30px;
}
```
## CSS 规则结构
h1：选择器 Selector
color：属性 Property
red：属性值 Value
font-size：属性 Property
30px：属性值 Value

每一条 属性: 属性值; 都称为一条声明（Declaration），多条声明组成声明块。
# 五、CSS 的三种引入方式
## 1. 行内样式（Inline CSS）
直接在 HTML 标签中使用 `style` 属性。
```html
<h1 style="color: red; font-size: 30px;">
    Hello CSS
</h1>
```
特点：
- 直接作用于当前 HTML 元素。
- 不需要单独创建 CSS 文件。
- 不方便复用和维护。
- 样式与结构耦合。

适用场景：少量特殊样式，或者某些动态样式场景。

## 2. 内部样式表（Internal CSS）
在 HTML 文件内部使用 `<style>` 标签。
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>CSS 学习</title>

    <style>
        h1 {
            color: blue;
            font-size: 30px;
        }

        p {
            color: gray;
        }
    </style>
</head>

<body>
    <h1>Hello CSS</h1>
    <p>这是 CSS 内部样式表</p>
</body>
</html>
```
特点：
- CSS 写在 HTML 文件中。
- 可以统一管理当前页面的样式。
- 不需要额外请求 CSS 文件。
- 多页面之间不方便复用。

适用场景：单页面演示、小型页面测试。

## **3. 外部样式表（External CSS）**

将 CSS 单独放到 `.css` 文件中，再通过 HTML 的 `<link>` 标签引入。
项目结构：
![](assets/CSS%20概述与基本语法-1.png)
index.html：
```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>CSS 外部样式表</title>

    <link rel="stylesheet" href="./style.css">
</head>
<body>
    <h1>Hello CSS</h1>
    <p>欢迎学习 CSS</p>
</body>
</html>
```
style.css：
```css
h1 {
    color: #409eff;
    font-size: 32px;
}

p {
    color: #666;
    font-size: 18px;
}
```
link 标签：
```html
<link rel="stylesheet" href="./style.css">
```

| 属性         | 作用           |
| ---------- | ------------ |
| link       | 引入外部资源       |
| rel        | 声明资源与当前文档的关系 |
| stylesheet | 表示这是一个样式表    |
| href       | 指定 CSS 文件路径  |
实际开发推荐
在传统多页面项目中，外部 CSS 可以方便复用和维护。
在 Vue3 项目中，还有组件级 CSS、全局 CSS 等组织方式。

