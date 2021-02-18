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


#### 3.js的运行（执行）机制？

      一. 概述
      浏览器的缓存机制也就是我们说的HTTP缓存机制，其机制是根据HTTP报文的缓存标识进行的，
      所以在分析浏览器缓存机制之前，我们先使用图文简单介绍一下HTTP报文，HTTP报文分为两种：

      1、HTTP请求(Request)报文，
      报文格式为：请求行 – HTTP头(通用信息头，请求头，实体头) – 请求报文主体(只有POST才有报文主体)

      请求行：POST /example/jquery/demo_test_post.asp HTTP/1.1

      请求报文主体:name=Donald+Duck&city=Duckburg

      2、HTTP响应(Response)报文，
      报文格式为：状态行 – HTTP头(通用信息头，响应头，实体头) – 响应报文主体

      状态行：HTTP/1.1 200 OK

      HTTP头：Cache-Control:private
             Content-Type:text/html
             Content-Encoding：gzip
             ...
             Content-length：160

      响应报文主体：Dear Donald.Hope you live well in Duckburg.

      注：通用信息头指的是请求和响应报文都支持的头域，
      分别为Cache-Control、Connection、Date、Pragma、Transfer-Encoding、Upgrade、Via；
      实体头则是实体信息的实体头域，分别为Allow、Content-Base、Content-Encoding、
      Content-Language、Content-Length、Content-Location、Content-MD5、Content-Range、
      Content-Type、Etag、Expires、Last-Modified、extension-header。这里只是为了方便理解，
      将通用信息头，响应头/请求头，实体头都归为了HTTP头。

      二、缓存过程分析
      浏览器与服务器通信的方式为应答模式，即是：浏览器发起HTTP请求 – 服务器响应该请求。
      那么浏览器第一次向服务器发起该请求后拿到请求结果，会根据响应报文中HTTP头的缓存标识，
      决定是否缓存结果，是则将请求结果和缓存标识存入浏览器缓存中，

      1、浏览器每次发起请求，都会先在浏览器缓存中查找该请求的结果以及缓存标识
      2、浏览器每次拿到返回的请求结果都会将该结果和缓存标识存入浏览器缓存中
      以上两点结论就是浏览器缓存机制的关键，他确保了每个请求的缓存存入与读取，
      只要我们再理解浏览器缓存的使用规则，那么所有的问题就迎刃而解了，本文也将
      围绕着这点进行详细分析。

      为了方便大家理解，这里我们根据是否需要向服务器重新发起HTTP请求将缓存过程分为两个部分，
      分别是强制缓存和协商缓存 。

      2.1强制缓存   
      强制缓存就是向浏览器缓存查找该请求结果，并根据该结果的缓存规则来决定是否使用该缓存结果
      的过程，强制缓存的情况主要有三种(暂不分析协商缓存过程)，
      （1）不存在该缓存结果和缓存标识，强制缓存失效，则直接向服务器发起请求（跟第一次发起请求一致）
      （2）存在该缓存结果和缓存标识，但是结果已经失效，强制缓存失效，则使用协商缓存（暂不分析）
      （3）存在该缓存结果和缓存标识，且该结果没有还没有失效，强制缓存生效，直接返回该结果

      那么强制缓存的缓存规则是什么？
      答：当浏览器向服务器发送请求的时候，服务器会将缓存规则放入HTTP响应的报文的HTTP头中和请求结果
      一起返回给浏览器，控制强制缓存的字段分别是Expires和Cache-Control，其中Cache-Conctrol的优先
      级比Expires高。

      2.2协商缓存
      协商缓存就是强制缓存失效后，浏览器携带缓存标识向服务器发起请求，由服务器根据缓存标识决定是否
      使用缓存的过程，

      （1）协商缓存生效，返回304
      （2）协商缓存失败，返回200和请求结果

      同样，协商缓存的标识也是在响应报文的HTTP头中和请求结果一起返回给浏览器的，控制协商缓存的字段
      分别有：Last-Modified / If-Modified-Since和Etag / If-None-Match，其中Etag / 
      If-None-Match的优先级比Last-Modified / If-Modified-Since高。

      三、总结
      强制缓存优先于协商缓存进行，若强制缓存(Expires和Cache-Control)生效则直接使用缓存，若不生效
      则进行协商缓存(Last-Modified / If-Modified-Since和Etag / If-None-Match)，协商缓存由服务
      器决定是否使用缓存，若协商缓存失效，那么代表该请求的缓存失效，重新获取请求结果，再存入浏览器
      缓存中；生效则返回304，继续使用缓存。

