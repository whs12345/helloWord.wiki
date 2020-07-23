##### 1. .VS=操作符优先级

    let a = {n:1};
    let b=a;
    a.x = a = {n:2};

    console.log(a.x);
    console.log(b.x);

    输出结果：
            undefined
            {n:2}

    解析：由于点的优先级高于=，故先执行a.x，再执行 =

![jsl01](images/jsl01.png)

##### 2.作用域相关

    let a=0,b=0;
    function A(a){
      A = function(b){
        console.log(a + b++)
      }
      console.log(a ++ )
    }
    A(1)
    A(2)

    输出答案：1 4
    解析：A(1)执行后a=2，A(2)执行的参数b的方法

![jsl02](images/jsl02.png)

##### 3.类数组的 length

    var obj={
      "2":3,
      "3":4,
      "length":2,
      "splice":Array.prototype.splice,
      "push":Array.prototype.push
    }
    obj.push(1)
    obj.push(2)
    console.log(obj)

    答案：Object(4) [empty × 2, 1, 2, splice: ƒ, push: ƒ]
    解析:obj的length为2，第一次push，obj对象的push方法设置obj[2]=1,obj.length++;第二次push,obj对象的push方法设置obj[3]=2,obj.length++;使用console.log()方法输出的时候，因为obj上有length属性和splice方法，故将其作为数组输出打印,打印时因为数组未设置下标为 0 和 1 的值，故打印的结果就是 empty，主动获取 obj[0] = undefined。

![jsl03](images/jsl03.png)

##### 4.非匿名自执行函数，函数名只读

    var b=10;
    (function b(){
      //'use strict'
      b=20
      console.log(b)
    })()

    答案：Function b
    解析：如标题一样，非匿名自执行函数，函数名不可以修改，严格模式下会TypeError，

          非严格模式下，不报错，修改也没有用。

          查找变量b时,立即执行函数会有内部作用域，会先去查找是否有b变量的声明，有的话，直接复制

          确实发现具名函数Function b(){} 所以就拿来做b的值

          IIFE的函数内部无法进行复制(类似于const)

![jsl04](images/jsl04.png)

##### 5.非匿名自执行函数 II

    var b = 10;
    (function b(){
      //'use strict'
      var b=20
      console.log(window.b)
      console.log(b)
    })()

    答案： 10 20
    解析：访问b变量的时候,发现var b = 20;在当前作用域中找到了b变量，于是把b的值作为20

![jsl05](images/jsl05.png)

##### 6.非匿名自执行函数 III

    var b=10;
    (function b(){
      console.log(b)
      b=5
      console.log(window.b)
      var b =20
      console.log(b)
    })()

    答案：undefined 10 20
    解析：var b=20变量提升。

![jsl06](images/jsl06.png)

##### 7.变量提升

    var name = 'World!';
    (function(){
      if(typeof name === 'undefined'){
        var name = 'Jack';
        console.log('Googbye '+name);
      }else{
        console.log('Hello '+name)
      }
    })();

    答案： Goodbye Jack
    解析：在js中，fun和var会被提升

    相当于

    var name = 'World!';
    (function () {
        var name;
        if (typeof name === 'undefined') {
            name = 'Jack';
            console.log('Goodbye ' + name);
        } else {
            console.log('Hello ' + name);
        }
    })();

    巩固一下：

    var str = 'World!';
    (function (name) {
      if (typeof name === 'undefined') {
          var name = 'Jack';
          console.log('Goodbye ' + name);
      } else {
          console.log('Hello ' + name);
      }
    })(str);

    答案：Hello World
    解析：因为name已经变成函数内局部变量

![jsl07](images/jsl07.png)

##### 8.稀疏数组与密数组

    var ary = [0,1,2];
    arr[10]=10;
    ary.filter(function(x){
      return x === undefined;
    });

    答案：[]

    解析：
        0 in ary; => true

        3 in ary; => false

        10 in ary; => true

        也就是说 从 3 - 9 都是没有初始化的'坑'!, 这些索引并不存在与数组中. 在 array 的函数调用的时候是会跳过这些'坑'的.

##### 9. 浮点运算

    var two   = 0.2
    var one   = 0.1
    var eight = 0.8
    var six   = 0.6
    [two - one == one, eight - six == two]
    console.log([two - one == one, eight - six == two])

    答案：[true,false]
    解析：精度问题

