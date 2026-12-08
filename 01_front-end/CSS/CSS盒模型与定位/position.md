---
created: 2026-12-07
type: knowledge
status: learning
tags:
  - programming
---
# 一、普通文档流（Normal Flow）
## 1. 什么是文档流
浏览器在解析 HTML 时，会按照一定的规则安排元素的位置。
默认情况下，元素==按照正常的布局规则排列==，这种布局方式称为普通文档流。
![](assets/position.png)
为什么它们从上到下依次排列？
答：因为 div 默认是块级元素（block），块级元素在普通流中会从新的一行开始布局。
## 2. 块级元素与行内元素
**块级元素：**
```html
<div>第一个</div>
<div>第二个</div>
<div>第三个</div>
```
普通流中通常从上到下排列。

**行内元素：**
```html
<span>HTML</span>
<span>CSS</span>
<span>JavaScript</span>
```
通常从左到右排列，空间不足时换行。
![](assets/position-1.png)
## 3. 脱离文档流
普通流中的元素会参与页面布局。但是某些 CSS 定位方式可以让元素脱离普通文档流。主要包括：
- `position: absolute`
- `position: fixed`
- `float` 也会改变普通流中的布局行为，但它不是 position 定位方式。

脱离文档流之后，元素不再按照普通流原来的位置占据布局空间。
![](assets/position-2.png)
**Note**：relative和 sticky不会像 absolute、fixed 那样直接让元素完全脱离普通流。
# 二、CSS 定位机制
CSS 中通过 `position` 属性控制元素的定位方式。
```css
.box {
    position: static;
}
```
CSS 中五种常见定位方式：

|定位方式|含义|是否脱离普通流|
|---|---|---|
|static|静态定位|否|
|relative|相对定位|否|
|absolute|绝对定位|是|
|fixed|固定定位|是|
|sticky|粘性定位|否|
## 1.static：静态定位
`static` 是元素的默认定位方式。
```css
.box {
    position: static;
}
```
意味着：
- 元素按照普通文档流排列。
- 不会根据 top、left 等属性进行偏移。
- 不会因为 position 属性而脱离文档流。
![](assets/position-3.png)
设置了left和top,但元素不会因此移动,因为static不支持通过这些定位偏移量改变位置。
**position:static  默认正常布局。**
## 2.relative：相对定位
允许元素相对于自己原来的位置进行偏移。
![](assets/position-4.png)
relative三个重要特点：
1. 元素仍然保留原来的布局空间。
2. 可以通过 top、right、bottom、left 调整视觉位置。
3. ==经常用来作为 absolute 元素的定位参照物。==
![](assets/position-5.png)
## 3.absolute：绝对定位
会让元素脱离普通文档流，并相对于其最近的定位祖先元素进行定位。
这里的定位祖先通常指 position 不为 static 的祖先元素。
![](assets/position-6.png)
**为什么要设置父元素 relative**
 `.container` 是最近的定位祖先，所以 `.box` 以它作为定位参照。
如果删除：
```css
.container {
    position: relative;
}
```
那么 `.box` 就可能找到更外层的定位祖先，若没有符合条件的祖先，则通常相对于初始包含块定位。
```css
.parent {
    position: relative;
}

.child {
    position: absolute;
}
```
这是一种经典的布局模式。

**absolute 的应用场景：**
- 卡片右上角的通知标记。
- 图片上的文字。
- 弹出菜单。
- 下拉列表。
- 图标定位。
- 徽章和角标。
![](assets/position-7.png)

## 4.fixed：固定定位
它通常相对于浏览器视口定位，不会随着页面正常滚动而移动。
```css
.back-top {
    position: fixed;
    right: 30px;
    bottom: 30px;
}
```
这样就可以让返回顶部按钮始终显示在屏幕右下角。
![](assets/position-8.png)

**fixed 特点:**
- 脱离普通文档流。
- 通常相对于视口定位。
- 页面滚动时位置保持不变。
- 不会因为普通文档流中的元素变化而自动占据空间。

**Note：** 如果 fixed 元素的祖先元素设置了某些属性，例如非 none 的 `transform`，可能会改变它的固定定位包含块。因此，fixed 不一定永远以视口为参照。

**应用场景：**
- 固定顶部导航栏。
- 返回顶部按钮。
- 固定客服入口。
- 页面右下角悬浮工具栏。
## 5.sticky：粘性定位
`sticky` 可以理解为：**元素在正常文档流中排列，当滚动到指定位置时，元素开始像固定元素一样停留。**
```css
.header {
    position: sticky;
    top: 0;
}
```
**sticky 特点:**
1. 元素最初仍然参与普通文档流。
2. 滚动到指定阈值后，开始粘附。
3. 通常需要设置 top、bottom、left 或 right 中的至少一个阈值。
4. 粘附范围受到最近滚动容器及其包含块约束。
```css
.nav {
    position: sticky;
    top: 0;
    background-color: white;
}
```
这段代码可以实现粘性导航栏。

