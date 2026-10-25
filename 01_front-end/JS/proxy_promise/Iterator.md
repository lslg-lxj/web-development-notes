---
created: 2026-10-16
type: knowledge
status: learning
tags:
  - Iterator
---

# 一、迭代器可迭代对象
## 1.迭代器
迭代器：可以遍历/访问可迭代对象（容器对象）的对象，类似指针

JS中，迭代器是一个具体的对象，这个对象需要符合迭代器协议（iterator Protocol）
- 迭代器协议定义了==产生一系列值（有限个/无限个）的标准方式==
- JS中，这个标准就是一个特定的next方法

next方法有如下要求：
**一个无参数/一个参数的函数**，返回值是拥有以下两个属性的对象：
1. done(boolean):
	- 如果迭代器可以产生序列中的下一个值，则为false
	- 如果迭代器已将序列迭代完毕，则为true(此时，value可选)
2. value：
	- 迭代器返回的任何JS值，done=true时可以省略
![](assets/Iterator-1.png)

使用方法：
![](assets/Iterator-2.png)
**优化**：封装一个函数，构造不同数组通用的迭代器
![](assets/Iterator-3.png)

## 2.可迭代对象
可迭代对象的定义：
1. 当一个对象实现了iterable protocol时，它就是一个可迭代对象
2. 这个对象必须实现@@iterator方法，在代码中我们使用Symbol.iterator访问该属性

以下构造可迭代对象info：

![](assets/Iterator.png)

可以把迭代器合并到对象中，此时info1对象就变成了一个可迭代对象

![](assets/Iterator-4.png)
可迭代对象的特点：

![](assets/Iterator-5.png)
可迭代对象：数组，链表，哈希表......
![](assets/Iterator-6.png)

**Note:使用this优化**
![](assets/Iterator-7.png)
迭代器使用：
![](assets/Iterator-8.png)
const entries = Object.entries(this);也可以实现相同的效果
![](assets/Iterator-9.png)
#  二、原生的可迭代对象
我们平时使用的很多对象已经实现了可迭代协议，例如：
>String，Array，Map，Set，arguments对象，NodeList集合
![](assets/Iterator-10.png)

```js
// arguments对象
  function fn() {
	for (const arg of arguments) {
	  console.log(arg);
	}
	console.log(arguments[Symbol.iterator]());
  }
  fn(1, 2, 3, 4, 5);
```
## 可迭代对象的应用场景：
**Javascript语法中**
 ### 1. for...of
可以把 `for...of` 理解成：JavaScript 先获取可迭代对象的迭代器，然后反复调用 `next()`，直到迭代结束。

**注意区分：**

- `for...of`：遍历可迭代对象产生的值。
- `for...in`：遍历对象可枚举的字符串属性名，包括符合条件的继承属性。
### 2. 展开运算符 ...
```js
const numbers = [10, 20, 30];

console.log([...numbers]);
// [10, 20, 30]
```
展开运算符可以消费可迭代对象，把迭代产生的值展开到数组等语法结构中。

### 3. 数组解构
```js
const [first, second] = new Set([10, 20, 30]);

console.log(first);  // 10
console.log(second); // 20
```
这里的 `Set` 虽然不是数组，但它是可迭代对象，所以可以用于数组形式的解构。

### 4.yield*

**一些类的构造方法中**
![](assets/Iterator-11.png)

**一些常用的方法**
1.Promise.all()
![](assets/Iterator-12.png)

2.Array.from()
![](assets/Iterator-13.png)
# 三、自定义类的迭代器
```js
// 自定义类

class Person {
	constructor(name, age, height, friends) {
	  this.name = name;
	  this.age = age;	
	  this.height = height;	
	  this.friends = friends;	
	}
	
	// 添加实例方法	
	// 一般用来迭代某个属性
	// 对key,value的访问一般使用for...in,for...of,forEach等方法	
	[Symbol.iterator]() {	
	  let index = 0;
	  const entries = Object.entries(this);
	  return {
		next: () => {	
		  if (index < this.friends.length) {	
			return { value: this.friends[index++], done: false };	
		  } else {	
			return { value: undefined, done: true };	
		  }	
		}	
	  };	
	}
}

const p1 = new Person('张三', 18, 180, ['李四', '王五', '赵六']);
console.log(p1);

const p2 = new Person('李四', 20, 175, ['张三', '王五', '赵六']);
console.log(p2);

// 对象本身不可迭代
// 需求:希望Person创建出来的实例都可以迭代
for (const item of p1) {
	console.log(item);
}
```
## 迭代器的中断检测
迭代器在某些情况下会在没有完全迭代的情况下中断：
- 遍历过程中通过break,return,throw中断了循环操作
- 解构时，没有解构所有的值

中断监听：return
![](assets/Iterator-14.png)