![jsl08](images/jsl08.png)

##### 10.Switch

    function showCase(value) {
      switch(value) {
        case 'A':
            console.log('Case A');
            break;
        case 'B':
            console.log('Case B');
            break;
        case undefined:
            console.log('undefined');
            break;
        default:
            console.log('Do not know!');
      }
    }
    showCase(new String('A'));

    答案：Do not know!
    解析：switch 是严格比较, String 实例和 字符串不一样.

          答案自然是'Do not know'

          所以一般情况下,写switch语句，也建议写default


    function showCase2(value) {
      switch(value) {
        case 'A':
            console.log('Case A');
            break;
        case 'B':
            console.log('Case B');
            break;
        case undefined:
            console.log('undefined');
            break;
        default:
            console.log('Do not know!');
      }
    }
    showCase2(String('A'));

    答案：Case A
    解析：String('A')就是返回一个字符串A

##### 11.%运算符

    function isOdd(num) {
        return num % 2 == 1;
    }
    function isEven(num) {
        return num % 2 == 0;
    }
    function isSane(num) {
        return isEven(num) || isOdd(num);
    }
    var values = [7, 4, '13', -9, Infinity];
    values.map(isSane);

    答案：[true, true, true, false, false]
    解析：%如果不是数值会调用Number（）去转化

          '13' % 2       // 1

          Infinity % 2  //NaN  Infinity 是无穷大

          -9 % 2        // -1

          巩固： 9 % -2        // 1   余数的正负号随第一个操作数

![jsl09](images/jsl09.png)

##### 12.数组的原型

    Array.isArray(Array.prototype)

    答案：true
    解析：Array.prototype是一个数组
    数组的原型是数组，对象的原型是对象，函数的原型是函数

##### 13.宽松相等 ==

    [] == []

    答案：false
    解析：引用类型的比较，==比较的是引用地址

##### 14.==和!优先级

    [] == ![]

    答案：true
    解析：（1）!的优先级高于==，右边Boolean([])是true，取反等于false
    (2)一个引用类型和一个值去比较，把引用类型转化成值类型，左边0
    (3)所以0==false 答案是true

##### 15.数字与字符串相加减

    '5' + 3
    '5' - 3

    5 + '3'
    5 - '3'

    答案：53 2 53 2
    解析：加号有拼接功能，减号就是逻辑运算
    巩固：typeof(+ '1') //number 对非数值+-常被用来做类型转换相当于Number()

##### 16.一波骚操作+-+++-+

    1 +-+++-+1

    答案：2
    解析：+-又是一元加和减操作符号，就是数学里的正负号。负负得正哈

##### 17.又是稀疏数组？Array.prototype.amp()

    var ary = Array(3);
    ary[0]=2
    ary.map(function(elem) { return '1'; });

    答案：['1', empty × 2 ]
    解析：稀疏数组，题目中的数组其实是一个长度为3, 但是没有内容的数组, array 上的操作会跳过这些未初始化的'坑'.

Array.prototype.map 的 ployfill

    Array.prototype.map = function(callback, thisArg) {

        var T, A, k;

        if (this == null) {
            throw new TypeError(' this is null or not defined');
        }

        var O = Object(this);
        var len = O.length >>> 0;
        if (typeof callback !== 'function') {
            throw new TypeError(callback + ' is not a function');
        }
        if (arguments.length > 1) {
            T = thisArg;
        }
        A = new Array(len);
        k = 0;
        while (k < len) {
            var kValue, mappedValue;
            if (k in O) {
                kValue = O[k];
                mappedValue = callback.call(T, kValue, k, O);
                A[k] = mappedValue;
            }
            k++;
        }
        return A;
    };

##### 18.JS 是如何存储

    var a = 111111111111111110000,
    b = 1111;
    a + b;

    答案：11111111111111111000
    解析：在JavaScript中number类型在JavaScript中以64位（8byte）来存储。

    这64位中有符号位1位、指数位11位、实数位52位。

    2的53次方时，是最大值。

    其值为：9007199254740992（0x20000000000000）。

    超过这个值的话，运算的结果就会不对.

##### 19.数组比较大小

    var a = [1, 2, 3],
    b = [1, 2, 3],
    c = [1, 2, 4]
    a ==  b
    a === b
    a >   c
    a <   c

    答案：false, false, false, true
    解析：相等（==）和全等（===）还是比较引用地址

     引用类型间比较大小是按照字典序比较，就是先比第一项谁大，相同再去比第二项。

