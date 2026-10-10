---
created: 2026-10-10
type: knowledge
status: learning
tags:
  - programming
image-counter: 4
---

# 一、监听对象的操作

## vue2
![[proxy-1.png]]

![[proxy-2.png]]

![[proxy-3.png]]
![[proxy-4.png]]

相关知识：
- [[闭包]]
- [[Object.defineProperty]] 存储属性描述符

缺点：
1. Object.defineProperty设计初衷不是去监听截止一个对象中的所有属性的
2. 只能监听设置或获取的操作，其他操作如新增，删除属性，无法监听

## vue3：proxy
ES6中，新增proxy类，要监听一个对象的相关操作，可以先创建一个代理对象
之后对该对象的所有操作，都通过代理对象完成，代理对象可以监听对原对象的操作

![[proxy-5.png]]
![[proxy-6.png]]


## 二、为什么需要？

它解决了什么问题？

## 三、核心知识

### 1.

### 2.

### 3.

## 四、基本用法

## 五、实际案例

## 六、常见问题

### 问题 1

### 问题 2

## 七、相关知识

- [[]]
- [[]]
- [[]]

## 八、我的理解

用自己的话重新解释一遍。

## 九、总结

> 用一句话总结这个知识点。
