### 1. ES? 现在与未来

#### 至今为止发布的版本

| 版本 | 发布日期 | 与上一版本差异                                               |
| ---- | -------- | ------------------------------------------------------------ |
| 1    | 1997.6   |                                                              |
| 2    | 1998.6   | 格式修正，以使得其形式与ISO/IEC16262国际标准一致             |
| 3    | 1999.12  | 强大的正则表达式，更好的词法作用域链处理，新的控制指令，异常处理，错误定义更加明确，数据输出的格式化及其它改变 |
| 4    | 最终放弃 | 由于关于语言的复杂性出现分歧，第4版本被放弃，其中的部分成为了第5版本及Harmony的基础 |
| 5    | 2009.12  | 新增“严格模式（strict mode）”，一个子集用作提供更彻底的错误检查,以避免结构出错。澄清了许多第3版本的模糊规范，并适应了与规范不一致的真实世界实现的行为。增加了部分新功能，如getters及setters，支持[JSON](https://zh.wikipedia.org/wiki/JSON)以及在对象属性上更完整的[反射](https://zh.wikipedia.org/wiki/反射_(计算机科学))[[](https://zh.wikipedia.org/wiki/ECMAScript#cite_note-4) |
| 5.1  | 2011.6   | ECMAScript标5.1版形式上完全一致于国际标准ISO/IEC 16262:2011。 |
| 6    | 2015.6   | ECMAScript 2015（ES2015），第 6 版，最早被称作是 ECMAScript 6（ES6），添加了类和模块的语法，其他特性包括迭代器，Python风格的生成器和生成器表达式，箭头函数，二进制数据，静态类型数组，集合（maps，sets 和 weak maps），promise，reflection 和 proxies。作为最早的 ECMAScript Harmony 版本，也被叫做ES6 Harmony。 |
| 7    | 2016.6   | ECMAScript 2016（ES2016），第 7 版，多个新的概念和语言特性   |
| 8    | 2017.6   | ECMAScript 2017（ES2017），第 8 版，多个新的概念和语言特性   |
| 9    | 2018.6   | ECMAScript 2018 （ES2018），第 9 版，包含了异步循环，生成器，新的正则表达式特性和 rest/spread 语法 |
| 10   | 2019.6   | ECMAScript 2019 （ES2019），第 10 版                         |

JavaScript 版本现在基于单个特性，而不是基于某一组主要特性组合为单位的新版本，带来的结果是，版本标签已经不再那么重要，JavaScript 开始被看作更像是一个发展的动态的标准。对待这一结果最好的办法是别再把你的代码看作是基于版本的，比如“基于ES6”，而是去考虑它具体支持哪些单独的特性。

### 2. 类型

#### js内置类型 

内置对象：实际上只是一些内置函数。这些内置函数可以当作构造函数来使用，从而可以构造一个对应子类型的新对象

JavaScript 中的类型应该包括这些：

- [`Number`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Number)（数字）
- [`String`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/String)（字符串）
- [`Boolean`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Boolean)（布尔）
- [`Symbol`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Symbol)（符号）（ES2015 新增）
- `Object`（对象）
  - [`Function`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Function)（函数）
  - [`Array`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Array)（数组）
  - [`Date`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Date)（日期）
  - [`RegExp`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/RegExp)（正则表达式）
- [`null`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/null)（空）
- [`undefined`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/undefined)（未定义）

#### 使用

```javascript
var a = "foo";
var b = new String("foo");

console.log(a); // foo
console.log(b); // String {0: "f", 1: "o", 2: "o", length: 3, [[PrimitiveValue]]: "foo"}

console.log(typeof a); // "string"
console.log(typeof b); // "object"

console.log(a == b);  // true  == 带有自动类型转换
console.log(a === b); // false === 比较严格，不会类型转换

console.log(a.charAt === b.charAt); // true
```

在有必要时语言会自动把字符串字面量转换成一个String 对象，并不需要显式创建一个对象。JavaScript 社区中的大多数人都认为能使用文字形式时就不要使用构造形式。

```javascript
var strPrimitive = "I am a string";
console.log(strPrimitive.length); // 13
console.log(strPrimitive.charAt(3)); // "m"

// 可以访问到属性和方法，引擎自动把字面量转换成String对象
// 数值,布尔类型相同

null  undefined //没有对应的构造形式，它们只有文字形式。
```

对于Object、Array、Function 和RegExp（正则表达式）来说，无论使用文字形式还是构造形式，它们都是对象，不是字面量。在某些情况下，相比用文字形式创建对象，构造形式可以提供一些额外选项。由于这两种形式都可以创建对象，所以我们首选更简单的文字形式。建议只在需要那些额外选项时使用构造形式。

**使用typeof来判断类型**

```javascript
console.log(typeof 42);
// expected output: "number"

console.log(typeof 'blubber');
// expected output: "string"

console.log(typeof true);
// expected output: "boolean"

// null特殊：
typeof null === "object"; // true 

// 我们需要使用复合条件来检测 null 值的类型: 
const a = null; 
(!a && typeof a === "object"); // true  !null === true
```

**新增  符号(symbol)**

表示独一无二的值

符号的目的是为了取代应用中的`魔法字符串`

```js
const sym = Symbol("some optional description");
typeof sym; // "symbol"
```

`Symbol`函数前不能使用`new`命令，否则会报错。这是因为生成的 Symbol 是一个原始类型的值，不是对象。由于 Symbol 值不是对象，不能添加属性。基本上，它是一种类似于字符串的数据类型。

```js
// 没有参数的情况
let s1 = Symbol();
let s2 = Symbol();

s1 === s2 // false

// 有参数的情况
let s1 = Symbol('foo');
let s2 = Symbol('foo');

s1 === s2 // false
// Symbol函数的参数只是表示对当前 Symbol 值的描述，相同参数的Symbol函数的返回值是不相等的。
```

```js
// Symbol 值不能与其他类型的值进行运算，会报错。
let sym = Symbol('My symbol');

"your symbol is " + sym
// TypeError: can't convert symbol to string
`your symbol is ${sym}`
// TypeError: can't convert symbol to string
```

```js
// 可以转为布尔值，但是不能转为数值
let sym = Symbol();
Boolean(sym) // true
!sym  // false

if (sym) {
  // ...
}

Number(sym) // TypeError
sym + 2 // TypeError
```

读取描述

```js
const sym = Symbol('foo');

String(sym) // "Symbol(foo)"
sym.toString() // "Symbol(foo)"

// es2019新加入
sym.description // // "foo"
```

可以作为属性名，作为对象属性名时，不能用点运算符

```js
let mySymbol = Symbol();

// 第一种写法
let a = {};
a[mySymbol] = 'Hello!';

// 第二种写法
let a = {
  [mySymbol]: 'Hello!'
};

// 第三种写法
let a = {};
Object.defineProperty(a, mySymbol, { value: 'Hello!' });

// 以上写法都得到同样结果
a[mySymbol] // "Hello!"
```

对象的内部，使用 Symbol 值定义属性时，Symbol 值必须放在方括号之中

```js
let s = Symbol();
let obj = {
  [s]: function (arg) { ... }
};
obj[s](123);
```

##### 属性名的遍历

Symbol 作为属性名，遍历对象的时候，该属性不会出现在`for...in`、`for...of`循环中，也不会被`Object.keys()`、`Object.getOwnPropertyNames()`、`JSON.stringify()`返回。

但是，它也不是私有属性，有一个`Object.getOwnPropertySymbols()`方法，可以获取指定对象的所有 Symbol 属性名。该方法返回一个数组，成员是当前对象的所有用作属性名的 Symbol 值。

```js
const obj = {};
let a = Symbol('a');
let b = Symbol('b');

obj[a] = 'Hello';
obj[b] = 'World';
obj.c  = '!';

const objectSymbols = Object.getOwnPropertySymbols(obj);

objectSymbols; // [Symbol(a), Symbol(b)]

// Reflect.ownKeys()方法可以返回所有类型的键名
Reflect.ownKeys(obj) // ["c", Symbol(a), Symbol(b)]

```

##### Symbol.for()，Symbol.keyFor() 

`Symbol.for()`与`Symbol()`，都会生成新的 Symbol。

区别是，前者会被登记在全局环境中供搜索，后者不会。`Symbol.for()`不会每次调用就返回一个新的 Symbol 类型的值，而是会先检查给定的`key`是否已经存在，如果不存在才会新建一个值

```js
let s1 = Symbol.for('foo');
let s2 = Symbol.for('foo');

s1 === s2 // true
```

`Symbol.keyFor()`方法返回一个已登记的 Symbol 类型值的`key`。

```js
let s1 = Symbol.for("foo");
Symbol.keyFor(s1) // "foo"

let s2 = Symbol("foo");
Symbol.keyFor(s2) // undefined
```

**`Symbol.for()`为 Symbol 值登记的名字，是全局环境的，不管有没有在全局环境运行。**

**属性描述符**

从ES5 开始，所有的属性都具备了属性描述符。

```js
var myObject = {
	a:2
};
Object.getOwnPropertyDescriptor(myObject, "a" );
// {
// value: 2,
// writable: true,
// enumerable: true,
// configurable: true
// }
```

这个普通的对象属性对应的属性描述符（也被称为“数据描述符”，因为它只保存一个数据值）可不仅仅只是一个2。它还包含另外三个特性：writable（可写）、enumerable（可枚举）和configurable（可配置）。

在创建普通属性时属性描述符会使用默认值，我们也可以使用Object.defineProperty(..)来添加一个新属性或者修改一个已有属性（如果它是configurable）并对特性进行设置。

```js
var myObject = {};
Object.defineProperty(myObject, "a", {
  value: 2,
  writable: true,
  configurable: true,
  enumerable: true
});
myObject.a; // 2
```

1. Writable

writable 决定是否可以修改属性的值。

```js
var myObject = {};
Object.defineProperty(myObject, "a", {
  value: 2,
  writable: false, // 不可写！
  configurable: true,
  enumerable: true
});
myObject.a = 3;
myObject.a; // 2
```

2. Configurable

只要属性是可配置的，就可以使用defineProperty(..) 方法来修改属性描述符：

```js
var myObject = {
a:2
};
myObject.a = 3;
myObject.a; // 3
Object.defineProperty(myObject, "a", {
  value: 4,
  writable: true,
  configurable: false, // 不可配置！
  enumerable: true
});

myObject.a; // 4
myObject.a = 5;
myObject.a; // 5
Object.defineProperty( myObject, "a", {
  value: 6,
  writable: true,
  configurable: true,
  enumerable: true
}); // TypeError
```

最后一个defineProperty(..) 会产生一个TypeError 错误，不管是不是处于严格模式，尝试修改一个不可配置的属性描述符都会出错。

### **`注意：把configurable 修改成false 是单向操作，无法撤销！`**

除了无法修改，configurable:false 还会禁止删除这个属性：

```js
var myObject = {
	a:2
};
myObject.a; // 2
delete myObject.a;
myObject.a; // undefined
Object.defineProperty(myObject, "a", {
  value: 2,
  writable: true,
  configurable: false,
  enumerable: true
});

myObject.a; // 2
delete myObject.a;
myObject.a; // 2
```

