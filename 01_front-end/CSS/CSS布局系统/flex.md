---
created: 2026-12-07
type: knowledge
status: learning
tags:
  - programming
---
# 一、Flex

## 1. 为什么需要 Flex？
回顾之前学习的布局方式：
- 普通文档流：元素默认从上到下排列。
- Float：可以实现浮动布局，但容易出现高度塌陷等问题。
- Position：可以精确控制元素位置，但不适合大规模常规布局。

例如，想实现以下布局：
![](assets/flex.png)
如果使用传统 Float，需要考虑浮动、清除浮动、宽度计算等问题。
而使用 Flex：
```css
.container {
    display: flex;
}
```
三个子元素就可以自动按照 Flex 规则排列。这就是 Flex 的优势。
## 2. Flex 的定义
Flex 是 Flexible Box Layout 的缩写，即弹性盒子布局。它是一种一维布局模型。
所谓一维布局，就是主要沿着一个方向排列元素：
- 水平方向。
- 垂直方向。
Flex 可以控制：
- 元素排列方向。
- 元素之间的距离。
- 元素对齐方式。
- 元素尺寸分配。
- 元素换行行为。
## 3. 开启 Flex
```css
.container {
    display: flex;
}
```
设置 `display: flex` 的元素称为 Flex 容器（Flex Container）。
它的直接子元素称为 Flex 项目（Flex Items）。
```html
<div class="container">
    <div class="item">HTML</div>
    <div class="item">CSS</div>
    <div class="item">Vue3</div>
</div>
```
```css
.container {
    display: flex;
}
```
这里：
- container 是 Flex 容器。
- 三个 item 是 Flex 项目。
![](assets/flex-1.png)
# 二、主轴与交叉轴
## 1. 主轴是什么？
主轴就是 Flex 项目主要排列的方向。
默认情况下：主轴是水平方向，从左向右。
```css
.container {
    display: flex;
    flex-direction: row;
}
```
![](assets/flex-2.png)
## **2. 交叉轴是什么？**
交叉轴就是与主轴垂直的方向。当主轴是水平方向时，交叉轴就是垂直方向。
![](assets/flex-3.png)
总结：
- 主轴：由 `flex-direction` 决定。
- 交叉轴：始终与主轴垂直。
- `justify-content`：控制主轴方向上的对齐。
- `align-items`：控制交叉轴方向上的对齐。
## 1.flex-direction：主轴方向
`flex-direction` 用来决定 Flex 项目的排列方向。
有四个常用值：row、
### ①row：默认值
```css
.container {
    display: flex;
    flex-direction: row;
}
```
![](assets/flex-4.png)
### ②row-reverse：反向排列
```css
.container {
    display: flex;
    flex-direction: row-reverse;
}
```
![](assets/flex-5.png)
### ③column：垂直排列*
```css
.container {
    display: flex;
    flex-direction: column;
}
```
![](assets/flex-6.png)
### ④column-reverse：反向垂直排列
```css
.container {
    display: flex;
    flex-direction: column-reverse;
}
```
![](assets/flex-7.png)

Note：reverse 会改变视觉排列顺序，但不一定改变 HTML 的 DOM 顺序、键盘焦点顺序和屏幕阅读器读取顺序。因此不要随意用它替代合理的 HTML 结构。
## 2.justify-content：主轴对齐
控制 Flex 项目在主轴方向上的排列和空间分配。
```css
.container {
    display: flex;
    justify-content: center;
}
```
### ①flex-start
默认值，元素靠主轴起点排列。
```css
justify-content: flex-start;
```
![](assets/flex-10.png)
### ②flex-end
元素靠主轴终点排列。
```css
justify-content: flex-end;
```
![](assets/flex-11.png)
### ③center
元素在主轴方向居中。
```css
justify-content: center;
```
![](assets/flex-12.png)
### ④space-between
两端对齐，==项目之间==平均分配剩余空间。
```css
justify-content: space-between;
```
![](assets/flex-13.png)
### ⑤space-around
每个项目左右分配相等的空间。
```css
justify-content: space-around;
```
![](assets/flex-14.png)
### ⑥space-evenly
所有项目之间以及两端的空间都相等。
```css
justify-content: space-evenly;
```
![](assets/flex-15.png)

