---
created: 2026-10-10
type: knowledge
status: learning
tags:
  - reflect
---


# 一、Reflect是什么？

Proxy`负责拦截操作，`Reflect` 提供与这些操作对应的标准方法。`

**`Reflect` 不只是配合 `Proxy` 使用，它还可以独立用于读取属性、设置属性、判断属性、调用函数、创建实例等操作。**

`Reflect` (反射)是 JavaScript 内置的一个==对象==，它提供了一组静态方法，用于执行 JavaScript 对象的底层操作。

例如，普通写法：
```js
const user = {
  name: "张三",
  age: 18
};

// 普通方式读取
console.log(user.name);

// 普通方式修改
user.age = 20;

// 普通方式判断属性是否存在
console.log("name" in user);
```

使用 `Reflect`：
```js
const user = {
  name: "张三",
  age: 18
};

console.log(Reflect.get(user, "name"));

Reflect.set(user, "age", 20);

console.log(Reflect.has(user, "name"));
```

输出：
```js
张三
true
```
Object作为一个类，构造函数，对对象的操作方法放到类中略显繁琐，Object作为顶层的方法，会被继承或其他操作
ES6中新增Reflect，将这些操作集中到Reflect对象上，在使用proxy时，可以不操作源对象

# 二、Reflect 的常用方法

标准 JavaScript 的 `Reflect` 一共提供 13 个静态方法。

| 方法                                   | 主要用途      |     |
| ------------------------------------ | --------- | --- |
| `Reflect.get(obj, "name")`           | 读取属性      |     |
| `Reflect.set()`                      | 设置属性      |     |
| `Reflect.has()`                      | 判断属性是否存在  |     |
| `Reflect.deleteProperty()`           | 删除属性      |     |
| `Reflect.ownKeys()`                  | 获取自身全部属性键 |     |
| `Reflect.defineProperty()`           | 定义属性      |     |
| `Reflect.getOwnPropertyDescriptor()` | 获取自身属性描述符 |     |
| `Reflect.getPrototypeOf()`           | 获取原型      |     |
| `Reflect.setPrototypeOf()`           | 设置原型      |     |
| `Reflect.isExtensible()`             | 判断对象是否可扩展 |     |
| `Reflect.preventExtensions()`        | 阻止对象扩展    |     |
| `Reflect.apply()`                    | 调用函数      |     |
| `Reflect.construct()`                | 创建实例      |     |
|                                      |           |     |
**Note**：这些方法与普通操作的语义并不总是完全相同。
例如，`Reflect.set()` 返回布尔值，而赋值表达式通常返回被赋的值。

## 1.属性操作类方法

先准备一个统一的示例对象：

```
const user = {
  name: "张三",
  age: 18
};
```

### 1. `Reflect.get()`：读取属性
```js
Reflect.get(target, propertyKey, receiver)
```

参数：
- `target`：目标对象。
- `propertyKey`：属性名。
- `receiver`：可选，读取操作中的接收者，默认相当于目标对象。

示例：
```js
console.log(Reflect.get(user, "name")); // 张三
console.log(Reflect.get(user, "age"));  // 18
console.log(Reflect.get(user, "gender")); // undefined
```
Reflect.get()操作相当于user.name;

**细节**：属性不存在时，`Reflect.get()` 通常返回 `undefined`，不会因为属性不存在就报错。

### 2. `Reflect.set()`：设置属性
```js
Reflect.set(target, propertyKey, value, receiver)
```

示例：
```
const result = Reflect.set(user, "age", 20);
console.log(result);   // true
console.log(user.age); // 20
```

如果属性原本不存在，也可以创建新属性：

```js
Reflect.set(user, "gender", "男");
console.log(user.gender); // 男
```

注意返回值（返回Boolean）：
```js
const success = Reflect.set(user, "age", 25);
```
`success` 表示设置操作是否成功。

```js
const result = (user.age = 25);
console.log(result); // 25
```
普通赋值表达式返回赋入的值，而 `Reflect.set()` 返回布尔值。

### 3. `Reflect.has()`：判断属性是否存在
```js
Reflect.has(target, propertyKey)
```

示例：
```
console.log(Reflect.has(user, "name"));   // true
console.log(Reflect.has(user, "gender")); // false
```

它与 `in` 运算符的行为相对应："name" in user;

**注意**，`Reflect.has()` ==不仅会检查对象自身的属性，也会检查原型链上的属性。==

```
const user = {
  name: "张三"
};

console.log(Reflect.has(user, "toString")); // true
```
原因：因为 `toString` 通常继承自 `Object.prototype`。

如果只想检查对象自身是否拥有某个属性，可以使用：
```js
Object.hasOwn(user, "name");
```

两者区别：

