#### 1.浏览器从输入URL到页面渲染的过程？

   1. 浏览器和向服务器发起一个HTTP请求
   2. 要进行DNS解析
      先找浏览器缓存 chrome://net-internals/#dns
      再找操作系统缓存
      读取本地HOST文件
      发起网络DNS请求调用
      得到最后的服务器IP
   3. 客户端启动一个随机端口，经过三次握手进入到服务器的网卡。
    (cdm上可以输入netstat,可以看到本机开启的随机端口，
    小于65535的)
   4. 浏览器就可以发送真正的请求
   5. 服务器接收到HTTP请求，解析路径和参数，经后台的处理完成响应。
   6. 浏览器可以收到服务器端的响应，并开始渲染页面。DOM树+CSS树=Render Tree
   7. 添加用户与界面的交互，绑定一些事件，执行一些动态的行为.
   8. 还可刷新一些局部内容。

   简单:
    浏览器根据请求的 URL 交给 DNS 域名解析，找到真实 IP ，向服务器发起请求；

    服务器交给后台处理完成后返回数据，浏览器接收⽂件（ HTML、JS、CSS 、图象等）；

    浏览器对加载到的资源（ HTML、JS、CSS 等）进⾏语法解析，
    建⽴相应的内部数据结构如 HTML 的 DOM ）；

    载⼊解析到的资源⽂件，渲染⻚⾯，完成。


#### 2.promise、promise.all(),如何实现多个promise，其中一个报错，其他的可以继续执行？

    promise
      promise是一个对象，对象和和函数的区别在于对象可以保存状态，函数不可以（闭包函数例外）
      
      保留函数的return功能，因此无需层层传递callback，进行回调获取数据

      异步

    promise详解:

        new Promise(
          function (resolve, reject) {
            // 一段耗时的异步操作
            resolve('成功') // 数据处理完成
            // reject('失败') // 数据处理出错
          }
        ).then(
          (res) => {console.log(res)},  // 成功
          (err) => {console.log(err)} // 失败
        )

        1.resolve作用是，将Promise对象的状态从“未完成”变为“成功”（即从 pending 变为 resolved），
          在异步操作成功时调用，并将异步操作的结果，作为参数传递出去；
        reject作用是，将Promise对象的状态从“未完成”变为“失败”（即从 pending 变为 rejected），
          在异步操作失败时调用，并将异步操作报出的错误，作为参数传递出去。
        2.promise有三个状态：
          1、pending[待定]初始状态
          2、fulfilled[实现]操作成功
          3、rejected[被否决]操作失败
          当promise状态发生改变，就会触发then()里的响应函数处理后续步骤；
        3.promise状态一经改变，不会再变。
          Promise对象的状态改变，只有两种可能：
          从pending变为fulfilled
          从pending变为rejected。
          这两种情况只要发生，状态就凝固了，不会再变了。

        new Promise()返回的是promise对象

        promise作为队列最为重要的特性，我们在任何一个地方生成了一个promise队列之后，
        我们可以把他作为一个变量传递到其他地方。


        假如在.then()的函数里面不返回新的promise，会怎样？
        .then()
        1、接收两个函数作为参数，分别代表fulfilled（成功）和rejected（失败）
        2、.then()返回一个新的Promise实例，所以它可以链式调用
        3、当前面的Promise状态改变时，.then()根据其最终状态，选择特定的状态响应函数执行
        4、状态响应函数可以返回新的promise，或其他值，不返回值也可以我们可以认为它返回了一个null；
        5、如果返回新的promise，那么下一级.then()会在新的promise状态改变之后执行
        6、如果返回其他任何值，则会立即执行下一级.then()

        .then()里面有.then()的情况
        1、因为.then()返回的还是Promise实例
        2、会等里面的then()执行完，再执行外面的

        错误处理：

          第一种：reject('错误信息').then(() => {}, () => {错误处理逻辑})
          第二种：throw new Error('错误信息').catch( () => {错误处理逻辑})
          推荐使用第二种方式，更加清晰好读，并且可以捕获前面所有的错误
          （可以捕获N个then回调错误）

        第一种:
            catch()+then()
            catch也会返回一个promise实例，并且是resolved状态
        
        第二种：
            抛出错误变为rejected状态，所以绕过两个then直接跑到最下面的catch


        Promise.all() 批量执行
        Promise.all([p1, p2, p3])用于将多个promise实例，包装成一个新的Promise实例，
        返回的实例就是普通的promise
        它接收一个数组作为参数
        数组里可以是Promise对象，也可以是别的值，只有Promise会等待状态改变
        当所有的子Promise都完成，该Promise完成，返回值是全部值得数组
        有任何一个失败，该Promise失败，返回值是第一个失败的子Promise结果

        Promise.race其中任意一个完成即整个完成


        实现多个promise，互不影响的情况
        let p1 = Promise.resolve(1)
        let p2 = Promise.resolve(2)
        let p3 = Promise.resolve(3)
        let p4 = Promise.resolve(4)
        let p5 = Promise.reject("error")
        let arr = [p1, p2, p3, p4, p5];

        let all = Promise.all(
            arr.map((promise) =>
                promise.catch((e) => { console.log("错误信息" + e) })
            )
        )
        all.then(res => {
            console.log(res)
        }).catch(err => console.log(err));

        解析:使用promise和map组合实现
