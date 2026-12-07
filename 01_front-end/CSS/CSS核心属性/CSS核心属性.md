---
created: 2026-11-25
type: knowledge
status: learning
tags:
  - programming
---
# 一、CSS 长度单位
```css
.box {
    width: 300px;
    height: 200px;
    font-size: 16px;
}
```
`px` 就是长度单位。
CSS 中长度单位主要分为两类：
- 绝对长度单位 
- 相对长度单位
## 1. 绝对长度单位

| 单位  | 含义     |     |
| --- | ------ | --- |
| px  | CSS 像素 |     |
| cm  | 厘米     |     |
| mm  | 毫米     |     |
| in  | 英寸     |     |
| pt  | 磅      |     |
| pc  | 派卡     |     |
```css
.title {
    font-size: 24px;
}
```
表示字体大小为 24 CSS 像素。
Note：CSS 像素不一定等于屏幕上的一个物理像素，还会受到设备像素比（DPR）影响。
## 2. 相对长度单位
相对单位在响应式布局和移动端适配中经常使用

| 单位   | 相对参照                                    |
| ---- | --------------------------------------- |
| em   | 通常相对于当前元素的字体大小；用于 font-size 时相对于父元素字体大小 |
| rem  | 根元素（通常是 html）的字体大小                      |
| %    | 根据具体属性定义的参照尺寸                           |
| vw   | 视口宽度的 1%                                |
| vh   | 视口高度的 1%                                |
| vmin | 视口宽度和高度中较小值的 1%                         |
| vmax | 视口宽度和高度中较大值的 1%                         |
### **em 和 rem 的区别**
```css
html {
    font-size: 16px;
}

.parent {
    font-size: 20px;
}

.child {
    font-size: 2em;
}

.title {
    font-size: 2rem;
}
```
那么：
- `.child` 的字体大小是 40px。
- `.title` 的字体大小是 32px。
$$2em=2\times20px=40px$$$$2rem=2\times16px=32px$$
# 二、CSS 颜色属性
网页中的文字、背景、边框等都可以设置颜色。最常见的属性：
```css
color: red;
```
**color控制的是文字前景色，不是背景色。**
## 1. 颜色的四种表示方式
### 方式一：颜色名称
```css
.box {
    color: red;
    background-color: white;
}
```
CSS 支持大量预定义颜色名称。例如：
- red
- blue
- green
- black
- white
- orange
- transparent
### 方式二：HEX 十六进制
```css
.box {
    color: #ff0000;
    background-color: #409eff;
}
```
HEX 颜色通常采用：
```css
#RRGGBB
```
其中：
- RR：红色分量。
- GG：绿色分量。
- BB：蓝色分量。
每个分量使用两位十六进制数字，范围是 `00`～`FF`。

|颜色|HEX|
|---|---|
|红色|`#FF0000`|
|绿色|`#00FF00`|
|蓝色|`#0000FF`|
|白色|`#FFFFFF`|
|黑色|`#000000`|
还有简写形式：
```css
color: #fff;
```
等价于：
```css
color: #ffffff;
```
也可以使用八位 HEX：
```css
color: #ff000080;
```
最后两位表示透明度。
### 方式三：RGB
RGB 表示红、绿、蓝三个颜色通道。
```css
.box {
    color: rgb(255, 0, 0);
}
```
语法：
```css
rgb(red, green, blue)
```
每个颜色通道通常取值为 0～255。
### 方式四：RGBA
RGBA 在 RGB 的基础上增加了透明度 Alpha。
```css
.box {
    background-color: rgba(0, 0, 0, 0.5);
}
```
这里的 `0.5` 表示 50% 不透明度。
- 0：完全透明。
- 0.5：半透明。
- 1：完全不透明。
现代 CSS 也可以写成：
```css
.box {
    background-color: rgb(0 0 0 / 50%);
}
```
### 5. 四种颜色方式对比
![](assets/CSS核心属性.png)

**建议：实际开发中重点掌握 HEX、RGB、RGBA。**
# 三、CSS 背景属性
背景是 CSS 视觉设计的重要组成部分。

