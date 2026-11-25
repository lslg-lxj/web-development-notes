---
created: 2026-11-25
type: knowledge
status: learning
tags:
  - programming
---
内容：
- 理解 CSS 如何找到 HTML 元素
- 掌握基础选择器
- 掌握复合选择器
- 理解后代、子代、兄弟关系
- 掌握属性选择器
- 掌握伪类与伪元素
- 理解选择器优先级

# 一、CSS 选择器

## 1. 为什么需要选择器？
```css
h1 {
    color: red;
}
```
这里的 `h1` 就是选择器。它告诉浏览器：
**找到 HTML 中所有符合条件的 h1 元素，并将它们的文字颜色设置为红色。**
```html
<h1>我的个人主页</h1>
<h1>我的学习计划</h1>
<p>欢迎学习 CSS</p>
```
最终两个 h1 都会变成红色，而 p 不会发生变化。这就是选择器的作用。
## 2. CSS 选择器的分类
![](assets/CSS选择器-1.png)
# 二、基础选择器
## 1. 标签选择器（Element Selector）
根据 HTML 标签名称选择元素。
```text
标签名称 {
    属性: 属性值;
}
```
```html
<h1>标题一</h1>
<h1>标题二</h1>
<p>段落一</p>
<p>段落二</p>
```
```css
h1 {
    color: red;
}

p {
    color: blue;
}
```

效果：
- 所有 h1 变成红色。
- 所有 p 变成蓝色。

特点：
- 可以同时选择多个相同标签。
- 适合设置全局基础样式。
- 无法精准区分相同标签中的不同元素。

例如：页面中有十个 p，但只想修改其中一个，这时候就不适合使用标签选择器。

## 2. 类选择器（Class Selector）
```text
.类名 {
    属性: 属性值;
}
```
**Note：** CSS 中使用 `.` 表示类选择器， HTML 中使用 `class` 属性定义类名。
```html
<p class="red">第一段</p>
<p class="blue">第二段</p>
<p class="red">第三段</p>
```
```css
.red {
    color: red;
}

.blue {
    color: blue;
}
```
效果：
- 第一段红色。
- 第二段蓝色。
- 第三段红色。

> [!NOTE]
> 一个元素可以拥有多个类名
```html
<div class="card active large">
    个人信息卡片
</div>
```
这里的 div 同时拥有三个类：
- card
- active
- large

可以分别定义：
```css
.card {
    padding: 20px;
}

.active {
    border: 2px solid blue;
}

.large {
    width: 400px;
}
```
三个类的样式会共同作用于这个 div。
**开发建议:** 尽量使用有意义的类名，例如 `.user-card`、`.nav-menu`、`.login-button`。

## 3. ID 选择器（ID Selector）
ID 选择器根据 HTML 元素的 id 属性选择元素。
```text
#id名称 {
    属性: 属性值;
}
```
```html
<div id="header">网站头部</div>
<div id="footer">网站底部</div>
```
```css
#header {
    background-color: blue;
}

#footer {
    background-color: gray;
}
```
**Note：**
- CSS 使用 `#` 表示 ID 选择器。
- HTML 使用 `id` 属性定义 ID。
- 一个 HTML 文档中，ID 应保持唯一。
- ID 选择器的==优先级高于==类选择器。
- 开发中，CSS 样式通常==优先使用 class==，而不是大量使用 ID。

## 4. 通配符选择器（Universal Selector）
通配符使用 `*` 表示。它可以选择页面中的所有元素。
```css
* {
    margin: 0;
    padding: 0;
}
```
这段代码表示：将所有元素的外边距和内边距都设置为 0。
通常用于 CSS 初始化。

更推荐使用：
```css
*,
*::before,
*::after {
    box-sizing: border-box;
}
```
具体含义见：[[../CSS核心属性/CSS盒模型]]
# 三、复合选择器
```html
<div class="container">
    <h1>标题</h1>

    <div class="content">
        <p>第一段</p>
        <p>第二段</p>
    </div>

    <p>第三段</p>
</div>
```

对于复杂的页面结构如果我们只想修改 `.container` 内部的某些元素，就需要使用复合选择器。
## 1. 后代选择器（Descendant Selector）
```text
父选择器 后代选择器 {
    属性: 属性值;
}
```
```css
.container p {
    color: red;
}
```
表示选择 `.container` 内部所有 p 元素，不管它们嵌套多少层。
```html
<div class="container">
    <p>第一段</p>

    <div>
        <p>第二段</p>
    </div>
</div>
```
两个 p 都会变成红色。
## 2. 子代选择器（Child Selector）
```text
父选择器 > 子选择器 {
    属性: 属性值;
}
```
```css
.container > p {
    color: blue;
}
```
表示只选择 `.container` 的直接子元素 p。