##### 20.三元运算符优先级

    var val = 'smtg';
    console.log('Value is ' + (val === 'smtg') ? 'Something' : 'Nothing');

    答案：Something
    解析：字符串连接比三元运算有更高的优先级
    所以原题等价于 'Value is true' ? 'Somthing' : 'Nonthing'
    而不是 'Value   is' + (true ? 'Something' : 'Nonthing')
    巩固：1 || fn() && fn()   //1
    1 || 1 ? 2 : 3 ;    //2

##### 21.原型

    var a ={},b=Object.prototype;
    [a.prototype === b,Object.getPrototypeOf(a) ==b]

    答案：false true
    解析：Object的实例是a,a上并没有prototype属性
    a的_ _ prototype_ _指向的是Object.prototype,也就是Object.getPrototypeOf(a)。a的原型对象是b。

##### 22.原型 II

    function f(){}
    var a = f.prototype,b=Object.getPrototypeOf(f);
    a===b

    答案：false
    解析：a是构造函数f的原型：{constructor:f}
    b是实例f的原型对象:f(){[native code]}

##### 23.函数名称

    function foo(){}
    var oldName = foo.name;
    foo.name = 'bar';
    [oldName,foo.name]

    答案：['foo','foo']
    解析：函数的名字不可变

##### 24.[typeof null,null instanceof Object]

    答案：['object',false]
    解析：null代表空对象指针，所以typeof判断成一个对象。可以说JS设计上的一个BUG
    instanceof 实际上判断的是对象上构造函数，null是空当然不可能有构造函数
    巩固：null == undefined //true    null === undefined //flase

##### 25.[[3,2,1].reduce(Math.pow),[].reduce(Math.pow)]

    答案：Error
    解析：Math.pow (x , y)  x 的 y 次幂的值
    reduce（fn,total）
    fn (total, currentValue, currentIndex, arr)
    如果一个函数不传初始值，数组第一个组默认为初始值.
    [3,2,1].reduce(Math.pow)
    Math.pow(3,2) //9
    Math.pow(9,1) //9
    巩固题：
    [].reduce(Math.pow)       //空数组会报TypeError
    [1].reduce(Math.pow)      //只有初始值就不会执行回调函数，直接返回1
    [].reduce(Math.pow,1)     //只有初始值就不会执行回调函数，直接返回1
    [2].reduce(Math.pow,3)    //传入初始值，执行回调函数，返回9

##### 26.replace

    '1 2 3'.replace(/\d/g,parseInt);

    答案：1 NaN 3
    解析：replace() 回调函数的四个参数:
    1、匹配项
    2、与模式中的子表达式匹配的字符串
    3、出现的位置
    4、stringObject 本身 。
    如果没有与子表达式匹配的项，第二参数为出现的位置.所以第一个参数是匹配项，第二个参数是位置
    parseInt('1', 0)
    parseInt('2', 2)  //2进制中不可能有2
    parseInt('3', 4)

##### 27.eval 用法

    function f(){}
    var parent = Object.getPrototypeOf(f);
    console.log(f.name)
    console.log(parent.name)
    console.log(typeof eval(f.name))
    console.log(typeof eval(parent.name))

    答案：f '' function undefined
    解析：f的函数名就是f
    parent是f原型对象的名字为"" ,
    先计算eval(f.name) 为 f,f的数据类型是function
    eval(parent.name) 为undefined, "undefined"

##### 28.new Date()

    var a = new Date("2014-03-19"),
    b = new Date(2014, 03, 19);
    [a.getDay() === b.getDay(), a.getMonth() === b.getMonth()]

    答案：[false,false]
    解析：var a = new Date("2014-03-19")    //能够识别这样的字符串，返回想要的日期
    Wed Mar 19 2014 08:00:00 GMT+0800 (CST)
    b = new Date(2014, 03, 19);       //参数要按照索引来
    Sat Apr 19 2014 00:00:00 GMT+0800 (CST)
    月是从0索引，日期是从1
    getDay()是获取星期几
    getMonth()是获取月份所以都不同
    巩固： [a.getDate() === b.getDate()] //true