**Note**：这些空间分配方式只有在主轴存在剩余空间时才有明显效果。
## 3.align-items：交叉轴对齐
默认：
```css
.container {
    display: flex;
    align-items: stretch;
}
```
有五种常见取值。
### ①stretch：拉伸
项目在交叉轴方向上拉伸，以填充容器的可用空间（前提是对应尺寸没有被其他设置限制）。
```css
align-items: stretch;
```
![](assets/flex-16.png)
### ②flex-start：交叉轴起点
```css
align-items: flex-start;
```
![](assets/flex-17.png)
### ③flex-end：交叉轴终点
```css
align-items: flex-end;
```
![](assets/flex-18.png)
### ④center：交叉轴居中
```css
align-items: center;
```
![](assets/flex-19.png)
### ⑤baseline：基线对齐
```css
align-items: baseline;
```
它会让不同字体大小的项目按照文本基线对齐。
![](assets/flex-20.png)
![](assets/flex-21.png)
**最重要的组合：水平和垂直同时居中**
```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
}
```
当主轴是默认的 row 时，它可以让子元素在容器中水平、垂直居中。
![](assets/flex-9.png)
Note：如果把 `flex-direction` 改成 `column`，主轴与交叉轴会交换，因此两个属性对应的方向也会交换。
## 4.flex-wrap：是否换行
前面都是在一行中排列项目。如果项目太多，容器空间不足怎么办？
这时就需要 `flex-wrap`。
### ①nowrap：不换行
默认值：
```css
.container {
    display: flex;
    flex-wrap: nowrap;
}
```
项目会尽量保持在同一行，可能压缩尺寸，也可能溢出。
![](assets/flex-23.png)
![](assets/flex-22.png)
### ②wrap：允许换行
```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```
空间不足时，项目可以换到下一行。
![](assets/flex-24.png)
### ③wrap-reverse：反向换行
```css
.container {
    display: flex;
    flex-wrap: wrap-reverse;
}
```
换行后的交叉轴方向反转。
![](assets/flex-25.png)
## 5.align-content：多行交叉轴对齐
和 `align-items`区别:
- `align-items`：控制每一行内部项目在交叉轴上的对齐。
- `align-content`：控制多行之间在交叉轴上的整体空间分配。

Note：`align-content` 通常需要同时满足以下条件才会明显生效：
1. Flex 容器允许换行。
2. 已经形成多行。
3. 交叉轴方向存在剩余空间。
```css
.container {
    display: flex;
    flex-wrap: wrap;
    align-content: space-between;
}
```
常见取值：
- flex-start
- flex-end
- center
- space-between
- space-around
- space-evenly
- stretch
**特别注意：只有一行的 Flex 容器，通常没有多行内容可供 align-content 分配。**
![](assets/flex-26.png)
## 6.gap：项目之间的间距
`gap` 是非常实用的属性。以前可能这样设置项目间距：
```css
.item {
    margin-right: 20px;
}
```
但最后一个项目也会产生右侧 margin。现在可以直接使用：
```css
.container {
    display: flex;
    gap: 20px;
}
```
这样就能统一控制项目之间的间距。
也可以分别控制：
```css
.container {
    display: flex;
    row-gap: 20px;
    column-gap: 30px;
}
```
- row-gap：行与行之间的距离。
- column-gap：列与列之间的距离。
对于多行 Flex 布局，这两个属性尤其有用。
![](assets/flex-27.png)


# 三、Flex高级属性

## 1.Flex 项目尺寸分配
```css
.container {
    display: flex;
}
```
这让容器的直接子元素成为 Flex 项目(items)。
假设父容器宽度为 900px，内部有三个子元素：
```css
<div class="container">
    <div class="item">A</div>
    <div class="item">B</div>
    <div class="item">C</div>
</div>
```
```css
.container {
    display: flex;
    width: 900px;
}

.item {
    width: 200px;
}
```

三个子元素总宽度：$$200\times3=600px$$
父容器还剩：$$900-600=300px$$那剩余的 300px 应该分配给谁？这就是接下来要解决的问题。
Flex 提供了三个重要的属性：