**Note:**
- 空格：不管嵌套多少层，只要是后代就可以。
- `>`：只能选择直接子元素。
![](assets/CSS选择器-5.png)
## 3. 并集选择器（Grouping Selector）
当多个元素需要使用相同样式时，可以使用逗号。
```text
选择器1,
选择器2,
选择器3 {
    属性: 属性值;
}
```
```css
h1,
h2,
p {
    color: red;
}
```
表示 h1、h2 和 p 都变成红色。它的主要作用是减少重复代码。
## 4. 交集选择器（Compound Selector）
交集选择器可以同时满足多个选择条件。
```html
<p class="text">普通文本</p>
<p class="text active">激活文本</p>
<div class="text">普通容器</div>
```
```css
p.text {
    color: red;
}
```
表示同时满足：
- 标签是 p。
- 类名包含 text。
所以只有前两个 p 被选中。
```css
.text.active {
    color: blue;
}
```
表示同时具有 `text` 和 `active` 两个类名的元素。==这里没有空格！==
## 5. 相邻兄弟与通用兄弟选择器
**相邻兄弟选择器：**`+`
选择紧跟在某个元素后面的一个兄弟元素，并且必须符合指定选择器。
```css
h1 + p {
    color: red;
}
```
表示选择紧跟在 h1 后面的第一个 p 兄弟元素。

**通用兄弟选择器：**`~`
选择某个元素后面所有符合条件的兄弟元素。
```
h1 ~ p {
    color: blue;
}
```
表示选择 h1 后面所有符合条件的 p 兄弟元素。
![](assets/CSS选择器-2.png)
# 四、属性选择器
属性选择器可以根据 HTML 元素的属性及其值来选择元素。
## 1. 根据属性是否存在进行选择
```text
[属性名] {
    属性: 属性值;
}
```
```html
<input type="text">
<input type="password">
<input type="email">
```
```css
[type] {
    border: 2px solid blue;
}
```
表示选择所有具有 `type` 属性的元素。
## 2. 根据属性值进行选择
```text
[属性名="属性值"] {
    属性: 属性值;
}
```
```css
input[type="password"] {
    border-color: red;
}
```
只选择密码输入框。
## 3. 常见属性选择器
![](assets/CSS选择器-3.png)
```html
<a href="https://example.com">网站</a>
<a href="/about">关于我们</a>
<a href="/contact">联系我们</a>
```
```css
a[href^="https"] {
    color: green;
}

a[href^="/"] {
    color: blue;
}
```
以上设置的作用：区分外部链接和站内链接。

# 五、伪类选择器（Pseudo-classes）
## 1. 什么是伪类？
伪类用于选择处于特定状态的元素，或者符合特定结构条件的元素。
```text
选择器:伪类 {
    属性: 属性值;
}
```
**Note：** 伪类使用一个冒号 `:`。
## 2. 用户交互状态伪类
四个常用的伪类。

| 伪类         | 含义           |
| ---------- | ------------ |
| `:hover`   | 鼠标悬停         |
| `:active`  | 元素被激活，例如鼠标按下 |
| `:focus`   | 元素获得焦点       |
| `:visited` | 已访问过的链接      |
```css
button {
    background-color: #2563eb;
    color: white;
}

/* 鼠标悬停 */
button:hover {
    background-color: #1d4ed8;
}

/* 鼠标按下 */
button:active {
    transform: scale(0.96);
}

/* 输入框获得焦点 */
input:focus {
    border-color: #2563eb;
    outline: none;
}
```
可以理解成：元素本身没有变化，但它当前所处的状态不同，所以浏览器应用不同的样式。
## 3. 结构伪类
结构伪类可以根据元素在父元素中的位置进行选择。

| 伪类                   | 含义            |
| -------------------- | ------------- |
| `:first-child`       | 父元素的第一个子元素    |
| `:last-child`        | 父元素的最后一个子元素   |
| `:nth-child(n)`      | 父元素中的第 n 个子元素 |
| `:nth-last-child(n)` | 从后往前数第 n 个子元素 |
| `:only-child`        | 唯一子元素         |
| `:first-of-type`     | 同类型元素中的第一个    |
| `:last-of-type`      | 同类型元素中的最后一个   |
| `:nth-of-type(n)`    | 同类型元素中的第 n 个  |

```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
    <li>Vue</li>
</ul>
```
```css
li:first-child {
    color: red;
}

li:last-child {
    color: blue;
}

li:nth-child(2) {
    color: green;
}
```
效果：
- HTML：红色。
- CSS：绿色。
- Vue：蓝色。
### nth-child 的特殊用法
`nth-child()` 不仅支持数字，还支持公式。
```css
li:nth-child(odd) {
    background-color: #eee;
}

li:nth-child(even) {
    background-color: white;
}
```
其中：
- odd：奇数位置。
- even：偶数位置。
```css
li:nth-child(3n) {
    color: red;
}
```
表示选择第 3、6、9、12……个子元素。
```css
li:nth-child(2n + 1) {
    color: blue;
}
```
表示选择第 1、3、5、7……个子元素。

