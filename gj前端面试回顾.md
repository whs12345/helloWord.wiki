#### 1.浏览器从输入 URL 到页面渲染的过程？

1.  浏览器和向服务器发起一个 HTTP 请求
2.  要进行 DNS 解析
    先找浏览器缓存 chrome://net-internals/#dns
    再找操作系统缓存
    读取本地 HOST 文件
    发起网络 DNS 请求调用
    得到最后的服务器 IP
3.  客户端启动一个随机端口，经过三次握手进入到服务器的网卡。
    (cdm 上可以输入 netstat,可以看到本机开启的随机端口，
    小于 65535 的)
4.  浏览器就可以发送真正的请求
5.  服务器接收到 HTTP 请求，解析路径和参数，经后台的处理完成响应。
6.  浏览器可以收到服务器端的响应，并开始渲染页面。DOM 树+CSS 树=Render Tree
7.  添加用户与界面的交互，绑定一些事件，执行一些动态的行为.
8.  还可刷新一些局部内容。

简单:
浏览器根据请求的 URL 交给 DNS 域名解析，找到真实 IP ，向服务器发起请求；

    服务器交给后台处理完成后返回数据，浏览器接收⽂件（ HTML、JS、CSS 、图象等）；

    浏览器对加载到的资源（ HTML、JS、CSS 等）进⾏语法解析，
    建⽴相应的内部数据结构如 HTML 的 DOM ）；

    载⼊解析到的资源⽂件，渲染⻚⾯，完成。

#### 2.promise、promise.all(),如何实现多个 promise，其中一个报错，其他的可以继续执行？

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

#### 3.js 的运行（执行）机制？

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

#### 4.JS 执行上下文？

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

#### 5.js 的运行机制？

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

