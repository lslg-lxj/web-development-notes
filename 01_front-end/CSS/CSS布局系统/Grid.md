---
created: 2026-12-09
type: knowledge
status: learning
tags:
  - programming
---

# 一、Grid
## 1. 为什么需要 Grid
Flex 是一维布局，主要解决一个方向上的排列问题。
![](assets/Grid.png)

如果我们要实现以下页面，就需要Grid布局
![](assets/Grid-1.png)

CSS Grid 全称 CSS Grid Layout，中文叫网格布局。
它是一种二维布局系统，可以同时控制：
- 行（Rows）
- 列（Columns）
- 行列之间的间距
- 项目占据的网格区域
- 项目的排列和对齐
## 2. Grid 与 Flex 区别

| 对比     | Flex    | Grid     |
| ------ | ------- | -------- |
| 布局维度   | 一维      | 二维       |
| 主要方向   | 主轴      | 行和列      |
| 典型场景   | 导航栏、按钮组 | 仪表盘、卡片网格 |
| 空间控制   | 灵活分配    | 精确划分网格   |
| 项目跨行跨列 | 不擅长     | 非常适合     |
实际开发中，两者经常结合使用
# 二、Grid 容器与 Grid 项目
## 1. 开启 Grid
```css
.container {
    display: grid;
}
```
设置 `display: grid` 的元素称为 Grid 容器。
它的直接子元素称为 Grid 项目(items)。

设置display属性后 Grid 会按照默认规则创建隐式网格轨道，项目默认会依次放置。
![](assets/Grid-2.png)

## 2.grid-template-columns：定义列
`grid-template-columns` 用来定义网格容器有多少列，以及每一列的宽度。
创建三列，每列宽度都是 200px：
![](assets/Grid-3.png)

创建不等宽列：
![](assets/Grid-4.png)

也可以使用百分比：
![](assets/Grid-5.png)

重复定义列：
如果有六列，每列都是 1fr 之前还可以写很多重复的值。
![](assets/Grid-6.png)
![](assets/Grid-7.png)
### **Grid单位fr**
`fr` 是 CSS Grid 布局里的单位，全称 **fractional unit（分数单位）**。可以理解为网格容器可分配空间的比例单位。
```css
grid-template-columns: 1fr 2fr 1fr;
```
含义：
- 把网格容器**除去固定宽度、gap 等占用之后剩下的可用空间**，按份数分配
- 一共：`1 + 2 + 1 = 4` 份
- 第 1 列：占 1 份
- 第 2 列：占 2 份（宽度是另外两列的两倍）
- 第 3 列：占 1 份
特点：
1. fr只分配**剩余空间**，不是百分比；如果有 px、%固定尺寸，会先把固定部分扣除再分
2. 不会像百分比那样容易溢出
3. 仅在 `grid-template-columns` / `grid-template-rows` 这类 Grid 轨道尺寸里生效

| 单位   | 特点               |
| ---- | ---------------- |
| px   | 固定尺寸             |
| %    | 相对于网格容器对应尺寸      |
| fr   | 分配网格容器的可用剩余空间    |
| auto | 根据内容及可用空间等因素确定尺寸 |
## 3.grid-template-rows：定义行
`grid-template-rows` 用来定义每一行的高度。
![](assets/Grid-8.png)
## 4.repeat()：重复函数
```css
repeat(重复次数, 重复内容)
```
![](assets/Grid-6.png)
### **①重复不同尺寸**
![](assets/Grid-9.png)
### **②auto-fill 与 auto-fit**
这两个属性在响应式布局中非常重要。
![](assets/Grid-10.png)

浏览器根据容器宽度，自动放入尽可能多的列，每列至少200px，剩余空间可以继续分配。

**`auto-fill` 和 `auto-fit` 的区别：**
- `auto-fill`：尽可能保留可以创建的网格轨道。
- `auto-fit`：折叠没有被项目占据的空轨道，让现有项目有机会占据更多空间。
![](assets/Grid-11.png)
### **③minmax()：设置尺寸范围**
`minmax()` 用来设置网格轨道的最小值和最大值。
```css
minmax(最小值, 最大值)
```
```css
.container {
    display: grid;
    grid-template-columns:
        minmax(200px, 400px) 1fr;
}
```
第一列：
- 最小宽度：200px。
- 最大宽度：400px。

第二列：
- 占据剩余可分配空间。
####  minmax() 与 fr 结合
```css
.container {
    display: grid;
    grid-template-columns:
        repeat(3, minmax(200px, 1fr));
}
```
表示三列：
- 每列最小宽度 200px。
- 可以根据剩余空间扩大。

