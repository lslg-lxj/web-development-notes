---
created: 2026-10-28
type: knowledge
status: learning
tags:
  - storage
---
# 一、storage
项目中可能会遇到一些需求
- 刷新页面后，用户填写的表单内容还在。
- 用户切换页面后，购物车数据仍然保留。
- 保存用户的主题设置，下次打开网站时继续使用。
- 暂时保存某个页面的操作状态。
- 用户登录后，前端需要管理登录状态相关的数据。
    
这些需求都涉及浏览器存储。

Web Storage 是浏览器提供的一种客户端键值存储机制，主要包括 `localStorage` 和 `sessionStorage`。它们可以在同一来源（origin）的网页之间保存和读取字符串数据。

## 1. Storage 数据存储

可以先简单理解为：
```js
用户的浏览器
    │
    ├── 网页运行环境
    │     └── JavaScript 变量
    │           页面重新加载后通常重新初始化
    │
    └── Web Storage
          ├── localStorage
          └── sessionStorage
                数据按照各自的生命周期与作用范围管理
```

Storage 不是 JS 变量，也不是服务器数据库，而是浏览器提供的持久化存储接口。

它主要存储字符串形式的键值对，例如：
```js
username → "张三"
theme    → "dark"
count    → "10"
```
Storage与服务器数据库对比：

| 项目          | Web Storage           | 服务器数据库             |
| ----------- | --------------------- | ------------------ |
| 存储位置        | 用户浏览器                 | 服务器或数据库服务          |
| 主要用途        | 保存本地偏好、草稿、简单状态        | 保存业务数据、账户信息、订单等    |
| 是否自动与其他设备同步 | 不会                    | 可以通过服务器业务逻辑实现      |
| 是否需要网络才能读写  | 通常不需要                 | 通常需要访问相应服务         |
| 数据容量        | 相对有限                  | 取决于数据库与服务配置        |
| 安全性         | 受浏览器来源隔离约束，但可能被本地脚本读取 | 可通过服务器权限、访问控制等机制保护 |

举个例子：

在电脑上将网站主题设置成深色，可以存入 `localStorage`。
但是你换一台电脑访问该网站时，这个设置不会自动同步。

如果希望用户在多台设备上都使用相同的设置，就需要把设置保存到服务器，并在其他设备登录后同步。

## 2. localStorage：长期保存数据

**存储特点**：数据通常会跨页面刷新，浏览器重启保留，直到被删除或存储环境发生变化。

例如：
```js
localStorage.setItem("username", "张三");
localStorage.setItem("theme", "dark");
```

即使关闭当前网页，再次打开同一个网站，通常仍然可以读取：
```js
console.log(localStorage.getItem("username")); // 张三

console.log(localStorage.getItem("theme")); // dark
```
**应用场景：**
- 保存主题偏好；
- 记住用户的界面设置；
- 保存非敏感的本地草稿； 
- 保存不需要立即同步到服务器的简单数据。

**Note:** 不应该仅因为数据要长期保存，就把密码、访问令牌等敏感信息随意放进去。

## 3. sessionStorage：保存当前会话页的数据
**存储特点**：本次会话存储，数据与当前页面的浏览器会话相关。

例如：
```js
sessionStorage.setItem("step", "2");
```
读取：
```js
console.log(sessionStorage.getItem("step"));// 2
```

**应用场景：**
- 保存多步骤表单当前进行到哪一步；
- 暂存当前标签页的操作状态；
- 保存某个页面流程中的临时数据。

通常关闭该标签页或窗口后，这份会话存储就会结束。

**Note:**
1. 刷新页面通常不会清除 `sessionStorage`。
2. 如果通过复制标签页等方式创建新页面，部分浏览器场景可能会复制初始会话存储；但之后各标签页的存储是相互独立的。
    

因此，不能简单地理解为“每个标签页在任何打开方式下都绝不会得到其他标签页的数据”。

## 4. Storage 的作用范围
浏览器通常根据以下三个部分判断来源：
- 协议：`http` 或 `https`；
- 主机名：例如 `example.com`；
- 端口：例如 `8080`。

例如：
```js
https://example.com
https://example.com:8080
http://example.com
https://www.example.com
```
这些地址的来源并不完全相同，因此不能直接共享同一份 Web Storage。
例如，在：
```js
https://example.com
```
执行：
```js
localStorage.setItem("username", "张三");
```
另一个来源不同的页面，通常不能直接读取这条数据。
这是一种浏览器的来源隔离机制。