#### 6.js 闭包（底层原理）

     简单而言：1、函数中有函数作为返回值返回；2、内部函数使用外函数的变量；3、外部函数被调用

     例子:
     let x = 1;
      function A(y){
        let x = 2;
        function B(z){
            console.log(x+y+z);
        }
        return B;
      }
      let C = A(2);
      C(3);

      1.所有代码执行都必须放在栈内存中执行，浏览器刚开始加载页面的时候会形成一个栈内存ECStack，
      也就是在内存空间里分配出一块空间来供代码执行。
      2.ECStack执行环境栈形成之后代码就可以执行来，首先全局的代码执行的时候要形成一个全局的执行上下文EC(G)
      3.全局的执行上下文在形成之后要整体进栈执行，函数形成的私有的上下文也是要进栈(进入ECStack)执行的
      4.所以以后的图解都不再画ECStack了，默认每一个形成的执行上下文肯定会进栈执行的。

      GO和VO(G)本身不是一样的：
      GO全局对象(浏览器中指window)：是放在栈内存中的即堆内存，存放浏览器内置的API
      VO(G)全局变量对象：是放在栈中的，即执行上下文中的空间，全局上下文中创建的变量
      GO和VO(G)的关联：
      基于var/function在全局上下文中声明的全局变量也会给GO赋值一份（两者存在映射机制，
      一个改变另一个也随之改变）
      但是基于let/const等ES6方式在全局上下文中创建的全局变量和GO没有关系

      5.代码在执行之前都会进行变量提升:function A(y){……}，提前声明+定义，函数是引用数据类型，
      所以会创建一个堆内存，这个堆内存是在全局上下文中创建的，所以一定会与全局上下文有一个关联，
      所有的堆内存都会有一个16进制都地址，比如0x00000。在函数这个堆内存里首先存储的是代码字符串
      (函数体中的代码)，因为函数也是对象，所以这个堆中也存有健值对：name:A、length:1(形参个数)、
      prototype、proto。
      创建函数的时候就已经声明了它的作用域，此函数A的作用域就是创建时的上下文即全局上下文
      EC(G)–[[scope]]:EC(G)创建函数时就声明了作用域。
      6.函数堆创建好后将这个堆地址0x0000放入栈的VO(G)中，这个引用值的地址创建好后再创建变量A，
      然后再将两者关联起来。
        第一步：创建值；
        第二步：创建变量；
        第三步：两者关联起来。
      7.变量提升之后代码执行：
        第一步：let x = 1;在VO(G)中创建值1，再创建变量x，然后将两者关联起来；
        第二步：function A(y){};此步在变量提升阶段已经执行完了，不再重复执行;
        第三步：let C = A(2);
            1.先创建值，所以要先执行函数A(2)，将函数执行后的返回结果当作值放入VO(G)中，
            然后再创建变量C，最后两者关联起来。
            2.函数执行的时候一定会形成一个执行上下文，形成上下文后一定也会进栈执行，
            EC(A)私有上下文[一定也会进栈执行]。
            3.这个EC(A)中有AO(A)私有的变量对象，在代码执行之前先初始化作用域链：<EC(A),EC(G)>
            4.->初始化THIS->初始化ARGUMENTS
            5.->形参赋值：y=2[形参是私有变量]，所以此步操作也会在AO(A)中创建一个值2，
            再创建一个变量y，最后将两者关联起来。
            6.->变量提升：function B(z){……}；
              1.函数B是一个引用数据类型，在当前这个上下文中形成一个堆内存，地址为0x0001[形参z]，
              作用域[[scope]]:函数B创建时的上下文即EC(A).
              2.这个函数堆中存放函数体中的代码的字符串，还有一些健值对：name:b;length:1;等。
              3.创建好后将这个堆地址0x0001放入AO(A)中，然后创建变量B，最后将两者关联起来。
            7.->代码执行：
              第1步：let x=2;在AO(A)中创建值2，创建变量x，两者关联；
              第2步：function B(z){} 此步在变量提升阶段已经执行过了。
              第3步：return B;将私有变量B的值作为返回值返回0x0001。
        第四步：在VO(G)中放入函数A执行后的值0x0001,VO(G)中创建变量C，将两者关联起来。
        第五步：函数A中创建的堆内存函数B被函数A以外的全局上下文中的变量C占用了，所以函数堆B肯定不会被释放，
        进而函数A的上下文EC(A)也不会被释放，出栈就是被释放，不出栈就是不被释放，所以EC(A)这个执行上下文就
        不能出栈释放了。

            函数执行：

            1.形成私有的上下文；
            2.进栈执行
            3.一系列操作(代码执行之前[初始化一些列操作等]和代码执行)
            4.正常情况下代码执行完私有上下文会出栈（出栈后被释放，以此节约内存的空间）；但是有特殊情况：
            如果当前私有上下文中的某个东西（一般是一个堆）被上下文以外的事物占用了，则上下文不会再出栈释放，
            也就是形成不销毁的上下文；

        释放的标准是看当前上下文中有没有东西被外部占用。
        第六步：C(3)，此函数执行，形成一个EC©执行上下文：

          这个EC©中会开辟一个AO©私有变量对象
          初始化作用域链：<EC©,EC(A)>
          初始化THIS-初始化ARGUMENTS
          形参赋值：z=3；在AO©中添加一个值3和变量Z，最后两者关联。Z是私有变量
          变量提升
          代码执行：
            console.log(x+y+z);
            x:EC(A)中的x
            y:EC(A)中的y
            x:自己私有的
            遇到变量先看是否为自己私有的，不是私有的则按照作用域链向上查找，如果不是上级的，
            则继续查找……知道EC(G)为止 – 作用域链的查找机制

        函数C因为没有别外界占用，所以执行完后出栈释放，那么EC©被释放后EC(A)会不会被释放？
        不会被释放，因为EC(A)中的函数C的堆地址还被全局变量C占用着，如果想让EC(A)被释放需要
        将全局变量C=null；null是空对象指针。

        函数执行会形成全新的私有上下文，这个上下文可能被释放，也可能不被释放，不论是否被释放，它的作用是：

        1.保护：划分一个独立的代码执行区域，在这个区域中有自己私有变量存储的空间，而用到的私有变量
        和其它区域中的变量不会有任何的冲突（防止全局变量污染）
        2.保存：如果上下文不被销毁，那么存储的私有变量的值也不会被销毁，可以被其下级上下文中调取使用
        ======================
        我们把函数执行的时候形成的私有上下文，来保存和保护私有变量的机制，称之为“闭包” =>它是一种机制，
        不是具体代码。
        函数执行的时候形成的私有的上下文既能保护私有变量不被外界干扰，如果不销毁的话，又能保存私有变
        量供下级上下文调用。从专业角度来说函数一执行，形成的私有的上下文就是闭包。
        其实每一个函数执行的时候都会形成一个闭包，但是因为函数执行形成的私有上下文存在的时间太短了，
        代码一执行完就会被释放掉，所以一般不把函数作为闭包。
        3.只要形成私有上下文其实都可以被称为闭包，都要保护和保存的机制，但是市面上一般认为只有形成的私
        有上下文不被释放，才算是闭包（因为如果一但释放，之前的东西也就不存在了）；还有人认为，只有下级
        上下文用到了此上下文中的动西才算闭包；