##### 29.new Date() II

    var a= Date(0);
    var b= new Date(0);
    var c= new Date();
    [a === b,b===c,a===c];

    答案：[false,false,false]
    解析：当日期被作为构造函数调用时，它返回一个相对于划时代的对象（JAN 01 1970）。
    当参数丢失时，它返回当前日期。当它作为函数调用时，它返回当前时间的字符串表示形式。
    a是字符串   a === b // 数据类型都不同，肯定是false
    b是对象     b === c // 引用类型，比的是引用地址
    c也是对象   a === c // 数据类型都不同，肯定是false

##### 30.new Date III

    var a = new Date('epoch');

    答案：Invalid Date {}
    解析：您得到“无效日期”，这是一个实际的日期对象（一个日期的日期为true）。但无效。这是因为时间内部保持为一个数字，在这种情况下，它是NA。
    在chrome上是undefined正确的是格式是var d = new Date(year, month, day, hours, minutes, seconds, milliseconds);

##### 31.Function.length

    var a = Function.length,
    b = new Function().length;
    a===b

    答案：false
    解析：首先new在函数带（）时运算优先级和.一样所以从左向右执行,new Function() 的函数长度为0,Function.length=1
    巩固：function fn () {
         var a = 1;
    }
    console.log(fn.length)
    //0 fn和new Function()一样

##### 32.[1,2,5,10].sort()

    不写回调函数的话，js 默认使用字典序（alphanumeric）来排序。因此结果为[1,10,2,5]
    想得到正确排序：应该[1,2,5,10].sort((a,b)=>a-b)

##### 33."b"+"a"++"a"+"a"

    答案：'baNaNa'
    解析：上面的表达式相当于'b'+'a'+(+'a')+'a',其中(+'a')是NaN，所以：结果为baNaNa

##### 34.闭包

    let res = new Array();
    for(var i=0;i<10;i++){
      res.push(function(){
        return console.log(i)
      })
    }
    res[0]();
    res[1]();
    res[2]();

    答案：10 10 10

![jsl10](images/jsl10.png)

期望输出的是 0,1,2，实际上不是。原因是涉及到作用域。怎么解决呢？

    1.[x]使用let代替var，形成块级作用域
    let res = new Array();
    for(let i=0;i<10;i++){
      res.push(function(){
        return console.log(i)
      })
    }
    res[0]();
    res[1]();
    res[2]();

    答案：0,1,2

![jsl11](images/jsl11.png)

    2.[x]使用bind函数
    let res = new Array();
    for(var i=0;i<10;i++){
      res.push(
        console.log.bind(null,i)
      )
    }
    res[0]();
    res[1]();
    res[2]();

    答案：0,1,2

![jsl12](images/jsl12.png)

##### 35.又一经典闭包问题

    function fun(n,o){
      console.log(o)
      return{
        fun:function(m){
          return fun(m,n)
        }
      }
    };

    var a = fun(0);
    a.fun(1);
    a.fun(2);
    a.fun(3);

    答案：undefined 0 0 0
    解析：a = fun(0),o为undefined,输出undefined且返回
    fun:function(m){return fun(m,0)}
    a.fun(1)即fun(1,0),输出0;
    a.fun(2)即fun(2,0),输出0;
    a.fun(3)即fun(3,0),输出0;

![jsl13](images/jsl13.png)

    function fun(n,o){
      console.log(o)
      return{
        fun:function(m){
          return fun(m,n)
        }
      }
    };
    var b=fun(0).fun(1).fun(2).fun(3)

    答案：undefined 0 1 2
    解析：b = fun(0),o为undefined,输出undefined且返回
    fun:function(m){return fun(m,0)}
    fun(0).fun(1)相当于fun(0,undefined).fun(1,0)
    fun(0).fun(1).fun(2).fun(3)相当于
    fun(0,undefined).fun(1,0).fun(2,1).fun(3,2)
    因此结果：undefined 0 1 2

![jsl14](images/jsl14.png)

    function fun(n,o){
      console.log(o)
      return{
        fun:function(m){
          return fun(m,n)
        }
      }
    };
    var c = fun(0).fun(1);
    c.fun(2);
    c.fun(3)

    答案：undefined 0 1 1
    解析：c = fun(0),o为undefined,输出undefined且返回
    fun:function(m){return fun(m,n)}
    fun(0).fun(1)相当于fun(0,undefined).fun(1,0)输出
    undefined 0且返回
    c = fun:function(m){return fun(m,1)}
    所以:c.fun(x)相当于fun(x,1)，输出 1

