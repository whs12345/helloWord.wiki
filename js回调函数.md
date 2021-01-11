##### js 中的回调函数

###### 函数也是对象

       要想搞明白回调函数，首页要弄清楚函数的规则。

       例子：
       //可以这样创建函数
       var fn = new Function('arg1','arg2','return arg1*arg2')
       fn(2,3); //6
       这样的好处是可以传递代码给其他函数，也可以传递正则变量或者对象（代码字面上只是对象而已）
       在js中，函数是比较奇怪的，但它确确实实是对象，确切的说，函数是用Function()构造函数创建的
       Function对象。Function对象包含一个字符串，字符串包含函数的js代码。

       理解了函数也是对象，先不着急look回调函数。
       例子：
       function say(value){
         alert(value)
       }
       alert(say)
       alert(say('Hello'))
       只写变量名say返回的将会是say方法本身，以字符串的形式表现出来。
       而在变量名后加上()如say()返回的就会使say方法调用后的结果，这里弹出value的值

###### js 中函数可以作为参数传递

       look下面两段代码：
       function say(value){
         alert(value)
       }
       function execute(someFunction,value){
         someFunction(value)
       }
       execute(say,'Hello')
       与
       function execute(someFunction,value){
         someFunction(value)
       }
       execute(function(value){alert(value)},'Hello')
       上面第一段代码是将say方法作为参数传递给execute方法
       第二段则是直接将匿名函数作为参数传递给execute方法

       实际上：
       function say(value){
         alert(value)
       }
       //注意看下面，直接写say方法的方法名和下面的匿名函数可以认为是一个东西
       //这样再看上面的两段代码是不是对函数可以作为参数传递就更加清晰明了了。
       say;
       function (value){
         alert(value)
       }

       这里的say或者匿名函数就被成为回调函数

![callback01](images/callback01.png)