### 区分：nth-child 与 nth-of-type
```html
<div>
    <h2>标题</h2>
    <p>第一段</p>
    <p>第二段</p>
</div>
```
```css
p:nth-child(2) {
    color: red;
}
```
可以选中第一段，因为它是父元素的第二个子元素。
```css
p:nth-of-type(2) {
    color: blue;
}
```
可以选中第二段，因为它是父元素中第二个 p 元素。

**Note：nth-child 看所有兄弟元素的位置；nth-of-type 只看同类型元素的位置。**

## 4. 逻辑伪类
```css
/* 排除某个条件 */
p:not(.active) {
    color: gray;
}

/* 匹配任意一个指定选择器 */
:is(h1, h2, h3) {
    color: #2563eb;
}

/* 只在整个选择器列表都匹配时才生效 */
h1:has(+ p) {
    margin-bottom: 0;
}
```
含义：
- `:not()`：排除。
- `:is()`：简化选择器列表。
- `:has()`：根据后代或相对元素关系选择当前元素。
# 六、伪元素选择器（Pseudo-elements）
伪类选择特定状态或结构，伪元素则用于选择元素的某个特定部分，或者创建虚拟内容。
```text
选择器::伪元素 {
    属性: 属性值;
}
```
注意：伪元素通常使用两个冒号 `::`。
## 1. ::before
在元素内容之前创建一个虚拟内容。
```html
<div class="title">
    CSS 学习
</div>
```
```css
.title::before {
    content: "📚 ";
}
```
效果：📚 CSS 学习
这里的 emoji 并没有写在 HTML 中，而是通过 CSS 的 `content` 属性生成的。
## 2. ::after
在元素内容之后创建虚拟内容。
```css
.title::after {
    content: " →";
    color: blue;
}
```
应用场景：
- 装饰性图标
- 下划线效果
- 清除浮动（传统方法）
- 特殊视觉效果
## 3. 其他常用伪元素

|伪元素|作用|
|---|---|
|`::before`|元素内容之前|
|`::after`|元素内容之后|
|`::first-letter`|首字母|
|`::first-line`|第一行文本|
|`::selection`|用户选中的文本|
|`::placeholder`|输入框占位文本|
```css
p::first-letter {
    font-size: 30px;
    color: red;
}

input::placeholder {
    color: #999;
}
```

**伪类与伪元素的区别**
- 伪类：选择元素的某种状态或结构位置。
- 伪元素：选择元素的某个部分，或者生成虚拟内容。
# 七、选择器优先级（Specificity）
实际开发中，一个 HTML 元素可能同时匹配多个 CSS 规则。
```html
<p id="intro" class="text">
    Hello CSS
</p>
```
```css
p {
    color: black;
}

.text {
    color: blue;
}

#intro {
    color: red;
}
```

三个选择器都能选中这个 p。但最终文字是红色
因为 ID 选择器的优先级高于类选择器和标签选择器。
## 1. 优先级计算规则

通常我们用四个位置来表示选择器的权重：
![](assets/CSS选择器-4.png)
```css
/* 标签选择器：1 */
p {
    color: black;
}

/* 类选择器：10 */
.text {
    color: blue;
}

/* ID 选择器：100 */
#intro {
    color: red;
}
```
一个稍微复杂的例子：
```css
/* 10 + 1 = 11 */
.box p {
    color: red;
}

/* 10 + 10 = 20 */
.box .text {
    color: blue;
}
```
第二个选择器优先级更高，所以文字显示蓝色。

## 2. 优先级比较规则
按照 A、B、C、D 从左到右比较。

| 选择器          | 权重      |
| ------------ | ------- |
| `p`          | 0,0,0,1 |
| `.box`       | 0,0,1,0 |
| `#box`       | 0,1,0,0 |
| `#box .text` | 0,1,1,0 |
| `.box p`     | 0,0,1,1 |
| `div.box p`  | 0,0,1,2 |
比较时先看最左边，左边相同再看下一位。
```css
#box p {
    color: red;
}

.box .text {
    color: blue;
}
```
第一个是 `0,1,0,1`，第二个是 `0,0,2,0`。
虽然第二个有两个类选择器，但第一个拥有 ID，因此第一个优先级更高。
## 3. !important
一个特殊声明：
```css
p {
    color: red !important;
}
```
`!important` 可以提升声明在层叠规则中的优先级。
**Note：** !important 不是普通选择器权重的一部分。
多个声明都带有 `!important` 时，仍然需要比较来源、层叠层级以及选择器优先级等规则。在正常项目中，尽量不要随意使用它，否则后续维护会很麻烦。
## 4. 两个容易忽略的规则
**规则一：优先级相同时，后出现的声明通常生效。**
```css
.text {
    color: red;
}

.text {
    color: blue;
}
```
最终是蓝色。

**规则二：选择器优先级并不是唯一的层叠判断依据。**
浏览器还会考虑：
- 声明来源。
- `!important`。
- Cascade Layers（层叠层）。
- 选择器优先级。
- 源代码顺序。