如果容器太窄，三列最小宽度总和可能超过容器宽度。这种情况下可能产生溢出。
## 5.gap：网格间距
![](assets/Grid-12.png)
表示行和列之间的间距都是 20px。
也可以分别设置：
```css
.container {
    row-gap: 20px;
    column-gap: 30px;
}
```
## 6.grid-template-areas：网格区域命名
允许我们通过字符串定义网页区域。
![](assets/Grid-13.png)
```vue
<template>
  <div class="app">
    <div class="page">
      <header class="header">顶部导航</header>
      <aside class="sidebar">侧边栏</aside>
      <main class="main">主体内容</main>
      <footer class="footer">底部信息</footer>
    </div>
  </div>
</template>  

<script setup></script>  

<style lang="less" scoped>
.page {
  min-height: 100vh; /* 给一个基准高度 */
  display: grid;

  // 设置2列和3行的网格布局
  grid-template-columns: 200px 1fr;
  grid-template-rows: 100px 1fr 60px;
  grid-template-areas:
    'header header'
    'sidebar content'
    'footer footer';
  
  .header {
    grid-area: header;
    background-color: #151515;
  }
  .sidebar {
    grid-area: sidebar;
    background-color: #6376e1;
  }
  .main {
    grid-area: content;
    background-color: #bab6b6;
  }
  .footer {
    grid-area: footer;
    background-color: #a2dfbb;
  }
}
</style>
```
**grid-template-areas 特点**
- 可以直观描述页面布局。
- 可以让一个元素占据多个网格单元。
- 可以通过修改区域字符串调整页面布局。
- 可以结合媒体查询实现响应式布局。

注意：区域名称必须形成矩形区域，不能设计成不规则形状。
## 7.Grid 其他属性

| 属性                | 作用                               |
| ----------------- | -------------------------------- |
| grid-column       | 设置项目占据哪些列                        |
| grid-row          | 设置项目占据哪些行                        |
| grid-area         | 设置项目所在区域                         |
| grid-auto-flow    | 控制自动放置方向                         |
| grid-auto-columns | 控制隐式列尺寸                          |
| grid-auto-rows    | 控制隐式行尺寸                          |
| justify-items     | 控制项目在单元格内的水平方向对齐                 |
| align-items       | 控制项目在单元格内的垂直方向对齐                 |
| place-items       | 同时设置 align-items 和 justify-items |
```css
.item {
    grid-column: 1 / 3;
}
```
表示项目从第一条列网格线开始，到第三条列网格线结束，也就是跨越两列。
```css
.item {
    grid-row: 1 / 3;
}
```
表示项目跨越两行。
# 三、Flex 与 Grid 如何选择

|实际场景|推荐布局|
|---|---|
|顶部导航栏|Flex|
|用户头像与用户名|Flex|
|按钮排列|Flex|
|卡片网格|Grid|
|数据统计面板|Grid|
|后台页面整体框架|Grid 或 Flex|
|表单内部排列|Flex 或 Grid|
|图片画廊|Grid|
建议：**整体页面结构优先考虑 Grid，组件内部的一维排列优先考虑 Flex。**
# 四、Grid 高级布局

## 1.Grid 网格线与跨行跨列
```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-template-rows: repeat(2, 100px);
}
```
创建一个三列两行的网格。
如果希望某个项目占据两列，或者占据两行，就需要理解 Grid 的网格线。

Grid 会根据行和列划分出网格线。
```css
grid-template-columns: repeat(3, 1fr);
```
![](assets/Grid-14.png)
实际上产生四条纵向网格线，会产生三条横向网格线。
## 2. grid-column：控制项目占据哪些列
```css
.item {
    grid-column: 起始网格线 / 结束网格线;
}
```
![](assets/Grid-15.png)
表示从第一条列网格线开始，到第三条列网格线结束。
简写：
```css
.item {
    grid-column: span 2;
}
```
表示这个项目跨越两列。
## 3. grid-row：控制项目占据哪些行
```css
.item {
    grid-row: 1 / 3;
}
```
![](assets/Grid-16.png)
表示从第一条行网格线开始，到第三条行网格线结束，也就是占据两行。
## 4. grid-area：同时控制行列
```css
.item {
    grid-area: 1 / 1 / 3 / 3;
}
```
四个参数依次代表：
```css
grid-area:
    起始行 / 起始列 / 结束行 / 结束列;
```
## 5.grid-auto-flow：自动排列方向
Grid 会自动安排项目的位置。默认情况下：
```css
grid-auto-flow: row;
```
表示按照行的方向依次排列。
```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-auto-flow: row;
}
```
![](assets/Grid-17.png)
```css
grid-auto-flow: column;
```
则会优先沿列方向自动放置项目
![](assets/Grid-18.png)
```css
grid-auto-flow: row dense;
```
`dense` 表示浏览器可以尝试用后面的较小项目填补前面留下的空隙。

**Note**：dense 可能让视觉顺序与 DOM 顺序不一致，因此要考虑可访问性和阅读顺序。
## 6.Grid 项目对齐
区分三个概念：
- 项目在网格单元格内部如何对齐。
- 所有网格轨道如何在容器中排列。
- 单个项目如何单独对齐。
### **①justify-items：水平方向对齐**
```css
.container {
    display: grid;
    justify-items: center;
}
```
常用值：