| 方法                | 检查自身属性 | 检查继承属性 |
| ----------------- | ------ | ------ |
| `Reflect.has()`   | 是      | 是      |
| `Object.hasOwn()` | 是      | 否      |

### 4. `Reflect.deleteProperty()`：删除属性
```js
Reflect.deleteProperty(target, propertyKey)
```

示例：
```js
const user = {
  name: "张三",
  age: 18
};

const success = Reflect.deleteProperty(user, "age");

console.log(success); // true
console.log(user);    // { name: "张三" }
```

对应普通的 `delete` 操作：delete user.age;
`Reflect.deleteProperty()` 会明确返回布尔值，表示删除操作是否成功。

例如：
```js
const user = {};
console.log(Reflect.deleteProperty(user, "age")); // true
```

**Note:** 即使属性不存在，删除操作通常仍会返回 `true`，因为不存在的属性不妨碍删除操作成功完成。

### 5. `Reflect.ownKeys()`：获取对象自身的全部属性键
```js
Reflect.ownKeys(target)
```

示例：
```js
const user = {
  name: "张三",
  age: 18
};

console.log(Reflect.ownKeys(user));
// ["name", "age"]
```

==与 `Object.keys()` 的区别：==
```js
const user = {
  name: "张三"
};

Object.defineProperty(user, "secret", {
  value: "abc",
  enumerable: false
});

console.log(Object.keys(user));
// ["name"]

console.log(Reflect.ownKeys(user));
// ["name", "secret"]
```

`Reflect.ownKeys()` 会返回：
- 自身的可枚举字符串属性；
- 自身的不可枚举字符串属性；
- 自身的 Symbol 属性。

但它不会返回原型链上的属性。

例如：
```js
const key = Symbol("id");

const user = {
  name: "张三",
  [key]: 1001
};

console.log(Reflect.ownKeys(user));
// ["name", Symbol(id)]
```

## 2.属性描述符类方法

### 1. `Reflect.defineProperty()`：定义属性
```js
Reflect.defineProperty(target, propertyKey, attributes)
```

示例：
```js
const user = {};

const success = Reflect.defineProperty(user, "name", {
  value: "张三",
  writable: true,
  enumerable: true,
  configurable: true
});

console.log(success);   // true
console.log(user.name); // 张三
```

`attributes` 是属性描述符。常见属性描述符：

|配置项|含义|
|---|---|
|`value`|属性值|
|`writable`|是否允许修改属性值|
|`enumerable`|是否允许被常规枚举|
|`configurable`|是否允许删除或修改部分属性特性|

** Note:** 与 `Object.defineProperty()` 相比，`Reflect.defineProperty()` 在无法完成定义时返回 `false`，而 `Object.defineProperty()` 通常会抛出 `TypeError`。

### 2. `Reflect.getOwnPropertyDescriptor()`：获取自身属性描述符
```js
Reflect.getOwnPropertyDescriptor(target, propertyKey)
```

示例：
```js
const user = {
  name: "张三"
};

console.log(
  Reflect.getOwnPropertyDescriptor(user, "name")
);
```

输出类似：
```js
{
  value: "张三",
  writable: true,
  enumerable: true,
  configurable: true
}
```

与下面的方法对应：

```js
Object.getOwnPropertyDescriptor(user, "name");
```

如果属性不存在，通常返回 `undefined`。

**NOTE:** 它只查询对象自身的属性，不会沿原型链查找。

## 3.原型与对象扩展性方法

### 1. `Reflect.getPrototypeOf()`：获取原型

```js
const user = {
  name: "张三"
};

const prototype = Reflect.getPrototypeOf(user);

console.log(prototype === Object.prototype); // true
```

它对应：Object.getPrototypeOf(user);

这里的 `prototype` 是对象的原型，而不是对象自身的属性列表。

### 2. `Reflect.setPrototypeOf()`：设置原型
```js
const user = {
  name: "张三"
};

const prototype = {
  sayHello() {
    return "你好";
  }
};

const success = Reflect.setPrototypeOf(user, prototype);

console.log(success);             // true
console.log(user.sayHello());     // 你好
```

原型设置成功后，`user` 可以通过原型链访问 `sayHello()`。
它对应：
```js
Object.setPrototypeOf(user, prototype);
```

**NOTE:** 实际开发中不建议频繁修改对象原型，可能影响代码可读性和运行性能。

### 3. `Reflect.isExtensible()`：判断对象是否可扩展
```js
const user = {
  name: "张三"
};

console.log(Reflect.isExtensible(user)); // true
```
可扩展意味着对象可以添加新的自有属性。
```js
Object.preventExtensions(user);
console.log(Reflect.isExtensible(user)); // false
```

