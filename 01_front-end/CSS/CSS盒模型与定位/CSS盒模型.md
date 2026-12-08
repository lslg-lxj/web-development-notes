---
created: 2026-12-07
type: knowledge
status: learning
tags:
  - programming
---
# 一、CSS 盒模型（Box Model）
## 1. 什么是盒模型
浏览器会把 HTML 元素看作一个矩形盒子。一个标准盒模型包含四部分：
![](assets/CSS核心属性-7.png)
从内到外：
1. Content：内容区域。
2. Padding：内边距。
3. Border：边框。
4. Margin：外边距。
## 2. 两种盒模型
CSS 中最重要的两种盒模型：
- content-box：标准盒模型。
- border-box：替代盒模型。
### ①标准盒模型：content-box
这是 `box-sizing` 的默认值。
![](assets/CSS核心属性-8.png)
实际宽度：
$$W=200+20\times2+5\times2=250px$$
### ②替代盒模型：border-box
![](assets/CSS核心属性-9.png)
内容区域实际宽度为：200-40-10=150px

**建议：现代项目统一使用 border-box**
```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```
这样设置尺寸时更加直观，也更容易控制布局。
# 二、CSS 边框属性（Border）
边框用于控制元素外围的线条。
## 1. border-width
控制边框宽度。
```css
.box {
    border-width: 2px;
}
```
## 2. border-style
控制边框样式。

|值|效果|
|---|---|
|solid|实线|
|dashed|虚线|
|dotted|点线|
|double|双线|
|none|无边框|
## 3. border-color
控制边框颜色。
```css
.box {
    border-color: #409eff;
}
```
## 4. border 复合属性
实际开发中通常直接使用：
```css
.box {
    border: 2px solid #409eff;
}
```
还可以分别设置四条边：
```css
.box {
    border-top: 2px solid red;
    border-right: 2px solid blue;
    border-bottom: 2px solid green;
    border-left: 2px solid orange;
}
```
![](assets/CSS核心属性-10.png)
## 5. border-radius：圆角

|写法|效果|
|---|---|
|`border-radius: 4px`|小圆角|
|`border-radius: 12px`|中等圆角|
|`border-radius: 20px`|大圆角|
|`border-radius: 50%`|圆形或椭圆形（取决于尺寸）|
![](assets/CSS核心属性-11.png)
## 6. outline：轮廓线
和 border 看起来相似，但有区别。
```css
input {
    outline: 2px solid blue;
}
```

|对比|border|outline|
|---|---|---|
|是否占据盒模型空间|是|否|
|是否可以单独设置四边|可以|不可以|
|是否影响元素尺寸|会|不会|
|常见用途|普通边框|焦点提示|
![](assets/CSS核心属性-12.png)
# 三、Margin 外边距
Margin 用于控制元素与其他元素之间的距离。
## 1. 基本用法
```css
.box {
    margin: 20px;
}
```
表示四个方向的外边距都是 20px。也可以分别设置：
```css
.box {
    margin-top: 10px;
    margin-right: 20px;
    margin-bottom: 30px;
    margin-left: 40px;
}
```
## 2. Margin 简写
### 一个值
```css
margin: 10px;
```
上下左右都是 10px。
### 两个值
```css
margin: 10px 20px;
```
- 第一个：上下。
- 第二个：左右。
### 三个值
```css
margin: 10px 20px 30px;
```
- 第一个：上。
- 第二个：左右。
- 第三个：下。
### 四个值
```css
margin: 10px 20px 30px 40px;
```
顺序是：上 → 右 → 下 → 左。
## 3. margin: 0 auto
```css
.container {
    width: 800px;
    margin: 0 auto;
}
```
表示：
- 上下外边距为 0。
- 左右外边距自动分配。
在一个具有足够可用宽度的块级容器中，这通常可以实现水平居中。
`margin: 0 auto` 并不能让元素在垂直方向自动居中。垂直居中使用 Flex 和 Grid 实现。
## 4. Margin 外边距合并
```css
.box1 {
    margin-bottom: 30px;
}

.box2 {
    margin-top: 20px;
}
```
两个普通块级元素在垂直方向相邻时，符合条件的外边距可能发生合并。
最终间距通常是：max(30px,20px)=30px