#### 7.js 继承

     继承，就需要提供一个父类（以供继承用）

    //父类
     function  Person(name){//给构造函数添加了参数
        this.name = name;
        this.sum = function(){
          console.log(this.name)
        }
     }
     Person.prototype.age = 10;//给构造函数添加了原型属性

     1.原型链继承

     //原型链继承
     function Per(){
       this.name='ker'
     }
     Per.prototype = new Person()//重点
     var per1 = new Per();
     console.log(per1.age) //10
     //instanceof 判断元素是否在另一个元素的原型链上
     //per1继承了Person的属性，返回true
     console.log(per1 instanceof Person);//true

     重点：让新实例的原型等于父类的实例。

      特点：1、实例可继承的属性有：实例的构造函数的属性，父类构造函数属性，父类原型的属性。
          （新实例不会继承父类实例的属性！）

      缺点：1、新实例无法向父类构造函数传参。
            2、继承单一。
            3、所有新实例都会共享父类实例的属性。（原型上的属性是共享的，一个实例修改了原型属性，
                另一个实例的原型属性也会被修改！）

    2.借用构造函数继承

      //借用构造函数继承
      function Con(){
        Person.call(this,'jer');//重点
        this.age = 12;
      }
      var con1 = new Con();
      console.log(con1.name) //jer
      console.log(con1.age) //12
      console.log(con1 instanceof Person)//false

      重点：用.call()和.apply()将父类构造函数引入子类函数（在子类函数中做了父类函数的自执行（复制））

      特点：1、只继承了父类构造函数的属性，没有继承父类原型的属性。
            2、解决了原型链继承缺点 1、2、3。
            3、可以继承多个构造函数属性（call 多个）。
            4、在子实例中可向父实例传参。

      缺点：1、只能继承父类构造函数的属性。
            2、无法实现构造函数的复用。（每次用每次都要重新调用）
            3、每个新实例都有父类构造函数的副本，臃肿。

    3.组合继承（组合原型链继承和借用构造函数继承）（经常用到）
    //组合原型链继承和借用构造函数继承
    function SubType(name){
      Person.call(this,name) //借用构造函数模式
    }
    SubType.prototype = new Person();//原型链继承
    var sub = new SubType('gar')
    console.log(sub.name)  //gar继承了构造函数属性
    console.log(sub.age) //10继承了父类原型的属性

    重点：结合了两种模式的优点，传参和复用

    特点：1、可以继承父类原型上的属性，可以传参，可复用。
          2、每个新实例引入的构造函数属性是私有的。
    缺点：调用了两次父类构造函数（耗内存），子类的构造函数会代替原型上的那个父类构造函数。

    4.原型式继承
    //先封装一个函数容器，用来输出对象和继承的原型
    function content(obj){
      function F(){}
      F.prototype = obj;//继承了传入的参数
      return new F();//返回函数对象
    }
    var sup = new Person();//拿到父类的实例
    var sup1 = content(sup);
    console.log(sup1.age);//10 继承了父类函数的属性

    重点：用一个函数包装一个对象，然后返回这个函数的调用，这个函数就变成了个可以随意增添属性
          的实例或对象。object.create()就是这个原理。
    特点：类似于复制一个对象，用函数来包装。
    缺点：1、所有实例都会继承原型上的属性。
          2、无法实现复用。（新实例属性都是后面添加的）


    5.寄生式继承
      function content(obj){
         function F(){}
          F.prototype = obj;//继承了传入的参数
          return new F();//返回函数对象
      }
      var sup = new Person();
      //以上是原型式继承，给原型式继承再套个壳子传递参数
      function subobject(obj){
        var sub = content(obj);
        sub.name = 'gar'
        return sub;
      }
      var sub2 = subobject(sub);
      //这个函数经过声明之后就成了可增添属性对象
      console.log(typeof subobject);//function
      console.log(typeof sup2) //object
      console.log(sup2.name) //'gar',返回了sub对象，继承了sub的属性

      重点：就是给原型式继承外面套了个壳子。

      优点：没有创建自定义类型，因为只是套了个壳子返回对象（这个），这个函数顺理成章就成了创建的新对象。

      缺点：没用到原型，无法复用。

      6.寄生组合式继承（经常使用）
      寄生：在函数内返回对象然后调用
      组合：1、函数的原型等于另一个实例。2、在函数中用 apply 或者 call 引入另一个构造函数，可传参
      //寄生
       function content(obj){
         function F(){}
          F.prototype = obj;
          return new F();
      }
      //content就是F实例的另一种表示法
      var con = content(Person.prototype)
      //con实例（F实例）的原型继承了父类函数的原型
      //以上更新式原型链继承，只不过继承了原型属性

      //组合
      function Sub(){
        Person.call(this);//这个继承了父类构造函数的属性
      }//解决了组合式两次调用构造函数属性的缺点
      //重点
      Sub.prototype = con;//继承了con实例
      con.constructor = Sub;//一定要修复实例
      var sub1 = new Sub();
      //Sub的实例就是继承了构造函数的属性，父类实例，con的函数属性
      console.log(sub1.age);//10

      重点：修复了组合继承的问题