### 4. `Reflect.preventExtensions()`：禁止对象扩展
```js
const user = {
  name: "张三"
};

const success = Reflect.preventExtensions(user);

console.log(success); // true
console.log(Reflect.isExtensible(user)); // false
```

之后不能再给这个对象添加新的自有属性。
```js
Reflect.set(user, "age", 18);
console.log(user.age); // undefined
```

这里的 `Reflect.set()` 会返回 `false`，因为无法添加新属性。

**NOTE:** 禁止扩展不等于冻结对象。它仍然允许修改已有的可写属性：

```js
user.name = "李四";
console.log(user.name); // 李四
```

如果想连已有属性的修改也禁止，则使用`Object.freeze()`。

## 4.函数操作类方法
### 1. `Reflect.apply()`：调用函数
```js
Reflect.apply(target, thisArgument, argumentsList)
```

三个参数是：
- `target`：要执行的函数。
- `thisArgument`：函数执行时的 `this`。
- `argumentsList`：参数数组或其他可迭代参数列表以外的要求？这里必须是数组或类数组的参数列表形式；实际调用时通常直接传数组。

示例：
```js
function sum(a, b) {
  return a + b;
}

const result = Reflect.apply(sum, null, [3, 5]);

console.log(result); // 8
```

普通写法是：sum(3, 5);

如果涉及 `this`，`Reflect.apply()` 要明确指定调用时的接收者。
```js
function introduce() {
  return `我叫${this.name}`;
}

const user = {
  name: "张三"
};

console.log(Reflect.apply(introduce, user, []));
// 我叫张三
```

这与 `Function.prototype.apply()` 的用途类似。

### 2. `Reflect.construct()`：创建实例
```js
Reflect.construct(target, argumentsList, newTarget)
```

其中第三个参数 `newTarget` 是可选的，默认使用 `target`。

示例：
```js
function User(name, age) {
  this.name = name;
  this.age = age;
}

const user = Reflect.construct(User, ["张三", 18]);

console.log(user.name); // 张三
console.log(user.age);  // 18

console.log(user instanceof User); // true
```

这相当于：new User("张三", 18);

如果传入第三个参数，还可以控制新对象使用的原型来源：
```js
function User(name) {
  this.name = name;
}

function Admin() {}

const admin = Reflect.construct(User, ["李四"], Admin);

console.log(admin.name); // 李四
console.log(admin instanceof Admin); // true
```

这里的 `User` 负责初始化对象，而 `Admin.prototype` 决定新对象的原型。

# 三：Reflect 和 Proxy 配合实现代理
不使用 Reflect 的写法
```js
const user = {
  name: "张三",
  age: 18
};

const proxyUser = new Proxy(user, {
  get(target, key) {
    console.log("读取属性：", key);
    return target[key];
  },

  set(target, key, value) {
    console.log("修改属性：", key);
    target[key] = value;
    return true;
  }
});

console.log(proxyUser.name);

proxyUser.age = 20;
```

使用 Reflect 改写
```js
const user = {
  name: "张三",
  age: 18
};

const proxyUser = new Proxy(user, {
  get(target, key, receiver) {
    console.log("读取属性：", key);

    return Reflect.get(target, key, receiver);
  },

  set(target, key, value, receiver) {
    console.log("修改属性：", key);

    return Reflect.set(target, key, value, receiver);
  }
});
```

## 为什么要使用 `Reflect`？

三个原因：

1. 代理对象的目的就是不再操作源对象，而
2. 返回值明确： 例如 `Reflect.set()` 返回布尔值，便于判断操作是否成功。
3. 正确处理接收者： 在原型继承、getter/setter 等场景中，传递 `receiver` 可以保留正确的 `this` 语义。

尤其注意第三点：
```js
const user = {
  get name() {
    return this._name;
  },

  set name(value) {
    this._name = value;
  }
};

const proxyUser = new Proxy(user, {
  get(target, key, receiver) {
    return Reflect.get(target, key, receiver);
  },

  set(target, key, value, receiver) {
    return Reflect.set(target, key, value, receiver);
  }
});

proxyUser.name = "张三";

console.log(proxyUser.name); // 张三
console.log(user._name);     // undefined
console.log(proxyUser._name); // 张三
```

当我们执行：proxyUser.name = "张三";
执行顺序大致是：
1.`proxyUser.name = "张三"`
2.触发 `set` 捕获器：`Reflect.set(target, key, value, receiver)`
3.调用原始对象的 setter（set name(value)），且 `this` 指向代理对象
4.`_name` 通过代理写入，触发对应的 `set`

因此，`_name` 写在了代理对象对应的目标对象上，访问时又通过代理读取。

注意：这里的 `user._name` 是 `undefined`，是因为 setter 中的 `this` 指向 `proxyUser`，而不是直接指向 `user`。