> [!NOTE]
> 外边距合并主要发生在普通块级流中的特定垂直方向，不是所有 margin 都会合并。
> Flex 和 Grid 布局中的项目外边距不会发生这种传统的垂直外边距合并。
# 四、Padding 内边距
Padding 用于控制元素内容与边框之间的距离。
## 1. Padding 简写
和 margin 一样，也支持四种写法。

|写法|含义|
|---|---|
|`padding: 10px`|四个方向|
|`padding: 10px 20px`|上下、左右|
|`padding: 10px 20px 30px`|上、左右、下|
|`padding: 10px 20px 30px 40px`|上右下左|
## 2. Margin 和 Padding 的区别

|对比|Margin|Padding|
|---|---|---|
|中文|外边距|内边距|
|作用|元素与外部元素的距离|内容与边框的距离|
|是否有背景|通常透明|显示元素背景|
|是否参与盒模型尺寸|不属于 border-box|属于 border-box|
|是否允许负值|允许|不允许|

# 五、Display 显示模式
不同 HTML 元素的默认显示行为不相同。例如：
- div 默认占据一整行。
- span 默认只占据内容所需空间。
- img 默认表现为行内替换元素。
这涉及 `display` 属性。
## 1. display: block（块级显示）
特点：
- 默认在新的一行开始。
- 默认会占据父容器可用宽度。
- 可以设置 width 和 height。
- 可以设置 margin 和 padding。
常见块级元素：
- div
- p
- h1～h6
- section
- header
- footer
## **2. display: inline（行内显示）**
特点：
- 不会独占一行。
- 多个元素可以排列在同一行。
- width 和 height 通常不对其产生预期的盒子尺寸效果。
- 水平 padding、margin 可以生效；垂直 padding 虽能绘制，但不会像块级盒子那样推动相邻行布局。
常见行内元素：
- span
- a
- strong
- em
## 3. display: inline-block（行内块）
特点：
- 可以和其他行内内容排列在同一行。
- 可以设置宽度和高度。
- 可以设置完整的内外边距。

典型应用：
- 技能标签。
- 导航按钮。
- 小型图标容器。
![](assets/CSS核心属性-13.png)
## 4. display: none
表示元素不参与页面布局，也不显示。
浏览器不会为这个元素保留布局空间。
## 5. visibility: hidden
也可以隐藏元素，但与 `display: none` 不同：
- 元素不可见。
- 原来的布局空间仍然保留。

两者区别：

|属性|是否显示|是否保留布局空间|
|---|---|---|
|display: none|否|否|
|visibility: hidden|否|是|
|opacity: 0|视觉上透明|是|

注意：`opacity: 0` 的元素仍可能响应鼠标事件，也可能接受键盘焦点。它不等于真正隐藏或禁用元素。
# 六、Overflow 溢出处理
有时候内容比容器大，就会出现溢出。当内容超过容器尺寸时，就会涉及 `overflow`。
## 1. overflow: visible
默认值。内容可以超出容器显示。
## 2. overflow: hidden
隐藏超出容器的部分。
常见用途：
- 图片裁剪。
- 卡片内容限制。
- 隐藏超出区域的装饰。
## 3. overflow: scroll
始终显示滚动机制，具体滚动条是否实际可见取决于浏览器和操作系统。
## 4. overflow: auto
当内容溢出时，提供滚动机制。
这是实际开发中非常常见的写法。
## 5. 分别控制水平和垂直溢出
```css
.box {
    overflow-x: auto;
    overflow-y: hidden;
}
```
- overflow-x：控制水平方向。
- overflow-y：控制垂直方向。