| 属性                    | 作用       |
| --------------------- | -------- |
| background-color      | 背景颜色     |
| background-image      | 背景图片     |
| background-repeat     | 背景图片是否重复 |
| background-position   | 背景图片位置   |
| background-size       | 背景图片大小   |
| background-attachment | 背景图片滚动行为 |
| background            | 背景复合属性   |
## 1. background-color
设置背景颜色。
```css
.card {
    background-color: #ffffff;
}
```
## 2. background-image
设置背景图片。
```css
body {
    background-image: url("./images/bg.jpg");
}
```
这里的 `url()` 用来指定图片资源。
区分：这是 CSS 背景图片，不同于 HTML 的 `<img>` 标签。

| 对比       | background-image     | img             |
| -------- | -------------------- | --------------- |
| 主要用途     | 装饰性图片                | 内容性图片           |
| 是否参与文档结构 | 否                    | 是               |
| 是否具有 alt | 没有                   | 可以设置            |
| 是否容易控制裁剪 | 通过 background-size 等 | 通过 object-fit 等 |
应用场景：
- 网站背景纹理：background-image。
- 用户头像：img。
- 商品照片：img。
- 装饰性渐变：background-image。
## 3. background-repeat
控制背景图片是否重复。
```css
.box {
    background-image: url("./bg.png");
    background-repeat: no-repeat;
}
```
常见值：

| 值         | 含义      |
| --------- | ------- |
| repeat    | 水平和垂直重复 |
| repeat-x  | 水平重复    |
| repeat-y  | 垂直重复    |
| no-repeat | 不重复     |
## 4. background-position
控制背景图片的位置。
```css
.box {
    background-image: url("./bg.jpg");
    background-repeat: no-repeat;
    background-position: center;
}
```
常见取值：
- left
- right
- top
- bottom
- center
也可以使用具体长度或百分比：
```css
background-position: 20px 30px;
```
表示背景图片距离定位区域左侧 20px、顶部 30px。
## 5. background-size
控制背景图片尺寸。
```css
.box {
    background-image: url("./bg.jpg");
    background-size: cover;
}
```
两种最常用的值：
**①cover**：让图片完整覆盖背景区域。
图片可能被裁剪，但不会留下空白。

**②contain**：让图片完整显示在背景区域内。
图片不会被裁剪，但可能出现空白区域。
## 6. background 复合属性
```css
.box {
    background:
        #eeeeee
        url("./bg.jpg")
        no-repeat
        center / cover;
}
```
其中：
- `#eeeeee`：背景颜色。
- `url()`：背景图片。
- `no-repeat`：不重复。
- `center`：居中。
- `cover`：覆盖整个背景区域。
![](assets/CSS核心属性-2.png)
## 7. CSS 渐变背景
```css
.box {
    background: linear-gradient(
        to right,
        #409eff,
        #8b5cf6
    );
}
```
表示从左到右，从蓝色逐渐过渡到紫色。
```css
background: radial-gradient(
    circle,
    #ffffff,
    #409eff
);
```
这是径向渐变。
![](assets/CSS核心属性-1.png)
# **四、CSS 字体属性**
## 1. font-family：字体类型
```css
body {
    font-family: Arial, sans-serif;
}
```
表示优先使用 Arial 字体。如果设备没有 Arial，则使用 sans-serif 字体族中的可用字体。
中文页面常见写法：
```css
body {
    font-family:
        "Microsoft YaHei",
        "PingFang SC",
        sans-serif;
}
```
Note:字体并不是 CSS 自动下载的，而是浏览器根据字体列表，在系统可用字体中进行匹配，除非你另外使用 `@font-face` 加载网络字体。
## **2. font-size：字体大小**
```css
.title {
    font-size: 32px;
}
```
常见单位：
- px
- em
- rem
- %
建议项目中根据设计规范统一使用 px 或 rem。
## 3. font-weight：字体粗细
```css
.title {
    font-weight: bold;
}
```
常见值：

