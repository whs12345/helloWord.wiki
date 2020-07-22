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