#### 8.重排和重绘

      重绘（repaint或redraw）：当盒子的位置、大小以及其他属性，例如颜色、字体大小等都确定下来之后，
      浏览器便把这些原色都按照各自的特性绘制一遍，将内容呈现在页面上。重绘是指一个元素外观的改变所触
      发的浏览器行为，浏览器会根据元素的新属性重新绘制，使元素呈现新的外观。

      触发重绘的条件：改变元素外观属性。如：color，background-color等。

      重排（重构/回流/reflow）：当渲染树中的一部分(或全部)因为元素的规模尺寸，布局，隐藏等改变而需要
      重新构建, 这就称为回流(reflow)。每个页面至少需要一次回流，就是在页面第一次加载的时候。

      重绘和重排的关系：在回流的时候，浏览器会使渲染树中受到影响的部分失效，并重新构造这部分渲染树，完
      成回流后，浏览器会重新绘制受影响的部分到屏幕中，该过程称为重绘。

      重排必定会引发重绘，但重绘不一定会引发重排。

      触发重排的条件：任何页面布局和几何属性的改变都会触发重排，比如：
        1、页面渲染初始化；(无法避免)
    　　 2、添加或删除可见的 DOM 元素；
    　　 3、元素位置的改变，或者使用动画；
    　　 4、元素尺寸的改变——大小，外边距，边框；
    　　 5、浏览器窗口尺寸的变化（resize 事件发生时）；
    　　 6、填充内容的改变，比如文本的改变或图片大小改变而引起的计算值宽度和高度的改变；
    　　 7、读取某些元素属性：（offsetLeft/Top/Height/Width,　 clientTop/Left/Width/Height,　
    scrollTop/Left/Width/Height,　 width/height,　 getComputedStyle(),　 currentStyle(IE)　)

      重绘发生的情况：
      重绘发生在元素的可见的外观被改变，但并没有影响到布局的时候。比如，仅修改DOM元素的字体颜色
      （只有Repaint，因为不需要调整布局）

      重绘重排的代价：耗时，导致浏览器卡慢。


      优化：
      1、浏览器自己的优化：浏览器会维护1个队列，把所有会引起回流、重绘的操作放入这个队列，等队列中
      的操作到了一定的数量或者到了一定的时间间隔，浏览器就会flush队列，进行一个批处理。这样就会让多
      次的回流、重绘变成一次回流重绘。
      2、我们要注意的优化：我们要减少重绘和重排就是要减少对渲染树的操作，则我们可以合并多次的DOM和样
      式的修改。并减少对style样式的请求。
        （1）直接改变元素的 className
        （2）display：none；先设置元素为 display：none；然后进行页面布局等操作；设置完成后将元素设
        置为 display：block；这样的话就只引发两次重绘和重排；
        （3）不要经常访问浏览器的 flush 队列属性；如果一定要访问，可以利用缓存。将访问的值存储起来，
        接下来使用就不会再引发回流；
        （4）使用cloneNode(true or false) 和 replaceChild 技术，引发一次回流和重绘；
        （5）将需要多次重排的元素，position属性设为absolute或fixed，元素脱离了文档流，它的变化不会
        影响到其他元素；
        （6）如果需要创建多个DOM节点，可以使用DocumentFragment创建完后一次性的加入document；
        （7）尽量不要使用table布局。

        ？如何改变元素宽度，不影响回流和重排？？？

