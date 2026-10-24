---
created: 2026-10-10
type: knowledge
status: learning
tags:
  - proxy
  - 捕获器
  - 监听对象属性
image-counter: 4
---

# 一、监听对象的操作

## vue2
![proxy-1](assets/proxy-1.png)

![proxy-1](assets/proxy-1.png)

![proxy-2](assets/proxy-2.png)

![proxy-3](assets/proxy-3.png)
![proxy-4](assets/proxy-4.png)

相关知识：
- [[闭包]]
- [[Object.defineProperty]] 存储属性描述符

缺点：
1. Object.defineProperty设计初衷不是去监听截止一个对象中的所有属性的
2. 只能监听设置或获取的操作，其他操作如新增，删除属性，无法监听

## vue3：proxy
ES6中，新增proxy类，要监听一个对象的相关操作，可以先创建一个代理对象
之后对该对象的所有操作，都通过代理对象完成，代理对象可以监听对原对象的操作

![proxy-5](assets/proxy-5.png)
![proxy-6](assets/proxy-6.png)

# 二、proxy

三个重要的概念：

1.user：目标对象（target）===> 真正存储数据的原始对象。

2.proxyUser：代理对象（proxy）===> 我们通常通过它访问或修改原始对象。

3.{}：处理器对象（handler）===>用于定义拦截规则，例如 get 和 set。

基本语法是：
```js
const proxy = new Proxy(target, handler);
```

# 三、proxy的常用捕获器

## 1.get 捕获器：拦截属性读取

get 捕获器（get trap）用于拦截对象的属性读取操作。
get 的三个参数:
```js
get(target, key, receiver) {
  // 自定义逻辑
}
```
![proxy-7](assets/proxy-7.png)

![proxy-8](assets/proxy-8.png)
![proxy-9](assets/proxy-9.png)


**Q：为什么必须写 return？**
![proxy-10](assets/proxy-10.png)
![proxy-11](assets/proxy-11.png)

> undefined原因：get 捕获器没有返回属性值，所以读取表达式得到的是 undefined。

**Note**：如果希望读取代理对象时仍然获得原始属性值，通常需要在 get 中返回 target[key]。

**get的应用场景**
1.读取属性时统一添加提示。
2.拦截某个属性，并返回自定义值：
![proxy-12](assets/proxy-12.png)
![proxy-13](assets/proxy-13.png)

**Note**：这只是改变读取结果，并不是真正的权限保护。原始对象仍然可能直接暴露密码。

## 2.set 捕获器：拦截属性修改
set 捕获器用于拦截对象的属性赋值操作。
set 的四个参数：
```js
set(target, key, value, receiver) {
  // 自定义逻辑
  return true;
}
```
![proxy-14](assets/proxy-14.png)

![proxy-15](assets/proxy-15.png)
![proxy-16](assets/proxy-16.png)

区分:get 关注的是“读取什么”，而 set 关注的是“写入什么”。

**Q:为什么 set 要 return true？**
set 捕获器必须返回布尔值，表示此次赋值操作是否成功。
- return true：表示赋值操作成功。
- return false：表示赋值操作失败；在非严格模式下，赋值表达式通常不会报错，但在严格模式下会抛出 TypeError。
**Note**：return true 本身不会自动修改原始对象。真正修改数据的是：target[key] = value;

ps:也可以直接返回 Reflect.set(target, key, value, receiver)，后面会讲到。

**set的应用场景**
实现数据校验：这个机制可以用于表单校验、数据格式检查等场景。
![proxy-17](assets/proxy-17.png)
![proxy-24](assets/proxy-24.png)

## 3.deleteProperty捕获器：拦截属性删除
![proxy-18](assets/proxy-18.png)
![proxy-19](assets/proxy-19.png)

## 4.has捕获器：
![proxy-20](assets/proxy-20.png)
![proxy-21](assets/proxy-21.png)

# 函数对象监听
![proxy-22](assets/proxy-22.png)
![proxy-23](assets/proxy-23.png)

相关知识：
[[函数]]