| 值      | 含义  |
| ------ | --- |
| 100    | 极细  |
| 200    | 特细  |
| 300    | 细体  |
| 400    | 正常  |
| 500    | 中等  |
| 600    | 半粗  |
| 700    | 粗体  |
| 800    | 特粗  |
| 900    | 极粗  |
| normal | 正常  |
| bold   | 粗体  |
实际能够显示的粗细还取决于字体文件是否支持对应字重，浏览器可能进行匹配或模拟。
## 4. font-style：字体样式
```css
p {
    font-style: italic;
}
```
常见值：
- normal：正常。
- italic：斜体。
- oblique：倾斜体。
## 5. font：复合字体属性
```css
.title {
    font: italic bold 24px Arial, sans-serif;
}
```
**复合属性中，字体大小和字体族是必需的**。
# 五、CSS 文本属性
字体属性主要控制文字本身，文本属性则可以进一步控制文字的排列与显示。
## 1. text-align：文本对齐
```css
.box {
    text-align: center;
}
```
常见值：

|值|作用|
|---|---|
|left|左对齐|
|right|右对齐|
|center|居中|
|justify|两端对齐|
text-align控制的是==行内内容在块容器中的对齐方式==，不是直接设置块元素本身的位置。
## 2. text-decoration：文本装饰
```css
a {
    text-decoration: none;
}
```
常见值：

| 值            | 含义  |
| ------------ | --- |
| none         | 无装饰 |
| underline    | 下划线 |
| overline     | 上划线 |
| line-through | 删除线 |
```css
// 动态添加类
.deleted {
    text-decoration: line-through;
}
```
## 3. text-indent：首行缩进
```css
p {
    text-indent: 2em;
}
```
表示段落首行缩进两个当前字体大小。在中文文章排版中很常见。
## 4. letter-spacing：字符间距
```css
.title {
    letter-spacing: 2px;
}
```
增加字符之间的距离。
## 5. word-spacing：单词间距
```css
p {
    word-spacing: 10px;
}
```
主要控制单词之间的间距。
## 6. line-height：行高
```css
p {
    font-size: 16px;
    line-height: 1.8;
}
```
这里的 1.8 是无单位行高倍数。

$$16px\times1.8=28.8px$$也就是每一行的行高约为 28.8px。
注意区分：
- 字体大小控制文字本身的大小。
- 行高控制文本行框的高度。
- 行高并不等于文字的实际高度。
实际开发中，正文常见的行高设置为 1.5～1.8，具体取决于设计需求。
## 7. white-space：空白处理
这个属性经常用在文本显示场景中。
```css
.text {
    white-space: nowrap;
}
```
常见值：

| 值        | 作用              |
| -------- | --------------- |
| normal   | 默认处理，空白合并，必要时换行 |
| nowrap   | 不自动换行           |
| pre      | 保留空白和换行，不自动换行   |
| pre-wrap | 保留空白和换行，允许自动换行  |
| pre-line | 保留换行，合并连续空白     |
## 8. text-overflow：文本溢出
```css
.title {
    width: 200px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
}
```
效果：文字超出宽度时显示省略号。
![](assets/CSS核心属性-3.png)



# 六、CSS 尺寸属性
## 1. width：宽度
`width` 用于设置元素内容区域的宽度（具体还受到 `box-sizing` 影响）。
```css
.card {
    width: 300px;
}
```
表示将卡片的宽度设置为 300px。
除了固定像素，还可以使用百分比：
```css
.container {
    width: 80%;
}
```
表示宽度为其包含块可用宽度的 80%。
常见写法：
```css
.box1 {
    width: 300px;
}

.box2 {
    width: 80%;
}

.box3 {
    width: 50vw;
}
```
分别表示：
- 300px：固定宽度。
- 80%：相对于包含块的宽度。
- 50vw：视口宽度的 50%。
## **2. height：高度**
`height` 用于设置元素的高度。
```css
.card {
    height: 200px;
}
```
也可以使用百分比：
```css
.parent {
    height: 500px;
}

.child {
    height: 50%;
}
```
这里子元素高度为 250px。

百分比高度需要有可确定的参照高度。
父元素高度不明确时，百分比高度可能与预期不同。
![](assets/CSS核心属性-4.png)
## 3. min-width 和 max-width
这两个属性用于限制元素宽度。

|属性|作用|
|---|---|
|min-width|最小宽度|
|max-width|最大宽度|
|min-height|最小高度|
|max-height|最大高度|

 实际开发中的常见写法:
```css
.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}
```
表示：
1. 容器宽度为父容器的 90%。
2. 最大宽度为 1200px。
3. 左右外边距自动分配。
![](assets/CSS核心属性-6.png)
这在响应式网页开发中非常常见。
![](assets/CSS核心属性-5.png)
