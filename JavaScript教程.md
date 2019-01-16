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
`true`、`false`两种值  
`&&`与运算，只有所有都为`true`，`&&`运算结果才是`true`  
`||`或运算，只要其中有一个为`true`，`||`运算结果就是`true`  
`!`非运算，单目运算符，把`true`变成`false`，`false`变成`true`    
### 比较运算符  
`==`会自动转换数据类型再比较，很多时候会得到非常诡异的结果  
`===`不会自动转换数据类型，如果数据类型不一致，返回`false`，如果一致，再比较  
由于JavaScript这个设计缺陷，不要使用`==`比较，始终坚持使用`===`比较  
   
`NaN`特殊的Number与所有其他值都不相等，包括它自己：  
`NaN === NaN; // false`  
唯一能判断`NaN`的方法是通过`isNaN()`函数：  
`isNaN(NaN); // true`  
  
注意浮点数的相等比较：  
`1 / 3 === (1 - 2 / 3); // false`
不是JavaScript的设计缺陷  
浮点数在运算过程中会产生误差，因为计算机无法精确表示无限循环小数  
要比较两个浮点数是否相等，只能计算他们之差的绝对值，看是否小于某个阈值：  
`Math.abs(1 / 3 - (1 - 2 / 3)) < 0.0000001; // true`
### null和undefined  
`null`表示一个"空"的值，和`0`以及空字符串`' '`不同，`0`是一个数值，`' '`表示长度为0的字符串，而`null`表示"空"    
在其他语言中，也有类似JavaScript的`null`的表示，例如Java也用`null`，Swift用`nil`，Python用`None`表示  
`undefined`表示值未定义  
区分两者的意义不大，大多数情况下，我们都应该用`null`，`undefined`仅仅在判断函数参数是否传递的情况下有用  
[imiyar]：undefined是一种数据类型，只有一个值属于这种数据类型，就是undefined  
`Null == undefined; // true`  
`Null === undefined; // false`  

### 数组  
JavaScript的数组可以包括任意数据类型：
`[1, 2, 3.14, 'Hello', null, true];`
另一种创建数组的方法是通过`Array()`函数实现：  
`new Array(1, 2, 3); // 创建了数组[1, 2, 3]`  
强烈建议直接使用`[]`  
数组的元素可以通过索引来访问，索引的起始值为`0`
### 对象 
### 变量  
### strict模式 
## 1.3.字符串  
## 1.4.数组  
## 1.5.对象
# 2.函数