![jsl15](images/jsl15.png)

##### 36.隐式转换

    var a = [0];
    if(a){
      console.log(a==true);
    }else{
      console.log("wut");
    }

    答案：false

    function fn(){
      return 20;
    }
    console.log(fn + 10);

    答案：function fn(){
      return 20;
    }10
    解析：fn是函数本身，没有调用无返回值，则调用toString()返回本身字符串，+拼接作用

    function fn(){
      return 20;
    }
    fn.toString=function(){
      return 10;
    }
    console.log(fn+10)

    答案：20
    解析：fn是函数本身，没有调用无返回值，则调用toString()返回10，+加法运算

    function fn(){
      return 20;
    }
    fn.toString = function(){
      return 10;
    }
    fn.valueOf = function(){
      return 5;
    }
    console.log(fn+10)

    答案：15
    解析：fn是函数本身，没有调用无返回值，则调用toString() valueOf()返回5，+加法运算

##### 37.你真的了解操作符吗

    [1<2<3,3<2<1]

    答案：true true

##### 38. 0.1 + 0.2 !== 0.3?

    0.1+0.2 === 0.3

    答案：false

    解析：问你这个题目的时候，你可以牵扯出很多问题，比如JS如何存储小数的呢？
    比如聊一聊二进制，比如实际开发中，遇到精度的问题，你是怎么解决的，你有什么好办法。
    聊完这个，你可以牵扯出最大安全数，比如JavaScript的最大安全整数是多少，超出这个范围的话，怎么解决精度问题呢？
    ES规范中新提出的BigInt解决了什么问题呢，你又发现了BigInt中哪些坑呢？
    如何解决精度问题呢？

##### 39.arguments

    function sidEffecting(ary){
      ary[0] = ary[2];
    }
    function bar(a,b,c){
      c=10
      sidEffecting(arguments);
      return a + b + c;
    }
    function demo (arg){
      arg.name = 'new Name'
    }
    console.log(bar(2,2,2))

    答案：22

    function sidEffecting(ary) {
          ary[0] = ary[2];
    }
    function bar(a, b, c = 4) {
        c = 10
        sidEffecting(arguments);
        return a + b + c;
    }
    function demo (arg) {
        arg.name = 'new Name'
    }
    console.log(bar(2, 2, 2))

    答案：14
    解析：当非严格模式中的函数「有」包含剩余参数、默认参数和解构赋值，那么arguments对象中的值「不会」跟踪参数的值（反之亦然）。
    找到这句话，bar函数存在默认参数，并且在非严格模式下，所以不会跟踪参数的值，自然结果就14

##### 40.['1','2','3'].map(parseInt)

map 接受两个参数，一个 callback,一个 this，即调用函数时 this 指向，其中 callback 回调函数是三个参数，一个 currentValue、index、array；

parseInt 接受两个参数：string，radix(基数)

返回 NaN 的两种情况：

1.radix 小于 2 或者大于 36，或

2.第一个非空格字符不能转换为数字。

当 radix 是 undefined、0 或者未指定时，js 会假定一下情况：

1.如果输入的 string 以 "0x"或 "0x"（一个 0，后面是小写或大写的 X）开头，那么 radix 被假定为 16，字符串的其余部分被解析为十六进制数。

2.如果输入的 string 以 "0"（0）开头， radix 被假定为 8（八进制）或 10（十进制）。具体选择哪一个 radix 取决于实现。ECMAScript 5 澄清了应该使用 10 (十进制)，但不是所有的浏览器都支持。因此，在使用 parseInt 时，一定要指定一个 radix。

3.如果输入的 string 以任何其他值开头， radix 是 10 (十进制)。

    parseInt('1',0);
    parseInt('2',1);
    parseInt('3',2);

    答案：1 NaN NaN

##### 41.Math.min()为什么比 Math.max()大?

    Math.min() < Math.max()

    答案：false
    解析：Math.min的参数是0个或者多个。如果是多个参数，则返回参数中最小的。
    如果是0个参数，或者没有参数，则返回 Infinity。
    而Math.max()没有传递参数时返回的是 -Infinity。