| 属性          | 作用              |
| ----------- | --------------- |
| flex-grow   | 控制剩余空间如何分配      |
| flex-shrink | 控制空间不足时如何收缩     |
| flex-basis  | 设置 Flex 项目的基础尺寸 |
简单理解：**grow 负责放大，shrink 负责收缩，basis 负责确定基础尺寸。**
## 2.flex-grow：放大比例
`flex-grow` 用于控制 Flex 项目如何分配容器中的剩余正空间。
默认值：
```css
flex-grow: 0;
```
表示项目不会主动按照 grow 规则分配剩余空间。
```css
.item {
    flex-grow: 1;
}
```
表示该项目参与剩余空间的分配。
```html
<div class="container">
    <div class="item item1">A</div>
    <div class="item item2">B</div>
    <div class="item item3">C</div>
</div>
```
```css
.container {
    display: flex;
    width: 900px;
}

.item {
    width: 200px;
    flex-grow: 1;
}
```

三个元素的基础宽度：$$200\times3=600px$$剩余空间：900-600=300px
三个项目的 grow 值都是 1，因此：$$300\div3=100px$$最终每个项目宽度：200+100=300px
![](assets/flex-28.png)

![](assets/flex-29.png)

现在修改：
```css
.item1 {
    flex-grow: 1;
}

.item2 {
    flex-grow: 2;
}

.item3 {
    flex-grow: 3;
}
```
grow 总和：1+2+3=6
剩余空间：300px
分配结果：

|项目|grow|分配空间|最终宽度|
|---|---|---|---|
|A|1|50px|250px|
|B|2|100px|300px|
|C|3|150px|350px|

计算公式：$$\text{分配空间}_i= \frac{grow_i}{\sum grow}\times\text{剩余空间} $$三个项目的最终宽度比例为 250:300:350。
![](assets/flex-30.png)

Note：这里的计算假设没有触发 min-width、max-width 等尺寸限制，也没有其他因素改变最终分配。

**flex-grow 实际应用:**
- 左侧侧边栏宽度固定。
- 右侧内容区域自动占据剩余空间。
```css
.layout {
    display: flex;
}

.sidebar {
    width: 240px;
}

.main {
    flex-grow: 1;
}
```
这里 `.main` 会自动占据剩余空间。这是后面 Vue3 项目中非常常见的写法。
## 3.flex-shrink：收缩比例
flex-shrink用于控制当 Flex 项目总基础尺寸超过容器空间时，如何分配负空间。
默认值：
```css
flex-shrink: 1;
```
表示允许项目收缩。
```css
.container {
    display: flex;
    width: 600px;
}

.item {
    width: 300px;
}
```
三个项目总宽度：$$300\times3=900px$$但是父容器只有 600px。
因此产生：900-600=300px 的负空间。浏览器需要对项目进行收缩。
默认平均收缩的情况：在尺寸和收缩条件相同的情况下，每个项目收缩 100px。
最终：300-100=200px
![](assets/flex-31.png)
现在修改：
```css
.item1 {
    flex-shrink: 1;
}

.item2 {
    flex-shrink: 2;
}

.item3 {
    flex-shrink: 3;
}
```
**Note：** 这里不能直接认为收缩比例就是 1:2:3。
Flex 实际使用的是：$$\text{收缩权重}= flex\text{-}shrink\times flex\text{-}basis$$假设三个项目的基础宽度都是 300px。那么：

| 项目  | shrink | basis | 收缩权重 |
| --- | ------ | ----- | ---- |
| A   | 1      | 300   | 300  |
| B   | 2      | 300   | 600  |
| C   | 3      | 300   | 900  |

总权重：300+600+900=1800。负空间是 300px。
因此：
- A 收缩 50px。
- B 收缩 100px。
- C 收缩 150px。

|项目|原始宽度|收缩量|最终宽度|
|---|---|---|---|
|A|300px|50px|250px|
|B|300px|100px|200px|
|C|300px|150px|150px|
![](assets/flex-32.png)