| 值       | 作用     |
| ------- | ------ |
| start   | 靠起点    |
| end     | 靠终点    |
| center  | 居中     |
| stretch | 拉伸，默认值 |
![](assets/Grid-19.png)
### **②align-items：垂直方向对齐**
```css
.container {
    display: grid;
    align-items: center;
}
```
![](assets/Grid-20.png)
### **③place-items：简写属性**
```css
.container {
    display: grid;
    place-items: center;
}
```
相当于：
```css
.container {
    align-items: center;
    justify-items: center;
}
```
### **④justify-content 与 align-content**
这两个属性与 Flex 中的同名属性有相似之处，但 Grid 中主要用于控制整个网格轨道在容器中的分布。
```css
.container {
    display: grid;
    justify-content: center;
    align-content: center;
}
```
它们控制的是网格整体，而不是每个项目在单元格内部的对齐。
### **⑤place-content**
```css
.container {
    place-content: center;
}
```
相当于：
```css
.container {
    align-content: center;
    justify-content: center;
}
```
如果网格轨道已经占满容器，没有剩余空间，那么这些空间分配方式可能看不出明显效果。

# 五、Grid 与 Flex 混合布局
**Grid 负责整体结构，Flex 负责组件内部排列**，是常见的组合。
![](assets/Grid-21.png)
页面整体使用 Grid，导航和卡片内部使用 Flex 或 Grid。

|页面区域|推荐技术|
|---|---|
|页面整体|Grid|
|顶部导航|Flex|
|侧边栏菜单|Flex column|
|数据统计卡片|Grid|
|卡片内部图标和文字|Flex|
|表格工具栏|Flex|
|图表与列表区域|Grid|
# 五、响应式设计
## 1. 响应式设计
同一个网页，在不同尺寸的设备上应该呈现不同的布局。
![](assets/Grid-22.png)

响应式设计的核心目标：
- 不同屏幕尺寸下都能正常显示。
- 减少横向滚动。
- 内容和操作区域易于使用。
- 合理调整字体、间距和布局。
## 2. 媒体查询
媒体查询（Media Queries）允许 CSS 根据设备或视口条件应用不同样式。
基本语法：
```css
@media (条件) {
    /* 满足条件时执行 */
}
```
例如：
```css
@media (max-width: 768px) {
    .container {
        flex-direction: column;
    }
}
```
含义：当视口宽度小于或等于 768px 时，容器改为垂直排列。

**常见断点:** 断点是指布局发生变化的屏幕宽度。

| 设备场景     | 参考断点      |
| -------- | --------- |
| 小屏手机     | 480px     |
| 手机和平板过渡  | 768px     |
| 平板和小型笔记本 | 1024px    |
| 桌面端      | 1200px 以上 |

```css
/* 默认：桌面布局 */
.container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
}

/* 平板：两列 */
@media (max-width: 1024px) {
    .container {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* 手机：一列 */
@media (max-width: 600px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```
注意 CSS 的层叠规则：这里使用的是 max-width，因此屏幕越窄，会同时满足更多媒体查询条件。后面的规则会覆盖前面的同等优先级声明。
## 3. 移动优先设计（Mobile First）
移动优先设计：先编写移动端样式，再逐步增强大屏幕布局。
```css
/* 默认：手机端 */
.card-list {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
}

/* 平板 */
@media (min-width: 768px) {
    .card-list {
        grid-template-columns: repeat(2, 1fr);
    }
}

/* 桌面 */
@media (min-width: 1200px) {
    .card-list {
        grid-template-columns: repeat(4, 1fr);
    }
}
```
这样代码逻辑更清楚：
- 手机：一列。
- 平板：两列。
- 桌面：四列。
## 4. 响应式设计中的其他概念

### ①viewport
在 HTML 中设置：
```html
<meta name="viewport"
      content="width=device-width, initial-scale=1.0">
```
它让移动设备按照设备实际宽度进行视口布局。
### ②相对单位

| 单位  | 含义            |
| --- | ------------- |
| %   | 相对于参考尺寸       |
| rem | 相对于根元素字体大小    |
| em  | 相对于当前元素相关字体尺寸 |
| vw  | 视口宽度的 1%      |
| vh  | 视口高度的 1%      |
| fr  | Grid 可分配空间比例  |
### ③图片自适应
```css
img {
    max-width: 100%;
    height: auto;
}
```
避免图片宽度超过父容器。
### ④限制内容最大宽度
```css
.container {
    width: 100%;
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}
```
这样可以避免超宽屏幕下内容铺得过开。
## 5.响应式 Grid 的高级写法
Grid 可以在不编写媒体查询的情况下实现很多自适应布局。
```css
.card-list {
    display: grid;
    grid-template-columns:
        repeat(auto-fit, minmax(220px, 1fr));
    gap: 20px;
}
```
```css
repeat(auto-fit, ...)
```
根据可用空间自动安排列数。
```css
minmax(220px, 1fr)
```
每列至少 220px，最大可以分配剩余空间。

这样就实现了：
- 容器宽度大：显示更多列。
- 容器宽度小：自动减少列数。
- 剩余空间：自动分配。

不过，这种方式并不能替代所有媒体查询。
例如，移动端侧边栏需要变成抽屉菜单、导航项目需要隐藏或折叠时，仍然需要额外的响应式规则和交互逻辑。
