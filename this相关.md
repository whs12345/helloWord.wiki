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