**禁止项目收缩**
有时候希望某个元素始终保持固定宽度。例如后台系统的侧边栏：
```css
.sidebar {
    width: 240px;
    flex-shrink: 0;
}
```
表示侧边栏不参与 flex-shrink 收缩。这在后台管理系统中非常实用。
**Note：** 如果容器实在太窄，其他项目也无法继续收缩，那么整体仍可能发生溢出。
## 4.flex-basis：基础尺寸
flex-basis用来设置 Flex 项目在主轴方向上的初始尺寸。
```css
.item {
    flex-basis: 200px;
}
```
如果主轴是水平的，通常表示项目的基础宽度。
如果主轴是垂直的，通常表示项目的基础高度。
常见值：

| 值     | 含义                   |
| ----- | -------------------- |
| auto  | 根据项目的尺寸属性等确定基础尺寸     |
| 200px | 指定基础尺寸               |
| 30%   | 相对于 Flex 容器内主轴尺寸的百分比 |
| 0     | 将基础尺寸设置为零            |

**flex-basis 与 width 的区别**
```css
.item {
    width: 200px;
    flex-basis: 300px;
}
```
在默认的水平 Flex 布局下，`flex-basis` 会==优先决定== Flex 基础主轴尺寸。
因此基础尺寸是 300px，而不是 200px。

**Note：** flex-basis: auto 会参考对应主轴尺寸属性（例如 width），如果没有明确的尺寸，则会根据内容等因素确定。

**flex-basis: 0 的意义**
```css
.container {
    display: flex;
}

.item1 {
    flex-basis: 0;
    flex-grow: 1;
}

.item2 {
    flex-basis: 0;
    flex-grow: 1;
}
```
两个项目拥有相同的 grow 值，并且基础尺寸为 0，因此在没有尺寸限制和其他额外约束时，会平均分配可用空间。
## 5.flex：复合属性
```css
flex: grow shrink basis;
```
```css
.item {
    flex: 1 1 200px;
}
```
等价于：
```css
.item {
    flex-grow: 1;
    flex-shrink: 1;
    flex-basis: 200px;
}
```
**常见写法**

|写法|常见展开效果|
|---|---|
|`flex: 1`|`1 1 0%`|
|`flex: auto`|`1 1 auto`|
|`flex: none`|`0 0 auto`|
|`flex: 0 1 auto`|不放大，允许收缩|
|`flex: 1 0 200px`|可以放大，不收缩，基础尺寸 200px|

**Note：** 规范中单值数字形式的 basis 默认值是 `0%`，不要简单认为它永远等于 `0px`。在有些容器高度或尺寸不确定的情况下，两者表现可能不同。

**flex: 1**
```css
.layout {
    display: flex;
}

.sidebar {
    width: 240px;
    flex-shrink: 0;
}

.main {
    flex: 1;
}
```
`.main` 会占据剩余空间。
在 Vue3 项目中会经常遇到：
```css
.content {
    flex: 1;
    min-width: 0;
}
```
这里的 `min-width: 0` 也很重要。

因为 Flex 项目默认的最小尺寸可能受到内容的最小尺寸限制。如果内部存在长文本、表格等内容，可能导致项目无法按预期缩小。
`min-width: 0` 可以允许水平 Flex 项目缩小到比内容最小宽度更小的尺寸，再配合 `overflow` 处理溢出。

# 四、其他常见属性
## 1.order：改变排列顺序
`order` 用来控制 Flex 项目的视觉排列顺序。
默认值：
```css
order: 0;
```
数值越小，越靠前。
```css
.item1 {
    order: 3;
}

.item2 {
    order: 1;
}

.item3 {
    order: 2;
}
```
虽然 HTML 顺序是：A → B → C
但视觉顺序会变成：B → C → A
![](assets/flex-33.png)

**Note：**`order` 只改变视觉排列，不会改变 HTML DOM 顺序。因此要考虑键盘导航和屏幕阅读器的阅读顺序。
## 2.align-self：单独控制项目对齐
```css
.container {
    display: flex;
    align-items: center;
}
```
它控制的是所有 Flex 项目在交叉轴上的对齐。
如果只想让其中一个项目单独对齐呢？
```css
.container {
    display: flex;
    align-items: flex-start;
}

.item2 {
    align-self: center;
}
```
这样只有第二个项目垂直居中。
常见值：
- auto
- flex-start
- flex-end
- center
- baseline
- stretch
![](assets/flex-34.png)
