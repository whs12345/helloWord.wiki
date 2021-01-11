##### new 的作用

      1.new会在内存中创建一个新的空对象
      2.new会让this指向这个新的对象
      3.执行构造函数里面的代码 目的：给这个新对象加属性和方法
      4.new会返回这个新对象（构造函数里面不需要return）


      <script>
        var Func=function(){}
        var func=new Func();
      </script>

      1.创建一个空对象
        var obj = new object()
        在js代码中，new操作符的主要作用是产生对象。通过new创建空对象，为创建对象打基底。

      2.设置原型链
        obj.__proto__ = Func.prototype;
        js中利用new操作符建好基底后，就开始下一步的js代码操作，设置原型链。new通过构造函数创建出的实例
        可以访问到构造函数原型链中的属性，也就是说，通过new操作符，原型链链接了实例和构造函数。

      3.（改变this指向）让Func中的this指向obj，并执行Func的函数体。
        var result = Func.call(obj)
        一般情况下，在js代码组中，出现this时，构造函数内部是正常工作，但当通过new操作符改变this执行后，
        所出现的返回值会被正常的返回出去。

      4.判断Func的返回值类型：如果是值类型，返回obj。如果是引用类型，就返回这个引用类型的对象。
        if(typeof result == 'object'){
          func = result;
        }else{
          func = obj
        }
        从上述一组new操作符代码中可看出，new还可用来判断Func的返回值类型。如果返回值是值类型，则正常返回。
        如果是引用类型，就返回到引用类型的对象。