**sticky有时不生效原因:**
- 没有设置 `top` 或其他粘附阈值。
- 父容器高度不够，没有足够滚动空间。
- 祖先元素设置了不合适的 `overflow`，改变了滚动容器。
- 粘性元素的尺寸超过可用空间。
- 粘性定位受到包含块边界限制。
# 三、z-index：CSS 层叠顺序
**Question**：如果两个元素发生重叠，浏览器应该让谁显示在上面？
这就需要使用 `z-index`。
## 1. 什么是 z-index
`z-index` 用于控制定位元素在层叠方向上的显示顺序。
![](assets/position-9.png)
数值越大，通常越靠近用户。但是`z-index` 不是简单地让所有元素进行全局数字比较。它还受到层叠上下文（Stacking Context）的限制。
### **层叠上下文**
可以把层叠上下文理解为一个独立的图层空间。
```html
<div class="parent">
    <div class="child">子元素</div>
</div>

<div class="other">另一个元素</div>
```
```css
.parent {
    position: relative;
    z-index: 1;
}

.child {
    position: absolute;
    z-index: 9999;
}

.other {
    position: relative;
    z-index: 2;
}
```
误以为：子元素的 z-index 是 9999，应该显示在最上面。
但实际上，`.child` 被限制在 `.parent` 创建的层叠上下文中。`.parent` 的整体层级是 1，而 `.other` 的层级是 2。因此，整个 `.other` 层叠上下文会显示在 `.parent` 上面。
![](assets/position-10.png)

**创建层叠上下文的情况：**
- 根元素 html。
- `position: absolute` 或 `relative` 且 `z-index` 不是 `auto`。
- `position: fixed` 或 `sticky`。
- `opacity` 小于 1。
- `transform` 不为 `none`。
- `filter` 不为 `none`。
- `isolation: isolate`。
- 某些使用 `will-change` 等属性的情况。

开发中常见的问题：明明设置了很大的 `z-index`，为什么弹窗还是被其他元素遮挡？
这种情况很可能就是层叠上下文导致的。
**解决方案**：先检查元素自身的层叠上下文，再检查它的祖先层叠上下文。不要一味地把 z-index 改成 999999。
# 三、BFC：块级格式化上下文
BFC 全称：**Block Formatting Context（块级格式化上下文）**
## 1. BFC 要解决什么问题？
```html
<div class="parent">
    <div class="child"></div>
</div>
```
![](assets/position-11.png)
发现：父元素没有按照子元素的高度自动撑开。
原因：`float` 元素会脱离普通流中的常规块级布局，普通流父元素在计算自身高度时可能不会把浮动子元素的高度计算进去。
![](assets/position-12.png)
## 2. BFC 
BFC 可以理解为一个独立的块级布局环境。在这个环境中：
- 内部元素按照块级格式化规则进行布局。
- 内部浮动元素可以参与 BFC 容器的高度计算。
- 外部元素不会随意干扰内部的布局。
- BFC 之间具有一定的布局隔离效果。
可以理解为：**给一组元素创建一个相对独立的布局区域。**
## 3. 创建 BFC

| 方式                      | 示例                   |
| ----------------------- | -------------------- |
| overflow 非 visible/clip | `overflow: hidden`   |
| display: flow-root      | `display: flow-root` |
| float                   | `float: left`        |
| position                | `absolute`、`fixed`   |
| display                 | `inline-block`       |

**Note：** 这些方式的副作用不同，不应为了创建BFC而随意使用 absolute 或 float。
现代开发中，更推荐：
```css
.parent {
    display: flow-root;
}
```
这是一个比较直接、语义清晰的创建 BFC 的方式。
## 4. BFC 解决高度塌陷
![](assets/position-13.png)
## 5. BFC 阻止外边距合并
两个相邻块级元素的垂直 margin 可能发生合并。
而通过创建不同的 BFC，可以隔离部分外边距合并行为。
```html
<div class="parent">
    <p>子元素</p>
</div>
```
```css
.parent {
    display: flow-root;
    background-color: #dbeafe;
}

p {
    margin-top: 30px;
}
```
此时子元素的 margin 不会像普通情况下那样与父元素的 margin 合并到父元素外部。
Note：BFC 不能简单理解为所有 margin 都不会合并。它主要改变参与块级格式化上下文的元素之间的特定外边距合并关系。
## 6. BFC应用场景

| 场景      | 解决的问题      |
| ------- | ---------- |
| 包含浮动元素  | 防止父元素高度塌陷  |
| 布局隔离    | 避免部分浮动布局干扰 |
| 阻止外边距合并 | 控制元素之间的间距  |
