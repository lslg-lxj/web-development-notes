---
created: 2026-10-28
type: knowledge
status: learning
tags:
  - this
---
# 一、什么是this

**this是一个特殊的关键字，被自动定义在所有函数的[作用域与闭包](作用域与闭包.md)中**
## 1.为什么使用this
```js
function identify() {
  return this.name.toUpperCase();
}  

function speak() {
  var greeting = 'Hello, my name is ' + identify.call(this);
  console.log(greeting);
}

var me = {
  name: 'Kyle'
}; 

var you = {
  name: 'Reader'
}; 

// 显式绑定this->传入的对象
identify.call(me); // me.name = "KYLE"
identify.call(you); // you.name = "READER"  

speak.call(me); // "Hello, my name is KYLE"
speak.call(you); // "Hello, my name is READER"
```
以上代码中，可以在不同的上下文对象（me和you）中重复使用identify和speak，不用针对每个对象编写不同版本的函数

如果不使用this,就要给identify和speak显式传入一个上下文对象
```js
function identify(context) {
  return context.name.toUpperCase();
}  

function speak(context) {
  var greeting = 'Hello, my name is ' + identify(context);
  console.log(greeting);
}

identify(you);
speak(me);
```
随着代码的规模增大，显式传递上下文对象会使代码越来越混乱，而this提供了一种简洁的方式来隐式传递一个对象引用，可以将API设计的更加简洁且易于复用

## 2.this指向的两种错误理解
### **1.this->函数自身**
![](assets/this-17.png)
在上面的代码中，foo.count = 0向函数对象添加了一个属性count，如果this->函数自身（JS中函数也是对象），则每次函数调用执行this.count++，count的值应该是4，显然证明this并不指向函数对象
### **2.this->作用域**
![](assets/this-18.png)

错误1：试图通过this.bar来引用bar()函数
错误2：使用this.a试图访问foo函数作用域中的a
# 二、this绑定规则
![](assets/this.png)

![](assets/this-1.png)

> [!NOTE]
> 1.函数在调用时，JS会默认给this绑定一个值
> 2.this的绑定和定义的位置没有关系
> 3.和调用及调用的位置有关系
> 4.this是在运行时被绑定的（类似函数的形参，运行时绑定）
## 1.默认绑定
![](assets/this-2.png)

只要是独立函数调用，都指向window/undefined(严格模式)
## 2.隐式绑定
![](assets/this-3.png)
**Specially：**
![](assets/this-4.png)
## 3.显式绑定
![](assets/this-5.png)
### **call方法**
![](assets/this-7.png)
call的第一个参数必须是一个对象
如果传入的即基本数据类型，则默认创建包装类
![](assets/this-8.png)
没有包装类型的特殊情况
![](assets/this-9.png)
javascript中的所有函数都可以调用apply和call
### **apply和call传参**
![](assets/this-10.png)
### **bind方法（硬绑定）**
![](assets/this-11.png)
bind方法的参数传递
![](assets/this-12.png)
## 4.new绑定
![](assets/this-6.png)
# 三、this绑定优先级
1.显式绑定优先级>隐式绑定
![](assets/this-19.png)
2.new绑定优先级>隐式绑定
![](assets/this-20.png)
3.new绑定优先级>显式绑定
![](assets/this-21.png)
4.bind优先级>call/apply
![](assets/this-22.png)
## 总结
1.函数是否在new中调用（new绑定）？var bar = new foo()，this->新创建的对象
2.函数是否通过call/apply(显式绑定)或者硬绑定？this->绑定的对象
3.函数是否在某个上下文对象中调用（隐式绑定）？this->上下文对象
4.不是以上3种情况，默认绑定，this->全局对象/undefined
# 四、this绑定特殊情况
## 1.null/undefined
情况一：显式绑定null/undefined，没有对应的包装类型，使用默认的绑定规则
严格模式下，可以直接绑定基本数据类型
![](assets/this-13.png)

![](assets/this-14.png)
## 2.间接函数引用
情况2：间接函数引用
创建一个函数的间接引用，使用默认绑定
![](assets/this-15.png)

![](assets/this-16.png)

