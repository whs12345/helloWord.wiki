##### this 指向一般在函数定义的时候是确定不了的，只有函数执行的时候才可以确定 this 的指向，实际上 this 指向的是调用自身的对象

###### 1.全局中的 this

      全局中的this是window对象
      function a() {
        var user = '追梦人'
        console.log(this.user) //undefined
        console.log(this)      //window
      }
      a()
      console.log('=====================')
      window.a()

      解析：a()和window.a()结果相同

![thisxg01](images/thisxg01.png)

      注意：严格模式("use strict")下,全局this是undefined
      "use strict"
       function a() {
        var user = '追梦人'
        console.log(this)
      }
      a()  //undefined
      console.log('=====================')
      window.a() //window

![thisxg02](images/thisxg02.png)

###### 2.事件处理函数中的 this

      <div class="sidebar" id="clickid">click me</div>
      <script type="text/javascript">
        var clickid = document.getElementById('clickid')
        clickid.onclick = function() {
          console.log(this)
        }
      </script>
      输出：<div class="sidebar" id="clickid">click me</div>
      解析：事件处理函数中的this指向触发事件的元素

###### 3.自执行函数中的 this

      *在非严格模式下浏览器中运行，this指的是window
      *在非严格模式node交互界面中，this指的是默认暴漏出的模块
      *在非严格模式node的js文件中，this指的是global对象
      (function(){
        console.log(this); //window
      })()

      // 在严格模式下this为undefined (严格模式下函数调用时省略window)
      (function(){
        "use strict" //开启严格模式
        console.log(this); //undefined
      })()

###### 4.call、bind 中的 this

      //函数.call()会直接调用该函数，并且call中的第0个参数就是函数执行中的this，后面的参数
      是函数执行时的参数
      function fn(m,n){
        console.log(this.a)
      }
      fn.call({a:1},2,3) //1

      //函数.bind()会返回一个新函数，新函数的参数就是原函数执行中的this，这个新函数不会立即
      执行，this被修改，但是只能修改一次
      function fn(){
        console.log(this.b)
      }
      var fn1=fn.bind({b:2});
      fn1() //2

###### 5.箭头函数中的 this

      与定义时环境中的this一样，bind和call不能修改其内部的this执行
      var fn=()=>{
        console.log(this)
      }

      fn() //window

      var box = document.getElementById('box')
      box.onclick = function(){
        setTimeout(()=>{
          console.log(this) //box
        },2000)
      }

      全局中定义箭头函数this为window对象
      fn()=>{
        console.log(this)
      }
      fn();//window

      对象内部定义的箭头函数this指向window
      <script>
        var a=1;
        var obj={
          a:2,
          fn1:()=>{
            console.log(this.a)
          },
          fn2:functon(){
            console.log(this.a)
          }
        }
        obj.fn1(); //1
        obj.fn2(); //2
      </script>
      归根到底，obj对象也是在全局中定义的，但是普通的函数就指向对象本身了，因为普通函数被谁调用，
      this就指向谁

      对象内部的函数返回箭头函数
      <script>
        var x=1;
        var obj1={
          x:2,
          fn3:funcion(){
            return function(){
              console.log(this.x)
            }
          },
          fn4:function(){
            return ()=>{
              console.log(this.x)
            }
          }
        }
        var innerFn3 = obj1.fn3();
        innerFn3() //1 this为window，因为此此处的innerFn3是全局中调用的

        var innerFn4 = obj1.fn4();
        innerFn4() //2  this为obj1，因为此处的innerFn4是在obj内部定义的
      </script>

###### 6.对象方法内部的 this

      对象调用对象内部的函数时，this指向该对象
      var obj1={
        a:1,
        fn1:function(){
          console.log(this)
        }
      }
      obj1.fn1(); //obj
      obj1.fn1.bind({z:'z'})() //z

      但是如果后续添加的函数是箭头函数，this指向还是遵循箭头函数定义在哪里，this就指向谁
      var obj2={
        m:2
      };
      //全局定义一个箭头函数fn3
      var fn3=()=>{
        console.log(this)
      }
      obj2.fn3=fn3;
      obj2.fn3();//window

      多层嵌套对象中的函数调用时，this指向为‘就近原则’
      var obj3={
        x:1,
        y:{
          p:3,
          fn1:function(){
            console.log(this)
          }
        },
      }
      obj3.y.fn1() //y对象

      var temp = obj3.y.fn1;
      temp() //window

###### 7.构造函数中的 this

      function Person(name,age){
        this.name =name;
        this.age = age;
        return 1; //返回非null的对象，那么实例化的对象就是返回其的对象
        //return {}
      }
      var p1 = new Person('张三',20);
      console.log(p1)

###### 8.原型链上函数的 this

      var p={
        a:1,
        fn:function(){
          console.log(this.a)
        }
      }
      var c = Object.create(p) //以p为模板创建一个新的对象
      console.log(c)
      console.log(c.a) //如果一个对象上没有某个属性或者方法时，它会随着原型链__proto__去找
      console.log(c.__proto__) //p对象
      console.log(p.__proto__) //js内置对象

      c.fn() //1

###### 9.geter 和 seter

      var obj={
        a:1,
        b:2,
        get sum(){
          console.log('正在尝试访问sum...');
          return this.a + this.b
        },
        set sum(z){
          console.log('正在设置sum');
          this.a=z/2;
          this.b=z/2;
        }
      }
      console.log(obj.sum)
