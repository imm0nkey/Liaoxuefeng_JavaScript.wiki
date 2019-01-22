01/16/2019   
# JavaScript简介  
ECMAScript是一种语言标准，而JavaScript是网景公司对ECMAScript标准的一种实现  
# 1.快速入门  
安装Google Chrome浏览器  
安装后，随便打开一个网页，然后点击菜单"More tools"-"Developer Tools"  
点击"Console"，在这个面板里可以直接输入JavaScript代码，按回车后执行  
要查看一个变量的内容，在Console中输入`console.log(a);`，回车后显示的值就是变量的内容
## 1.1.基本语法  
### 语法
`;`结束，语句块用`{...}`  
让JavaScript引擎自动加分号在某些情况下会改变程序的语义，导致运行结果与期望不一致  
### 注释  
`//` or `/*...*/`  
## 1.2.数据类型和变量  
### Number  
JavaScript不区分整数和浮点数，统一用Number表示  
`%`是求余运算
### 字符串  
以单引号`''`或双引号`""`括起来的任意文本  
### 布尔值  
`true`和`false`两种值  
`&&`与运算，只有所有都为`true`，`&&`运算结果才是`true`  
`||`或运算，只要其中有一个为`true`，`||`运算结果就是`true`  
`!`非运算，单目运算符，把`true`变成`false`，`false`变成`true`    
### 比较运算符  
`==`会自动转换数据类型再比较，很多时候会得到非常诡异的结果  
`===`不会自动转换数据类型，如果数据类型不一致，返回`false`，如果一致，再比较  
由于JavaScript这个设计缺陷，不要使用`==`比较，始终坚持使用`===`比较  
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/2.jfif)  
`NaN`特殊的Number与所有其他值都不相等，包括它自己：  
```JavaScript
NaN === NaN; // false
```
唯一能判断`NaN`的方法是通过`isNaN()`函数：  
```JavaScript
isNaN(NaN); // true
```
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/1.jfif)   
注意浮点数的相等比较：  
```JavaScript
1 / 3 === (1 - 2 / 3); // false
```
不是JavaScript的设计缺陷  
浮点数在运算过程中会产生误差，因为计算机无法精确表示无限循环小数  
要比较两个浮点数是否相等，只能计算他们之差的绝对值，看是否小于某个阈值：  
```JavaScript
Math.abs(1 / 3 - (1 - 2 / 3)) < 0.0000001; // true
```
### null和undefined  
`null`表示一个"空"的值，和`0`以及空字符串`' '`不同，`0`是一个数值，`' '`表示长度为0的字符串，而`null`表示"空"    
在其他语言中，也有类似JavaScript的`null`的表示，例如Java也用`null`，Swift用`nil`，Python用`None`表示  
`undefined`表示值未定义  
区分两者的意义不大，大多数情况下，我们都应该用`null`，`undefined`仅仅在判断函数参数是否传递的情况下有用  
[imiyar]：undefined是一种数据类型，只有一个值属于这种数据类型，就是undefined  
```JavaScript
Null == undefined; // true  
Null === undefined; // false
```   
![Image text](https://github.com/imm0nkey/Img_Storage/blob/master/3.jfif)  
### 数组  
JavaScript的数组可以包括任意数据类型：  
```JavaScript
[1, 2, 3.14, 'Hello', null, true];
```
另一种创建数组的方法是通过`Array()`函数实现：    
```JavaScript
new Array(1, 2, 3); // 创建了数组[1, 2, 3]
``` 
强烈建议直接使用`[]`  
数组的元素可以通过索引来访问，索引的起始值为`0`    

01/17/2018
### 对象   
JavaScript的对象是一组由键-值组成的无序集合：  
```JavaScript
var person = {
    name: 'Bob',   
    age: 20,     
    tags: ['js', 'web', 'mobile'],   
    city: 'Beijing',   
    hasCar: true,    
    zipcode: null   
};
```  
JavaScript对象的键都是字符串类型，值可以是任意数据类型
上述`person`对象一共定义了6个键值对，其中每个键又称为对象的属性   
```JavaScript
对象变量.属性名  
person.name; // 'Bob'  
person.zipcode; // null
```  
### 变量  
变量不仅可以是数字，还可以是任意数据类型  
变量名是大小写英文、数字、`$`和`_`的组合，且不能用数字开头  
变量名也不能是JavaScript的关键字，如`if`、`while`等  
申明一个变量用`var`语句：  
```JavaScript
var a; // 申明了变量a，此时a的值为undefined
var $b = 1; // 申明了变量$b，同时给$b赋值，此时$b的值为1
var s_007 = '007'; // s_007是同一个字符串
var Answer = true; // Answer是一个布尔值true
var t = null; // t的值是null
```
同一变量可以反复赋值，而且可以是不同类型的变量，但只能用`var`申明一次  
动态语言：变量本身类型不固定的语言  
静态语言：在定义变量时必须指定变量类型，如果赋值的时候类型不匹配，就会报错  
Java是静态语言，和静态语言相比，动态语言更灵活  
要显示变量的内容，可以用`console.log(x)`    
使用`console.log()`代替`alert()`的好处就是可以避免弹出对话框
### strict模式   
如果一个变量没有通过`var`申明就被使用，那么该变量就自动被申明为全局变量：
```JavaScript
i = 10; // i现在是全局变量
```
在同一个页面的不同的JavaScript文件中，如果都不用`var`申明，恰好都使用了变量`i`，将造成变量`i`互相影响   
使用`var`申明的变量不是全局变量，范围被限制在该变量被申明的函数体内，同名变量在不同函数体内互不冲突   
在strict模式下运行的JavaScript代码，强制通过`var`申明变量，未使用`var`申明变量就使用的，将导致运行错误   
启用strict模式的方法是在JavaScript代码第一行写上：    
```JavaScript
'use strict';
```
测试浏览器是否支持strict模式：
```
'use strict'
// 如果浏览器支持strict模式，下面的代码将报ReferenceError错误：  
abc = 'Hello, world'; 
console.log(abc);
``` 
在本地Console中运行，如果浏览器不报错，说明浏览器太古老了   
所有JavaScript代码都应该使用strict模式  
  
01/18/2018
## 1.3.字符串    
字符串是用`''`或`""`括起来的字符表示  
如果`'`本身也是字符，可以用`""`括起来  
转义字符`\`，`\n`换行，`\t`制表符，字符`\`本身也要转义，`\\`表示字符是`\`  
ASCII字符以`\x##`形式的十六进制表示：
```JavaScript
'\x41'; // 完全等同于 'A'
```
Unicode字符用`\u####`表示：
```JavaScript
'\u4e2d\u6587'; // 完全等同于 '中文'
```
### 多行字符串  
多行字符串用反引号表示：
```JavaScript
`这是一个
多行
字符串`;
```
测试浏览器是否支持ES6标准：
```JavaScript
// 如果或浏览器不支持ES6，将报SyntaxError错误：
console.log(`多行
字符串
测试`);
```
### 模板字符串  
可以用`+`号连接多个字符串：
```JavaScript
var name = '小明';
var age = 20;
var message = '你好，' + name + '，你今年' + age + '岁了！';
alert(message);
```
ES6新增的模板字符串，会自动替换字符串中的变量：
```JavaScript
var name = '小明';
var age = 20;
var message = '你好，${name}，你今年${age}岁了！';
alert(message);
```
测试浏览器是否支持ES6模板字符串：  
```JavaScript
'use strict';

// 如果浏览器支持模板字符串，将会替换字符串内部的变量：
var name = '小明';
var age = 20;
console.log('你好，${name}，你今年${age}岁了！');
```
### 操作字符串  
字符串常见操作：  
```JavaScript
var s = 'Hello, world!';
s.length; // 13
```
获取字符串某个指定位置的字符：
```JavaScript
var s = 'Hello, world!';
  
s[0]; // 'H'
s[6]; // ' '
s[7]; // 'w'
s[12]; // '!'
s[13]; // undefined 超出范围的索引不会报错，但一律返回undefined
```  
【**需要特别注意的是，字符串是不可变的**】  
如果对字符串的某个索引赋值，不会有任何错误，但是也没有任何效果：  
```JavaScript
var s = 'Test';
s[0] = 'X';
alert(s); // s仍然为'Test'
```  
JavaScript为字符串提供了一些方法，【**注意**】，调用这些方法本身不会改变原有字符串的内容，而是返回一个新字符串：     
`toUpperCase()`把一个字符串全部变为大写：    
```JavaScript
var s = 'Hello';
s.toUpperCase(); // 返回'HELLO'
```    
`toLowerCase()`把一个字符串全部变为小写：    
```JavaScript
var s = 'Hello';
var lower = s.toLowerCase(); // 返回'hello'并赋值给变量lower
lower; // 'hello'
```    
`indexOf()`搜索指定字符串【**首次**】出现的位置：  
```JavaScript
var s = 'hello, world';
s.indexOf('world'); // 返回7
s.indexOf(World); // 没有找到指定的子串，返回-1
```
`substring()`返回指定索引区间的子串：    
```JavaScript
var s = 'hello, world'
s.substring(0, 5); // 从索引0开始到5（不包括5），返回'hello'
s.substring(7); // 从索引7开始到结束，返回'world'
```  

02/21/2018
## 1.4.数组  
JavaScript的`Array`可以包含任意数据类型，并通过索引来访问每个元素
`length`属性取得`Array`长度：
```JavaScript
var arr = [1, 2, 3.14, 'Hello', null, true];
arr.length; // 6
```
【**注意**】，直接给`Array`的`length`赋一个新的值会导致`Array`大小的变化：
```JavaScript
var arr = [1, 2, 3];
arr.length; // 3
arr.length = 6;
arr; // arr变为[1, 2, 3, undefined, undefined, undefined]
arr.length = 2;
arr; // arr变为[1, 2]
```
`Array`可以通过索引把对应的元素修改为新的值：  
```JavaScript
var arr = ['A', 'B', 'C'];
arr[1] = 99;
arr; // arr现在变为['A', 99, 'C']
```
【**注意**】，通过索引赋值超过了范围，同样会引起`Array`大小的变化：
```JavaScript
var arr = [1, 2, 3];
arr[5] = 'x';
arr; // arr变为[1, 2, 3, undefined, undefined, 'x']
```
不建议直接修改`Array`大小，访问索引时要确保索引不会越界
### indexOf
`Array`也可以通过`indexOf()`来搜索一个制定的元素位置：
```JavaScript
var arr = [10, 20, '30', 'xyz'];
arr.indexOf(10); // 元素10的索引为0
arr.indexOf(20); // 元素20的索引为1
arr.indexOf(30); // 元素30没有找到，返回-1
arr.indexOf('30'); // 元素'30'的索引为2
```
【**注意**】，数字`30`和字符串`'30'`是不同元素
### slice  
对应String的`substring()`版本，截取`Array`的部分元素，然后返回一个新的`Array`：    
```JavaScript
var arr = ['A', 'B', 'C', 'D', 'E', 'F', 'G'];
arr.slice(0, 3); // 从索引0开始，到索引3结束，但不包括索引3：['A', 'B', 'C']
arr.slice(3); // 从索引3开始到结束：['D', 'E', 'F', 'G']
```
不给`slice()`传递任何参数，会从头到尾截取所有元素，可以很容易地复制一个`Array`：  
```JavaScript
var arr = ['A', 'B', 'C', 'D', 'E', 'F', 'G'];
var aCopy = arr.slice();
aCopy; // ['A', 'B', 'C', 'D', 'E', 'F', 'G'];
aCopy === arr; // false;
```
### push和pop
`push()`向`Array`末尾添加若干元素，`pop()`把`Array`最后一个元素删除掉：
```JavaScript
var arr = [1, 2];
arr.push('A', 'B'); // 返回Array新的长度：4
arr; // [1, 2, 'A', 'B']
arr.pop(); // 'B'
arr; // [1, 2, 'A']
arr.pop(); arr.pop(); arr.pop(); // 连续pop 3次，返回1
arr; // []
arr.pop(); // 空数组继续pop不会报错，而是返回undefined
arr; // []
```
### unshift和shift  
使用`unshift()`往`Array`头部添加若干元素，用`shift()`把`Array`的第一个元素删掉；
```JavaScript
var arr = [1, 2];
arr.unshift('A', 'B'); // 返回Array新的长度：4
arr; // ['A', 'B', 1, 2]
arr.shift(); // 'A'
arr; // ['B', 1, 2]
arr.shift(); arr.shift(); arr.shift(); // 连续shift 3次，返回2
arr; // []
arr.shift(); // 空数组继续shift不会报错，而是返回undefined
arr; // []
```
   
01/22/2019
### sort  
`sort()`可以对当前`Array`进行排序，会直接修改当前`Array`的元素位置，直接调用时，按照默认顺序排序：
```JavaScript
var arr = ['B', 'C', 'A'];
arr.sort();
arr; // ['A', 'B', 'C']
```
### reverse
反转整个元素：
```JavaScript
var arr = ['one', 'two', 'three'];
arr.reverse();
arr; // ['three', 'two', 'one']
```
### splice
`splice()`方法是修改`Array`的【万能方法】，可以从指定的索引开始删除若干元素，然后再从该位置添加若干元素：  
```JavaScript
var arr = ['Microsoft', 'Apple', 'Yahoo', 'AOL', 'Excite', 'Oracle'];
// 从索引2开始删除3个元素，然后再添加两个元素：
arr.splice(2, 3, 'Google', 'Facebook'); // 返回删除的元素 ['Yahoo', 'AOL', 'Excite']
arr; // ['Microsoft', 'Apple', 'Google', 'Facebook', 'Oracle']
// 只删除，不添加：
arr.splice(2, 2); // ['Google', 'Facebook']
arr; // ['Microsoft', 'Apple', 'Oracle']
// 只添加，不删除：
arr.splice(2, 0, 'Google', 'Facebook'); // 返回[]，因为没有删除任何元素  
arr; // ['Microsoft', 'Apple', 'Google', 'Facebook', 'Oracle']  
```
### concat    
把当前`Array`和另一个`Array`连接起来，并返回一个新的`Array`：   
```JavaScript 
var arr = ['A', 'B', 'C'];
var added = arr.concat([1, 2, 3]);
added; // ['A', 'B', 'C', 1, 2, 3]
arr; // ['A', 'B', 'C']
```
【注意】，`concat`并么欸有修改当前`Array`，而是返回一个新的`Array`  
`concat()`可以接收任意个元素和`Array`，并且自动把`Array`拆开，然后全部添加到新的`Array`里：  
```JavaScript
var arr = ['A', 'B', 'C'];
arr.concat(1, 2, [3, 4]); // ['A', 'B', 'C', 1, 2, 3, 4]
```  
### join
把当前`Array`的每一个元素都用指定的字符串连接起来，然后返回连接后的字符串：  
```JavaScript
var arr = ['A', 'B', 'C', 1, 2, 3];
arr.join('-'); // 'A-B-C-1-2-3'
```
如果`Array`的元素不是字符串，将自动转换为字符串后再连接
### 多维数组
如果数组的某个元素又是一个`Array`，则可以形成多维数组：
```JavaScript
var arr = [[1, 2, 3], [400, 500, 600], '-'];
arr[1][1]; // 500
```
上述`Array`包含3个元素，其中头两个元素本身也是`Array`
## 1.5.对象
## 1.6.条件判断
## 1.7.循环
## 1.8.Map和Set
## 1.9.iterable
# 2.函数
# 3.标准对象
# 4.面向对象编程
# 5.浏览器
# 6.jQuery
# 7.错误处理
# 8.underscore
# 9.Node.js
# 10.React
# 11.期末总结