##### 42.[].concat[1,2,3]

    [].concat[1,2,3]不是[].concat([1,2,3]);
    答案：undefined
    解析：1.第一步计算[].concat,结果是Array.prototype.concat
    2.第二步执行一个逗号操作符，逗号操作符对它的每个操作对象求值（从左至右），然后返回最后一个操作对象的值。
    >1,2,3
    返回3
    3.第三步执行一个数组访问运算或者属性访问运算。
    所以上面[].concat[1,2,3]等价于Array.prototype.concat[3]

    故答案为：undefined

##### 43.[1,2,NaN,3].indexOf(NaN)

    [1,2,NaN,3].indexOf(NaN)

    答案：-1
    解析：indexOf方法会进行严格相等判断
    NaN ！== NaN

第一种方法：先要判断类型，是因为字符串转换会先转换成数字，转换失败为 NaN。所以和 NaN 相等。

    let realIsNaN = value => typeof value === 'number' && isNaN(value);

    isNaN('jjj') -> true

第二种方法：

    let realIsNaN = value => value !==value;

##### 44.Number.isFinite & isFinite

    Number.isFinite('0') === isFinite('0');
    Number.isFinite(0) === isFinite('0');

    答案：false true
    解析：Number.isFinite()检测有穷性的值，唯一和全局isFinite()函数相比，这个方法不会强制将一个非数值的参数转换成数值，这就意味着，只有数值类型的值，且是有穷的（finite），才返回true。

##### 45.一道容易被人轻视的面试题

    function Foo(){
      getName = function(){
        alert(1);
      };
      return this;
    }
    Foo.getName = function(){
      alert(2);
    }
    Foo.prototype.getName = function(){
      alert(3);
    }
    var getName = function(){
      alert(4);
    }
    function getName(){
      alert(5);
    }

    //请写出一下输出结果：
    Foo.getName();
    答案：alert(2)

    getName();
    答案：alert(4)

    Foo().getName();
    答案：alert(1)

    getName();
    答案：alert(1)

    new Foo.getName();
    答案：alert(2)

    new Foo().getName();
    答案：alert(3)

    new new Foo().getName();
    答案：alert(3)

##### 46.push 方法

    let newList = [1,2,3].push(4);
    console.log(newList.push(4))

    答案：Error
    解析：Array.prototype.push()返回的是新数组的长度，所以呢4.push(5)自然Error

##### 47.自动分号插入

    function foo1(){
      return {
        bar:'hello'
      }
    }

    function foo2(){
      return  //自动会加上一个分号;
      {
        bar:'hello'
      }
    }

    var a = foo1();
    var b = foo2();
    console.log(a)
    console.log(b)

    答案：{bar:'hello'} undefined

##### 48.let var

    function foo(){
      let a = b =0;
      a ++;
      return a;
    }
    foo();
    typeof a;
    typeof b;

    答案：undefined number
    解析：上面的let a = b = 0; 等价于 window.b = 0, let a = b;

##### 49.眼力题

    const length = 4;
    const numbers = [];
    for (var i = 0; i < length; i++);{
      numbers.push(i + 1);
    }

    numbers;

    答案：[5]
    解析：唯一需要注意的就是for语句后面带了;
    加了;，会认为for执行完，所以指定的都是空语句，最后numbers为[5]

##### 50.获取字符串中特定索引字符

    console.log('hello World'[4])

    答案：o
    解析：使用的就是方括号表示法获取字符串特定索引的字符，值得注意的是，IE7低版本使用的是charAt()

##### 51. !==

    const name = 'TianTianUp'
    console.log(!typeof name === 'string')
    console.log(!typeof name === 'object')

    答案：false false
    解析：typeof name 返回的是 ’string‘, 字符串’string‘是一个truthy值。因此！typeof name 返回一个布尔值false。所以
    false === ’string'
    和 false === ’object‘返回false
    (检测一个类型的值话，我们应该使用 !==而不是!typeof)

##### 52.forEach

    const nums = [1, 2, 3, 4, 5, 6];
    let firstEven;
    nums.forEach(n => {
      if (n % 2 ===0 ) {
        firstEven = n;
        return n;
      }
    });
    console.log(firstEven);

    答案：6
    解析：唯一需要注意的就是forEach源码是怎么写的，看过源码的都知道，forEach使用return是不能中止循环的，或者说每一次调用callback函数，终止的是当前的一次，而不是整个循环。
