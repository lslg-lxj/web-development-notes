---
created: 2026-12-07
type: knowledge
status: learning
tags:
  - programming
---
# 一、Float 浮动布局
## 1.为什么需要浮动布局
在早期网页开发中，开发者经常需要实现这样的效果：
![](assets/float.png)
即：
- 左边是图片，右边是文字。
- 左边是侧边栏，右边是文章。
- 两个模块横向排列。
最初，CSS 提供了 `float` 属性来实现这类效果
## 2.float 基本概念
float(浮动)有三个常见取值：

|属性值|作用|
|---|---|
|left|向左浮动|
|right|向右浮动|
|none|不浮动，默认值|
![](assets/float-1.png)
## 3.float 的特点
浮动与普通的 `display` 排列方式不完全相同。
有两个重要特点：
1. 浮动元素会脱离普通流中的常规块级布局。
2. 后续行内内容可以环绕浮动元素排列。
```html
<div class="container">
    <div class="image">图片</div>

    <p>
        CSS 是一种用于描述 HTML 文档表现形式的样式表语言。
        它可以控制颜色、字体、间距以及页面布局。
        通过 CSS，我们可以构建丰富的网页界面。
    </p>
</div>
```
```css
.image {
    width: 120px;
    height: 120px;
    background-color: #409eff;

    float: left;
    margin-right: 15px;
}
```
![](assets/float-2.png)

文字可以环绕左侧浮动元素。这也是 float 与普通 Flex 布局的一个重要区别。
Float 最初主要是为文字环绕图片等排版场景设计，并不是现代网页整体布局的首选方案。
## 4.float 的问题：高度塌陷
![](assets/float-3.png)

浮动元素不参与普通流中的常规块级高度计算。
于是父元素可能计算出一个很小的高度，导致背景区域没有包含子元素。
使用BFC解决float高度塌陷问题
## 5.清除浮动的三种方法
### 方法一：给父元素设置 overflow
```css
.parent {
    overflow: hidden;
}
```
这样可以建立 BFC，使父元素包含内部浮动元素。
不过，`hidden` 也可能裁剪超出父元素的内容。
### 方法二：使用伪元素清除浮动
这是经典的 clearfix 写法。
```css
.clearfix::after {
    content: "";
    display: block;
    clear: both;
}
```
```html
<div class="parent clearfix">
    <div class="child"></div>
</div>
```

原理：
- `::after` 创建一个伪元素。
- `display: block` 让它成为块级盒子。
- `clear: both` 让它排列在前面浮动元素的下方。
- 父元素因此可以包含浮动元素的高度。
### 方法三：使用 display: flow-root
这是现代 CSS 中更直接的方案。
```css
.parent {
    display: flow-root;
}
```
它会为父元素创建一个 BFC，从而包含内部浮动元素。