#### 9.CSRF?

    CSRF（Cross-site request forgery），中文名称：跨站请求伪造，
    也被称为：one click attack/session riding，缩写为：CSRF/XSRF。

    CSRF攻击原理：
    1.首先用户C浏览并登录了受信任站点A；
    2.登录信息验证通过以后，站点A会在返回给浏览器的信息中带上已登录的cookie，cookie信息会在浏览器端保存
    一定时间（根据服务端设置而定）；
    3.完成这一步以后，用户在没有登出（清除站点A的cookie）站点A的情况下，访问恶意站点B；
    4.这时恶意站点 B的某个页面向站点A发起请求，而这个请求会带上浏览器端所保存的站点A的cookie；
    5.站点A根据请求所带的cookie，判断此请求为用户C所发送的。

    CSRF可以做什么？
    攻击者盗用了你的身份，以你的名义发送恶意请求。CSRF能够做的事情包括：以你名义发送邮件，发消息，
    盗取你的账号，甚至于购买商品，虚拟货币转账......造成的问题包括：个人隐私泄露以及财产安全。

    防御CSRF攻击：
    1、尽量使用POST，限制GET
    GET接口太容易被拿来做CSRF攻击，看上面示例就知道，只要构造一个img标签，而img标签又是不能过滤的数据。
    接口最好限制为POST使用，GET则无效，降低攻击风险。
    当然POST并不是万无一失，攻击者只要构造一个form就可以，但需要在第三方页面做，这样就增加暴露的可能性。
    2、将cookie设置为HttpOnly
    CRSF攻击很大程度上是利用了浏览器的cookie，为了防止站内的XSS漏洞盗取cookie,需要在cookie中设置
    “HttpOnly”属性，这样通过程序（如JavaScript脚本、Applet等）就无法读取到cookie信息，避免了攻击
    者伪造cookie的情况出现。
    在Java的Servlet的API中设置cookie为HttpOnly的代码如下：
    response.setHeader( "Set-Cookie", "cookiename=cookievalue;HttpOnly");
    3、增加token
    CSRF攻击之所以能够成功，是因为攻击者可以伪造用户的请求，该请求中所有的用户验证信息都存在于cookie中，
    因此攻击者可以在不知道用户验证信息的情况下直接利用用户的cookie来通过安全验证。由此可知，抵御CSRF攻
    击的关键在于：在请求中放入攻击者所不能伪造的信息，并且该信总不存在于cookie之中。鉴于此，系统开发人
    员可以在HTTP请求中以参数的形式加入一个随机产生的token，并在服务端进行token校验，如果请求中没有
    token或者token内容不正确，则认为是CSRF攻击而拒绝该请求。
    假设请求通过POST方式提交，则可以在相应的表单中增加一个隐藏域：
    <input type="hidden" name="_toicen" value="tokenvalue"/>
    token的值通过服务端生成，表单提交后token的值通过POST请求与参数一同带到服务端，每次会话可以使
    用相同的token，会话过期，则token失效，攻击者因无法获取到token，也就无法伪造请求。
    在session中添加token的实现代码：

    HttpSession session = request.getSession();
    Object token = session.getAttribute("_token");
    if(token == null I I "".equals(token)) {
        session.setAttribute("_token", UUID.randomUUIDO .toString());
    }
    4、通过Referer识别
    根据HTTP协议，在HTTP头中有一个字段叫Referer，它记录了该HTTP请求的来源地址。在通常情况下，访问一个
    安全受限的页面的请求都来自于同一个网站。比如某银行的转账是通过用户访问http://www.xxx.com/transfer.do页
    面完成的，用户必须先登录www.xxx.com，然后通过单击页面上的提交按钮来触发转账事件。当用户提交请求时，
    该转账请求的Referer值就会是
    提交按钮所在页面的URL（本例为www.xxx. com/transfer.do）。如果攻击者要对银行网站实施CSRF攻击，他只
    能在其他网站构造请求，当用户通过其他网站发送请求到银行时，该请求的Referer的值是其他网站的地址，而不是
    银行转账页面的地址。因此，要防御CSRF攻击，银行网站只需要对于每一个转账请求验证其Referer值即可，如果
    是以www.xx.om域名开头的地址，则说明该请求是来自银行网站自己的请求，是合法的；如果Referer是其他网站，
    就有可能是CSRF攻击，则拒绝该请求。
    取得HTTP请求Referer：
    String referer = request.getHeader("Referer");