# 二、Storage 的核心 API

localStorage和sessionStorage，常用方法基本相同。
## 1. setItem()：存储数据
```js
localStorage.setItem(key, value);
```
例如：
```js
localStorage.setItem("username", "张三");
localStorage.setItem("age", "20");
```

这里需要特别注意：Web Storage 保存的是字符串。
```js
localStorage.setItem("age", 20);
```
浏览器会把数值转换为字符串 `"20"`。

所以读取时：
```js
const age = localStorage.getItem("age");

console.log(age);        // "20"
console.log(typeof age); // "string"
```
如果想得到数字，需要转换：
```js
const age = Number(localStorage.getItem("age"));

console.log(age);        // 20
console.log(typeof age); // "number"
```

另外，如果使用同一个键再次写入，原值会被替换：
```js
localStorage.setItem("username", "张三");
localStorage.setItem("username", "李四");

console.log(localStorage.getItem("username"));// 李四
```
## 2. getItem()：读取数据
```js
localStorage.getItem(key);
```
例如：
```js
localStorage.setItem("city", "上海");

const city = localStorage.getItem("city");

console.log(city); // 上海
```
如果键不存在：
```js
console.log(localStorage.getItem("notExist"));// null
```
这里返回的是 `null`，不是字符串 `"null"`，也不是 `undefined`。
## 3. removeItem()：删除指定数据
```js
localStorage.setItem("username", "张三");

localStorage.removeItem("username");

console.log(localStorage.getItem("username"));// null
```
`removeItem()` 只删除指定的键，不会影响其他数据。

## 4. clear()：清空当前存储区域
```js
localStorage.setItem("username", "张三");
localStorage.setItem("theme", "dark");

localStorage.clear();

console.log(localStorage.getItem("username")); // null
console.log(localStorage.getItem("theme"));    // null
```

警告：`clear()` 会清除当前来源下该 `localStorage` 区域的所有条目。

如果你正在开发一个有多个功能模块的网站，不要随意执行 `localStorage.clear()`，因为它可能把其他模块保存的数据也删除。

通常更推荐：
```js
localStorage.removeItem("theme");
```
只删除自己负责的那一项。

## 5. key()：根据索引获取键名
```js
localStorage.setItem("username", "张三");
localStorage.setItem("theme", "dark");

console.log(localStorage.key(0));
console.log(localStorage.key(1));
```

`key(index)` 可以根据索引读取存储中的一个键名。

如果索引超出范围，会返回 `null`。

**Note：** 
>不要依赖存储条目的固定排列顺序来实现业务逻辑。
>数据发生变化时，索引可能变化。
## 6. length：获取条目数量
```js
localStorage.setItem("username", "张三");
localStorage.setItem("theme", "dark");

console.log(localStorage.length);
// 2
```
这里的 `length` 是属性，不是方法，因此不要写成：

# 三、Storage中保存对象和数组

## 1. 为什么不能直接保存对象？
```js
const user = {
  name: "张三",
  age: 20,
  city: "上海"
};
```
![](assets/storage.png)
原因：
![](assets/storage-1.png)

>setItem()需要字符串，而普通 JavaScript 对象转换成字符串时，通常得到的是 `"[object Object]"`，原始对象的数据结构并没有被正确保存。
## 2. 解决方案：JSON.stringify()/SON.parse()
![](assets/storage-2.png)

`JSON.stringify()`适合普通对象、数组、字符串、数字、布尔值、null等 JSON 数据。
```js
const data = {
  createdAt: new Date(),
  fn: () => {},
  value: undefined
};

console.log(JSON.stringify(data));
```
JSON 转换不会完整保留原始 JavaScript 类型：

- `Date` 通常会转换为日期字符串；
- 对象中的函数和 `undefined` 属性通常会被忽略；
- `Map`、`Set`、循环引用等也不能直接依靠普通 JSON 序列化完整保存。

例如日期需要恢复为 `Date` 对象时，可以自行转换：
```js
const data = {
  createdAt: new Date()
};

localStorage.setItem("data", JSON.stringify(data));

const restored = JSON.parse(localStorage.getItem("data"));

restored.createdAt = new Date(restored.createdAt);
```
# 四、跨标签页通信：storage 事件

假设打开同一个网站的两个标签页：
- 标签页 A 修改了主题；
- 标签页 B 希望知道主题已经改变。

浏览器提供了 `storage` 事件，可以监听其他页面对同一存储区域的修改。