#### 4.JS执行上下文？

     1、概念:当函数执行时，会创建一个被称为执行上下文的内部对象（可理解为作用域）。一个执行上下文定义
     了一个函数执行时的环境。

     2、产生执行上下文的两个阶段
        在js解释器内部，每次调用执行上下文，分为两个阶段，创建阶段和激活/代码执行阶段。

        2.1创建阶段
        第一阶段是创建阶段，（当函数被调用，但未执行任何其内部代码之前）。在创建阶段主要做三件事：
        （1）创建作用域链（scope chain）
        （2）创建变量对象（函数的形参、函数声明、变量声明）
        （3）求this的值
        2.2激活/代码执行阶段
        （1）创建状态负责处理定义属性的名字，不为其指派具体值，以及形参/实参的处理。
        （2）一旦创建阶段完成，执行流进入函数并且激活/代码执行阶段，Execution Context object就会
        更新。
        2.3三个属性
        （1）对于每个执行上下文（Execution Context）都有三个重要属性，变量对象（variable object）、
        作用域链（scope chain）和this

      3.变量对象（Variable Object）
        3.1概念
        （1）变量对象(variable object) 是与执行上下文相关的 数据作用域(scope of data) 。
        （2）VO是与上下文关联的特殊对象，用于存储被定义在上下文中的 变量(variables) 和 
        函数声明(function declarations) 。
        （3）VO是一个抽象的概念，不同的上下文中，它表示使用不同的object。例如，在global全局上下文中，
        变量对象也是全局对象自身[global object]。（这就是我们可以通过全局对象的属性来指向全局变量）。
        3.2初始化过程
        进入执行上下文时，VO的初始化过程具体如下：
        （1）函数的形参（当进入函数执行上下文时） 变量对象的一个属性，其属性名就是形参的名字，
        其值就是实参的值；对于没有传递的参数，其值为undefined。
        （2）函数声明（FunctionDeclaration, FD） 变量对象的一个属性，其属性名和值都是函数对象创建出来的；
        如果变量对象已经包含了相同名字的属性，则替换它的值。
        （3）变量声明（var，VariableDeclaration） 变量对象的一个属性，其属性名即为变量名，
        其值为undefined;如果变量名和已经声明的函数名或者函数的参数名相同，则不会影响已经存在的属性。

      4.活动对象（Activation object）
      （1）只有全局上下文的变量对象允许通过VO的属性名称间接访问；
      （2）在函数执行上下文中，VO是不能直接访问的，此时由激活对象（Activation Object,缩写为AO）扮演VO的
      角色。
      （3）激活对象是在进入函数上下文时刻被创建的，它通过函数的arguments属性初始化。
      5.VO和AO的关系
      对于VO和AO的关系可以理解为，VO在不同的Execution Context中会有不同的表现：
      当在**Global Execution ontext中，可以直接使用VO；但是，
      在函数Execution Context中，AO**就会被创建。

#### 5.js的运行机制？

      涉及主线程、执行栈、异步、异步任务、任务队列、事件循环

      1、js是单线程
      所谓单线程，是指在JS引擎中负责解释和执行JavaScript代码的线程只有一个。不妨叫它主线程。

      选择单线程的原因之一是JS要操作DOM，如果多线程可能造成执行混乱。经典例子来了，有要删除节点的
      函数，有要操作节点的。万一多线程执行顺序乱了就坏了。

      2、js的异步
      单线程使得JS引擎只能一个任务结束再执行下一个，如果某任务时间较长，就会发生阻塞。为了解决这个
      问题。JS也使用了异步编程。

      简单说下同步（synchronous）和异步（asynchronous）。
      同步和异步通常是用来形容一个函数被调用时发生的行为。
      同步函数被调用时，调用必须获得预期结果后，才能继续后续行为。
      异步函数被调用时，异步函数的调用会很快完成，异步任务通常会被放到其他线程中执行。
      调用者就可以继续后续的操作，而不必等待这个任务执行完成，才运行。

      3、任务队列（task queue）和事件循环（event loop）
      同步任务和异步任务。前面我们提到过的同步函数就是同步任务。
      异步任务就是异步任务注册函数触发的的不在主线程上执行的任务。

      主线程中，同步任务组成一个执行栈（execution context stack）。

      工作线程执行的异步任务组成一个任务队列（task queue），也叫事件队列或消息队列。
      只要异步任务有了结果，就将此异步任务的结果（包含回调函数的对象）推入任务队列中。

      主线程完成执行栈中的同步任务后，就会读取任务队列，放入主线程中执行。

      主线程不断重复运行执行栈中同步任务，读取任务队列，运行异步任务的过程，
      这就叫事件循环（event loop)。

      4、异步操作的执行
      主线程我们知道，就是JS引擎负责解释执行JS代码的唯一线程，也叫JS引擎线程。
      那工作线程具体指什么，是什么执行了那些异步操作呢。

      事实上，这些异步操作是由浏览器内核的webcore来执行的，webcore包含三种webAPI ,
      分别是DOM Binding、network、timer模块。

      DOM Binding 模块处理一些DOM绑定事件，如onclick事件触发时，回调函数会立即被
      webcore添加到任务队列中。

      network 模块处理Ajax请求，在网络请求返回时，才会将对应的回调函数添加到任务队列中。

      timer 模块会对setTimeout等计时器进行延时处理，当时间到达的时候，才会将回调函数添加
      到任务队列中。

      5、Event loop

      6、setTimeout(fn,0)