#### 9.css 左右自适应布局？

#### 10.vue-router 的 hash 和 history

      URL的hash
        URL的hash也就是锚点(#), 本质上是改变window.location的href属性.
        可以通过直接赋值location.hash来改变href, 但是页面不发生刷新
        在第一个#后面出现的任何字符，都会被浏览器解读为位置标识符。这意味着，这些字符都不会被发送到服务器端。

      history
        history接口是HTML5新增的, 它有五种模式改变URL而不刷新页面.
        history.pushState()
        history.replaceState()
        history.go()
        history.back() 等价于 history.go(-1)
        history.forward() 则等价于 history.go(1)

      hash模式：
        在浏览器中符号“#”，#以及#后面的字符称之为hash，用 window.location.hash 读取。
        特点：hash虽然在URL中，但不被包括在HTTP请求中；用来指导浏览器动作，对服务端安全无用，
        hash不会重加载页面。

      history模式：
        history采用HTML5的新特性；且提供了两个新方法： pushState()， replaceState()可以对浏
        览器历史记录栈进行修改，以及popState事件的监听到状态变更

      初始化 Router
        通过整体流程可以知道在路由实例化的时候会根据当前 mode 模式来选择实例化对应的History类，
        在 src/index.js 中：

        // ...
        import { HashHistory, getHash } from './history/hash'
        import { HTML5History, getLocation } from './history/html5'
        import { AbstractHistory } from './history/abstract'
        // ...
        export default class VueRouter {
        // ...
          constructor (options: RouterOptions = {}) {
        // ...
            // 默认模式是 hash
            let mode = options.mode || 'hash'
            // 如果设置的是 history 但是如果浏览器不支持的话
            // 强制退回到 hash
            this.fallback = mode === 'history' && !supportsHistory
            if (this.fallback) {
              mode = 'hash'
            }
            // 不在浏览器中 强制 abstract 模式
            if (!inBrowser) {
              mode = 'abstract'
            }
            this.mode = mode
            // 根据不同模式选择实例化对应的 History 类
            switch (mode) {
              case 'history':
                this.history = new HTML5History(this, options.base)
                break
              case 'hash':
                // 细节 传入了 fallback
                this.history = new HashHistory(this, options.base, this.fallback)
                break
              case 'abstract':
                this.history = new AbstractHistory(this)
                break
              default:
                assert(false, `invalid mode: ${mode}`)
            }
          }
        // ...

        vue-router 提供了三种模式：hash（默认）、history 以及 abstract 模式

        HashHistory
          首先就看默认的 hash 模式，也应该是用的最多的模式，对应的源码在 src/history/hash.js 中：

          // ...
          import { History } from './base'
          import { getLocation } from './html5'
          import { cleanPath } from '../util/path'

          // 继承 History 基类
          export class HashHistory extends History {
            constructor (router: VueRouter, base: ?string, fallback: boolean) {
              // 调用基类构造器
              super(router, base)

              // 如果说是从 history 模式降级来的
              // 需要做降级检查
              if (fallback && this.checkFallback()) {
                // 如果降级 且 做了降级处理 则什么也不需要做
                return
              }
              // 保证 hash 是以 / 开头
              ensureSlash()
            }

            checkFallback () {
              // 得到除去 base 的真正的 location 值
              const location = getLocation(this.base)
              if (!/^\/#/.test(location)) {
                // 如果说此时的地址不是以 /# 开头的
                // 需要做一次降级处理 降级为 hash 模式下应有的 /# 开头
                window.location.replace(
                  cleanPath(this.base + '/#' + location)
                )
                return true
              }
            }
          // ...
          }

          // 保证 hash 以 / 开头
          function ensureSlash (): boolean {
            // 得到 hash 值
            const path = getHash()
            // 如果说是以 / 开头的 直接返回即可
            if (path.charAt(0) === '/') {
              return true
            }
            // 不是的话 需要手工保证一次 替换 hash 值
            replaceHash('/' + path)
            return false
          }

          export function getHash (): string {
            // 因为兼容性问题 这里没有直接使用 window.location.hash
            // 因为 Firefox decode hash 值
            const href = window.location.href
            const index = href.indexOf('#')
            // 如果此时没有 # 则返回 ''
            // 否则 取得 # 后的所有内容
            return index === -1 ? '' : href.slice(index + 1)
          }


          可以看到在实例化过程中主要做两件事情：针对于不支持 history api 的降级处理，
          以及保证默认进入的时候对应的 hash 值是以 / 开头的，如果不是则替换。值得注意
          的是这里并没有监听 hashchange 事件来响应对应的逻辑，这部分逻辑在上篇的
           router.init 中包含的，主要是为了解决 vuejs/vue-router#725，在对应的回调中
           则调用了 onHashChange 方法

        友善高级的 HTML5History
          HTML5History 则是利用 history.pushState/repaceState API 来完成 URL 跳转而无须重新
          加载页面，页面地址和正常地址无异；源码在 src/history/html5.js 中：

          // ...
          import { cleanPath } from '../util/path'
          import { History } from './base'
          // 记录滚动位置工具函数
          import {
            saveScrollPosition,
            getScrollPosition,
            isValidPosition,
            normalizePosition,
            getElementPosition
          } from '../util/scroll-position'

          // 生成唯一 key 作为位置相关缓存 key
          const genKey = () => String(Date.now())
          let _key: string = genKey()

          export class HTML5History extends History {
            constructor (router: VueRouter, base: ?string) {
              // 基类构造函数
              super(router, base)

              // 定义滚动行为 option
              const expectScroll = router.options.scrollBehavior
              // 监听 popstate 事件 也就是
              // 浏览器历史记录发生改变的时候（点击浏览器前进后退 或者调用 history api ）
              window.addEventListener('popstate', e => {
          // ...
              })

              if (expectScroll) {
                // 需要记录滚动行为 监听滚动事件 记录位置
                window.addEventListener('scroll', () => {
                  saveScrollPosition(_key)
                })
              }
            }
          // ...
          }
          // ...

          可以看到在这种模式下，初始化作的工作相比 hash 模式少了很多，只是调用基类构造函数以及
          初始化监听事件，不需要再做额外的工作。

          AbstractHistory
          理论上来说这种模式是用于 Node.js 环境的，一般场景也就是在做测试的时候。但是在实际项目中
          其实还可以使用的，利用这种特性还是可以很方便的做很多事情的。由于它和浏览器无关，所以代码
          上来说也是最简单的，在 src/history/abstract.js 中：

          // ...
          import { History } from './base'

          export class AbstractHistory extends History {
            index: number;
            stack: Array<Route>;

            constructor (router: VueRouter) {
              super(router)
              // 初始化模拟记录栈
              this.stack = []
              // 当前活动的栈的位置
              this.index = -1
            }
          // ...
          }
          可以看出在抽象模式下，所做的仅仅是用一个数组当做栈来模拟浏览器历史记录，拿一个变量来标示当
          前处于哪个位置。

          三种模式的初始化的部分已经完成了，但是这只是刚刚开始，继续往后看。

#### 11.实现父子组件的通信？

      props/emit  $attrs / $listeners id  $parent/$children vuex

#### 12.vue mixins

    混入（合并组件）
    this调用data methods等
    重名 就近原则 组件内优先