## 1. 监听 localStorage 变化
在标签页 B 中运行：
```js
window.addEventListener("storage", (event) => {
  console.log("发生变化的键：", event.key);
  console.log("旧值：", event.oldValue);
  console.log("新值：", event.newValue);
  console.log("来源地址：", event.url);
});
```
然后在标签页 A 中执行：
```js
localStorage.setItem("theme", "dark");
```
如果两个标签页属于同一来源，标签页 B 通常会收到事件，内容类似：
```
发生变化的键：theme
旧值：null
新值：dark
```
因为这是标签页 A 的第一次设置，所以旧值为 `null`。

**Note:**
>发起修改的那个页面本身，不会因为自己的 `localStorage` 修改而收到对应的 `storage` 事件。该事件主要用于通知其他符合条件的文档。

>对于 `sessionStorage`，事件传播范围更窄，通常只涉及同一顶层浏览上下文内、满足条件的同源文档，例如同源 iframe，而不是其他独立标签页。

应用场景：

- 多个标签页之间同步非敏感的主题设置；
- 提醒其他标签页某个本地状态发生了变化；
- 在不同标签页之间同步简单的偏好信息。

不要把它当作完整的实时通信系统。
如果需要更复杂的跨标签页通信，可以考虑 `BroadcastChannel` 等机制。

# 五、Storage 的安全问题

`localStorage` 的数据不会因为页面关闭就自动消失，而且同一来源下能够访问它的 JavaScript 代码通常也能够读取其中的数据。
例如：
```js
localStorage.setItem("password", "123456");
```
这是一种危险的做法。

- 其他同源脚本可能读取该数据；
- 一旦网站发生跨站脚本攻击（XSS），攻击者注入的脚本可能读取存储内容；
- 用户可以通过浏览器开发者工具查看和修改数据；
- 本地存储的数据不能被视为服务器可信的业务依据。

因此，不应该把密码、敏感个人信息或高权限凭证随意存入 `localStorage`。

## 登录 Token存储 
常见方案包括：
- 使用配置合理的 `HttpOnly` Cookie 保存会话凭证，减少 JavaScript 直接读取凭证的机会；
- 对 Cookie 设置适当的 `Secure`、`SameSite` 等属性，并配合合适的 CSRF 防护策略；
- 如果使用 Web Storage 保存可被 JavaScript 读取的 Token，就需要特别重视 XSS 风险、Token 生命周期和权限范围。

`HttpOnly` Cookie 的一个关键特点是：前端 JavaScript 不能通过 `document.cookie` 直接读取它，但浏览器仍可以按照 Cookie 规则自动发送它。

需要注意，Cookie 方案也不是自动免疫所有攻击，尤其需要根据认证设计考虑 CSRF 等风险。

## Storage、Cookie、IndexedDB 
### localStorage / sessionStorage
适合简单的字符串键值对；API 简单，读写同步；不适合大量复杂数据。
### Cookie
适合需要随符合规则的 HTTP 请求发送的小型数据，常用于会话标识和认证机制。Cookie 有过期时间、域、路径等属性。
### IndexedDB
适合较大量的结构化数据、索引查询和事务操作；API 复杂度更高，适合离线应用及复杂本地数据管理。


# 六、封装 Storage 工具函数

在项目中，通常不希望每个地方都重复编写 `JSON.stringify()`、`JSON.parse()` 和 `try...catch`。因此，可以把常用逻辑封装起来。
```js
// 封装

class Cache {
  constructor(isLocal = true) {
    // 初始化
    this.storage = isLocal ? localStorage : sessionStorage;
  }
  
  setCache(key, value) {
    if (!value) {
      throw new Error('value error:value没有有效值');
    }
    this.storage.setItem(key, JSON.stringify(value));
  }

  getCache(key) {
    const result = this.storage.getItem(key);
    if (!result) {
      throw new Error('key error:key没有对应的值');
    }
    return JSON.parse(result);
  } 

  removeCache(key) {
    this.storage.removeItem(key);
  } 

  clearCache() {
    this.storage.clear();
  }
}

const localCache = new Cache();

const sessionCache = new Cache(false);
```
![](assets/storage-3.png)

封装优点：调用方不必每次手动转换 JSON，并且读写失败时能够得到明确的处理结果。

**Note:**
- 如果存储中保存了非 JSON 字符串，`get()` 会解析失败并返回默认值。
- `clear()` 的影响范围很大，真实项目中最好让各模块只清理自己负责的数据。
