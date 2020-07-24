##### 1.require.context()

1.场景：如页面需要导入多个组件，原始写法：

    import titleCom from '@/components/basic/titleCom'
    import bannerCom from '@/components/basic/bannerCom'
    import cellCom from '@/components/basic/cellCom'
    components:{titleCom,bannerCom,cellCom}

2.这样就写了大量重复代码，利用 require.context 可以写成这样

    const path = require('path')
    const files = require.context('@/components/basic',false,/\.vue$/)
    const modules = {}
    files.keys().forEach(key=>{
      const name = path.basename(key,'.vue')
      modules[name]=files(key).default || files(key)
    })
    components:modules

3.API 方法

    实际上是webpack的方法，vue工程一般基于webpack,所以可以使用
    require.context(directory,useSubdirectories,regExp)
    接受三个参数：
    directory:说明需要检索的目录
    useSubdirectories:是否检索子目录
    regExp:匹配文件的正则表达式，一般是文件名

##### 2.watch

###### 2.1 常用用法

1.场景：表格初始进来需要调查查询接口 initGetList(),然后 input 改变会重新查询

    created(){
      this.initGetList();
    },
    watch:{
      inpVal(){
        this.initGetList();
      }
    }

###### 2.2 立即执行

2.可以直接利用 watch 的 immediate 和 handler 属性简写

    watch:{
      inpVal:{
        handler:'getList',
        immediate:true
      }
    }

###### 2.3 深度监听

3.watch 的 deep 属性，深度监听，也就是监听复杂数据类型

    watch:{
      inpValObj:{
        handler(newVal,oldVal){
          console.log(newVal)
          console.log(oldVal)
        },
        deep:true
      }
    }

此时发现 oldVal 和 newVal 值一样; 因为它们索引同一个对象/数组,Vue 不会保留修改之前值的副本; 所以深度监听虽然可以监听到对象的变化,但是无法监听到具体对象里面那个属性的变化

##### 3. 14 种组件通讯

###### 3.1 props

这个应该是非常属性，就是父传子的属性；props 值可以是一个数组或者对象；

    // 数组:不建议使用
    props:[]
    // 对象
    props:{
      inpVal:{
        type:Number, //传入值限定类型
        // type 值可为String,Number,Boolean,Array,Object,Date,Function,Symbol
        // type 还可以是一个自定义的构造函数，并且通过 instanceof 来进行检查确认
        required: true, //是否必传
        default:200,  //默认值,对象或数组默认值必须从一个工厂函数获取如 default:()=>[]
        validator:(value) {
          // 这个值必须匹配下列字符串中的一个
          return ['success', 'warning', 'danger'].indexOf(value) !== -1
        }
      }
    }

###### 3.2 \$emit

这个也应该非常常见，子组件触发父组件给自己绑定的事件，其实就是子传父的方法

    //父组件
    <parent @title="title">
    //子组件
    this.$emit('title',arg)

###### 3.3 vuex

1.这个也是很常用的，vuex 是一个状态管理器 2.是一个独立的插件，适合数据共享多的项目里面，因为如果只是简单的通讯，使用起来比较重 3.API

    state：定义存贮数据的仓库，可通过this.$store.state或mapState访问
    getter:获取store值，可认为是store的计算属性，可通过this.$store.getter或mapGetters访问
    mutation:同步改变store值，为什么会设计成同步，因为mutation是直接改变store值，vue对操作进行了记录，如果是异步无法追踪改变，可通过mapMutations调用
    action:异步调用函数执行mutation，进而改变store值，可通过this.$dispatch或mapActions访问
    modules:模块，如果状态过度，可以拆分成模块，最后在入口用过...结构引入

###### 3.4 attrs 和 listeners

2.4.0 新增 这两个是不常用属性，但是高级用法很常见；

1.attrs 场景：如果父传子有很多值，那么在子组件需要定义多个 props 解决：attrs 获取子传父中未在 props 定义的值

    //父组件
    <parent title="这是标题" width="80" height="80" imgUrl="imgurl"/>

    //子组件
    mounted(){
      console.log(this.$attrs)
      //{title:'这是标题',width:"80",height:"80",imgUrl:"imgurl"}
    }

相对应的如果子组件定义了 props,打印的值就是剔除定义的属性

    props:{
      width:{
        type:String,
        default:''
      }
    },
    mounted(){
      console.log(this.$attrs)
      //{title:'这是标题',height:"80",imgUrl:"imgurl"}
    }

2.listeners 场景：子组件需要调用父组件的方法解决：父组件的方法可以通过 v-on="listeners"传入内部组件————在创建更高层次的组件是非常有用

    //父组件
    <parent @change="change" />

    //子组件
    mounted(){
      console.log(this.$listeners)
      //即可拿到change
    }

如果是孙组件要访问父组件的属性和调用方法，直接一级一级传下去就可以。

3.inheritAttrs

    //父组件
    <parent title="这是标题" width="80" height="80" imgUrl="imgUrl"/>

    //子组件
    mounted(){
      console.log(this.$attrs)
      //{title:'这是标题',width:"80",height:"80",imgUrl:"imgurl"}
    }

    inheritAttrs默认值为true，true的意思是将父组件中除了props外的属性添加到子组件的根节点上(说明，即使设置为true，子组件仍然可以通过$attr获取到props意外的属性)

    将inheritAttrs:false后,属性就不会显示在根节点上了

###### 3.5 provide 和 inject

2.2.0 新增 描述：provide 和 inject 主要为高阶插件/组件库提供用例。并不推荐直接用于应用程序代码中；并且对这选项需要一起使用；以允许一个祖先组件向其所有子孙后代注入一个依赖，不论组件层次有多深，并在记上下游关系成立的时间里始终生效。

    //父组件
    provide:{
      //provide 是一个对象，提供一个属性或方法
      foo:'这个foo',
      fooMethod:()=>{
        console.log('父组件fooMethod被调用')
      }
    }

    //子或者孙子组件
    inject:['foo','fooMethod'],//数组或者对象，注入到子组件
    mounted(){
      this.fooMethod();
      console.log(this.foo)
    }
    //父组件下面所有的子组件都可以利用inject

provide 和 inject 绑定并不是可响应的。这是官方刻意为之的。然而，如果你传入了一个可监听的对象，那么其对象的属性还是可响应的，对象是因为是引用类型

    //父组件
    provide:{
      foo:'这是foo'
    },
    mounted(){
      this.foo='这是新的foo'
    }

    //子或者孙组件
    inject:['foo'],
    mounted(){
      console.log(this.foo)
      //子组件打印的还是'这是foo'
    }

provide 和 inject 响应方法

    //父组件
    provide(){
      return {
        staticValue:this.staticValue,//直接返回值，不可响应
        staticObject:this.staticObject,//返回一个对象，可响应
        getReactiveValue:()=>this.staticValue //返回一个对象的函数，可响应
      }
    }

    //子组件
    inject:['staticValue','getReactValue','staticObject'],
    computed:{
      reactiveValue(){
        return this.getReactiveValue();//返回注入的对象函数，通过计算属性来监听值得变化
      }
    }

所以 provide 返回一个对象或者函数是可以响应的，因为对象和函数是引用类型，实际上改变也不是 vue 做的，而是 Js 的引用类型特性

###### 3.6 parent 和 children

parent：父实例 children：子实例

    //父组件
    mounted(){
      console.log(this.$children)
      //可以拿到一级子组件的属性和方法
      //所以就可以直接改变data,或者调用methods方法
    }

    //子组件
    mounted(){
      console.log(this.$parent)
      //可以拿到parent的属性和方法
    }

children 和 parent 并不保证顺序，也不是响应式的 只能拿到一级父组件和子组件

###### 3.7 \$refs

    //父组件
    <parent ref="home"/>

    mounted(){
      console.log(this.$refs.home)
      //即可拿到子组件的实例，就可以直接操作data和methods
    }

###### 3.8 \$root

    //父组件
    mounted(){
      console.log(this.$root) //获取根实例，最后所有组件都是挂载到根实例上
      console.log(this.$root.$children[0]) //获取根实例的一级子组件
      console.log(this.$root.$children[0].$children[0]) //获取根实例的二级子组件
    }

###### 3.9 .sync

在 vue@1.x 的时候曾作为双向绑定功能存在，即子组件可以修改父组件中的值; 在 vue@2.0 的由于违背单项数据流的设计被干掉了; 在 vue@2.3.0+ 以上版本又重新引入了这个 .sync 修饰符;

    //父组件
    <parent :title.sync="title"/>
    //编译时会被扩展为
    <parent :title="title" @undate:title="val=>title=val"/>

    //子组件
    //所以子组件可以通过$emit触发undate方法改变
    mounted(){
      this.$emit("undate:title","这是新的title");
    }

###### 3.10 v-solt

2.6.0 新增 1.slot,slot-cope,scope 在 2.6.0 中都被废弃，但未被移除 2.作用就是将父组件的 template 传入子组件 3.插槽分类：

A.匿名插槽（也叫默认插槽）：没有命名，有且只有一个；

    //父组件
    <todo-list>
      <template v-slot:default>
        任意内容
        <p>我是匿名插槽</p>
      </template>
    </todo-list>

    //子组件
    <slot>我是默认值</slot>
    //v-slot:default写上感觉和具名写法比较统一，容易理解，也可以不用写

B.具名插槽：相对匿名插槽组件 slot 标签带 name 命名的；

    //父组件
    <todo-list>
      <templat v-slot:todo>
        任意内容
        <p>我是匿名插槽</p>
      </template>
    </todo-list>

    //子组件
    <slot name="todo">我是默认值</slot>

C.作用域插槽：子组件内数据可以被父页面拿到（解决了数据只能从父页面传递给子组件）

    //父组件
    <todo-list>
      <template v-slot:todo="slotProps">
        {{slotProps.user.firstName}}
      </template>
    </todo-list>
    //slotProps可以随意命名
    //slotProps接取的是子组件标签slot上属性数据的集合所有v-bind:user="user"

    //子组件
    <slot name="todo" :user="user" :test="test">
      {{user.lastName}}
    </slot>
    data(){
      return{
        user:{
          lastName:'Zhang',
          firstName:'yue'
        },
        test:[1,2,3,4]
      }
    },
    //{{user.lastName}}是默认数据 v-slot:todo当父页面没有（="slotProps")

###### 3.11 EventBus

1.就是声明一个全局 Vue 实例变量 EventsBus,把所有的通信数据，事件监听都存储到这个变量上；

2.类似于 Vuex。但这种方式只适用于极小的项目

3.原理就是利用 on 和 emit 并实例化一个全局 vue 实现数据共享

    //在main.js
    Vue.prototype.$eventBus = new Vue();

    //传值组件
    this.$eventBus.$emit('eventTarget','这是eventTarget传过来的值')

    //接收组件
    this.$eventBus.$on('eventTarget',v=>{
      console.log('eventTarget',v);//这是eventTarget传过来的值
    })

4.可以实现平级，嵌套组件传值，但是对应的事件名 eventTarget 必须是全局唯一的

###### 3.12 broadcast 和 dispatch

vue 1.x 有这两个方法，事件广播和派发，但是 vue 2.x 删除了 下面是对这两个方法进行的封装

    function broadcast(componentName,eventName,params){
      this.$children.forEach(child=>{
        var name = child.$options.componentName;

        if(name == componentName){
          child.$emit.apply(child,[eventName].concat(params));
        }else{
          broadcast.apply(child,[componentName,event].concat(params));
        }
      });
    }
    export default{
      methods:{
        dispatch(componentName,eventName,params){
          var parent = this.$parent;
          var name = parent.$options.componentName;
          while(parent&&(!name || name !== componentName)){
            parent = parent.$parent;

            if(parent){
              parent.$emit.apply(parent,[eventName].concat(parmas));
            }
          },
          broadcast(componentName,eventName,params){
            broadcast.call(this,componentName,eventName,params);
          }
        }
      }
    }

###### 3.13 路由传参

1.方案一

    //路由定义
    {
      path:'/describe/:id',
      name:'Describe',
      component:Describe
    }
    //页面传参
    this.$router.push({
      path:`/describe/${id}`,
    })
    //页面获取
    this.$route.parmas.id

2.方案二

    //路由定义
    {
      path:'/describe',
      name:'Describe,
      component:Describe
    }
    //页面传参
    this.$router.push({
      name:'Describe',
      params:{
        id:id
      }
    })
    //页面获取
    this.$route.params.id

3.方案三

    //路由定义
    {
      path:'/describe',
      name:'Describe,
      component:Describe
    }
    //页面传参
    this.$router.push({
      path:'/describe',
      query:{
        id:id
      }
    })
    //页面获取
    this.$route.query.id

4.三种方案对比：方案二参数不会拼接在路由后面，页面刷新参数会丢失，方案一和方案三参数会拼接在后面，丑，且暴露了信息

###### 3.14 Vue.observable

2.6.0 新增 用法:让一个对象可响应。Vue 内部会用它来处理 data 函数返回的对象;返回的对象可以直接用于渲染函数和计算属性内，并且会在发生改变时触发相应的更新;也可以作为最小化的跨组件状态存储器，用于简单的场景。通讯原理实质上是利用 Vue.observable 实现一个简易的 vuex

    //文件路径 -/store/store.js
    import Vue from 'vue'

    export const store = Vue.observable({count:0})
    export const mutations={
      setCount(count){
        store.count = count
      }
    }

    //使用
    <template>
      <div>
        <label for="bookNm">数量</label>
        <button @click="setCount(count+1)">+</button>
        <span>{{count}}</span>
        <button @click="setCount(count-1)">-</button>
      </div>
    </template>

    <script>
    import {store,mutations} from '../store/store' //Vue2.6新增API Observable

    export default{
      name:'Add',
      computed:{
        count(){
          return store.count
        }
      },
      methods:{
        setCount:mutations.setCount
      }
    }
    </script>

##### 4.render

1.场景：有些代码在 template 里面写会重复很多，所以这个时候 render 函数就有作用啦

    //根据props生产标签
    //初级
    <template>
      <div>
        <div v-if="level === 1"> <slot></slot> </div>
        <p v-else-if="level === 2"> <slot></slot> </p>
        <h1 v-else-if="level === 3"> <slot></slot> </h1>
        <h2 v-else-if="level === 4"> <slot></slot> </h2>
        <strong v-else-if="level === 5"> <slot></slot> </stong>
        <textarea v-else-if="level === 6"> <slot></slot> </textarea>
      </div>
    </template>

    //优化版，利用render函数减小代码重复率
    <template>
      <div>
        <child :level="level">Hello world</child>
      </div>
    </template>

    <script type='text/javascript'>
      import Vue from 'vue'
      Vue.component('child',{
        render(h){
          const tag = ['div','p','strong','h1','h2','textarea'][this.level-1]
        },
        porps:{
          level:{
            type:Number,
            required:true
          }
        }
      })
      export default{
        name:'hehe',
        data(){
          return {
            level:3
          }
        }
      }
    </script>

2.render 和 template 的对比 前者适合复杂逻辑，后者适合逻辑简单；后者属于声明是渲染，前者属于自定 Render 函数；前者的性能比较高，后者性能较低。

##### 5.异步组件

场景：项目过大就会导致加载缓慢，所以异步组件实现按需加载就是必须要做的事

1.异步注册组件的 3 种方法

    //工厂函数执行resolve回调
    Vue.component('aysnc-webpack-example',function(resolve){
      //这个特殊的`require`语法会告诉webpack
      //自动将你的构建代码切割成多个包，这些包
      //会通过Ajax请求加载
      require(['./my-async-component'],resolve)
    })

    //工厂函数返回Promise
    Vue.component(
      'async-webpack-example',
      //这个`import`函数会返回一个`Promise`对象。
      ()=>import('./my-async-component')
    )

    //工厂函数返回一个配置化组件对象
    const AsyncComponent = () =>({
      //需要加载的组件（应该是一个`Promise`对象）
      component:import('./MyComponent.vue'),
      //异步组件加载时使用的组件
      loading:LoadingComponent,
      //加载失败时使用的组件
      error:ErrorComponent,
      //展示加载时组件的延时时间。默认值是200（毫秒）
      delay:200,
      //如果提供了超时时间且组件加载也超时了，
      //则使用加载失败时使用的组件。默认值是：`Infinity`
      timeout:3000
    })

异步组件的渲染本质上其实就是执行 2 次或者 2 次以上的渲染, 先把当前组件渲染为注释节点, 当组件加载成功后, 通过 forceRender 执行重新渲染。或者是渲染为注释节点, 然后再渲染为 loading 节点, 在渲染为请求完成的组件

2.路由的按需加载

    webpack < 2.4时
    {
      path:'/',
      name:'home',
      components:resolve=>require(['@/components/home'],resolve)
    }

    webpack > 2.4时
    {
      path:'/',
      name:'home',
      components:()=>import('@/components/home')
    }

    import()方法由es6提出，import()方法是动态加载，返回一个Promise对象，then方法的参数是加载到的模块。类似于Node.js的require方法，主要import()方法是异步加载的。

##### 6.动态组件

场景：做一个 tab 切换时就会涉及到组件动态加载

    <component v-bind:is="currentTabComponent"></component>

但是这样每次组件都会重新加载，会消耗大量性能，所以 keep-alive 就起到了作用

    <keep-alive>
      <component v-bind:is="currentTabComponent"></component>
    </keep-alive>

这样切换效果没有动画效果，这个也不着急，可以利用内置的

    <transition>
      <keep-alive>
        <component v-bind:is="currentTabComponent"></component>
      </keep-alive>
    </transition>

##### 7.递归组件

场景：如果开发一个 tree 组件，里面层级是根据后台数据决定的，这个时候就需要用到动态组件

    //递归组件：组件在它的模板内可以递归的调用自己，只要给组件设置那么组件就可以了
    //设置那么House在组件模板内就可以递归使用了，不过需要注意的是，
    //必须给一个条件来限制数量，否则会抛出错误：max stack size exceeded
    //组件递归用来开发一些具体又未知层级关系的独立组件。比如：
    //联级选择器和树形控件

    <template>
      <div v-for="(item,index) in treeArr">
        子组件，当前层级值：{{index}}<br/>
        <!--递归调用自身，后台判断是否存在改值-->
        <tree :item="item.arr" v-if="item.flag"></tree>
      </div>
    </template>
    <script>
      export default{
        //必须定义name,组件内部才能递归调用
        name:'tree',
        data(){
          return {}
        },
        //接收外部传入的值
        props:{
          item:{
            type:Array,
            default:()=>[]
          }
        }
      }
    </script>

递归组件必须设置 name 和结束的阀值

##### 8.函数式组件

定义：无状态，无法实例化，内部没有任何生命周期处理方法

规则：在 2.3.0 之前的版本中，如果一个函数式组件想要接收 prop，则 props 选项是必须的。

在 2.3.0 或以上的版本中，你可以省略 props 选项，所有组件上的特性都会被自动隐式解析为 prop

在 2.5.0 及以上版本中，如果你使用了单文件组件(就是普通的.vue 文件),可以直接在 template 上声明 functional 组件需要的一切都是通过 context 参数传递

context 属性有:
1.props：提供所有 prop 的对象

2.children: VNode 子节点的数组

3.slots: 一个函数，返回了包含所有插槽的对象

4.scopedSlots: (2.6.0+) 一个暴露传入的作用域插槽的对象。也以函数形式暴露普通插槽。

5.data：传递给组件的整个数据对象，作为 createElement 的第二个参数传入组件

6.parent：对父组件的引用

7.listeners: (2.3.0+) 一个包含了所有父组件为当前组件注册的事件监听器的对象。这是 data.on 的一个别名。

8.injections: (2.3.0+) 如果使用了 inject 选项，则该对象包含了应当被注入的属性

    <template>
      <div v-for="(item,index) in props.arr">{{item}}</div>
    </template>

##### 9.components 和 Vue.component

components:局部注册组件

    export default{
      components:{home}
    }

Vue.component:全局注册组件

    Vue.component('home',home)

##### 10.Vue.extend

场景：vue 组件中有写需要将一些元素挂载到元素上，这个时候 extend 就起到作用了 是构造一个组件的语法器 写法：

    //创建构造器
    var Profile = Vue.extend({
      template:'<p>{{extendData}}<br/>实例传入的数据为：{{propsExtend}}<p>',
      //template对应的标签最外层必须只有一个标签
      data:function(){
        return {
          extendData:'这是extend扩展的数据',
        }
      },
      props:['propsExtend']
    })

    //创建的构造器可以挂载到元素上，也可以通过components或Vue.component()注册使用
    //挂载到一个元素上。可以通过propsData传参.
    new Profile({propsData:{propsExtend:'我是实例传入的数据'}}).$mount('#app-extend')

    //通过components或Vue.component()注册
    Vue.component('Profile',Profile)

##### 11.mixins

场景:有些组件有些重复的 js 逻辑,如校验手机验证码,解析时间等,mixins 就可以实现这种混入

mixins 值是一个数组

    const mixin ={
      created(){
        this.dealTime()
      },
      methods:{
        dealTime(){
          console.log('这是 mixin 的 dealTime 里面的方法')
        }
      }
    }

    export default{
      mixins:[mixin]
    }

##### 12.extends

extends 用法和 mixins 很相似,只不过接收的参数是简单的选项对象或构造函数,所以 extends 只能单次扩展一个组件

    const extend = {
      created(){
        this.dealTime()
      },
      methods:{
        dealTime(){
          console.log('这是 mixin 的 dealTime 里面的方法')
        }
      }
    }

    export default{
      extends:extend
    }

##### 13.Vue.use()

场景:我们使用 element 时会先 import,再 Vue.use()一下,实际上就是注册组件,触发 install 方法;这个组件调用会经常使用到;会自动组织多次注册相同的插件.

##### 14.install

场景:在 Vue.use()说到,执行该方法会触发 install 是开发 vue 插件,这个方法的第一个参数是 Vue 构造器,第二个参数是一个可选的选项对象(可选)

    var MyPlugin = {};
      MyPlugin.install = function(Vue,options){
        //2.添加全局资源,第二个参数传一个值,默认是undate对应的值
        Vue.directive('click',{
          bind(el,binding,vnode,oldVnode){
            //做绑定的准备工作,添加时间监听
            console.log('指令my-directive的bind执行啦');
          },
          inserted:function(el){
            //获取绑定的元素
            console.log('指令my-directive的inserted执行啦');
          },
          update:function(){
            //根据获得的最新值执行对应的更新
            //对于初始值也会调用一次
            console.log('指令my-directive的update执行啦');
          },
          componentUpdated:function(){
            console.log('指令my-directive的componentUpdated执行啦');
          },
          unbind:function(){
            //做清理操作
            //比如移除bind时绑定的事件监听器
            console.log('指令my-directive的unbind执行啦');
          }
        })

        //3.注入组件
        Vue.mixin({
          created:function(){
            console.log('注入组件的created被调用啦');
            console.log('options的值为',options)
          }
        })

        //4.添加实例方法
        Vue.prototype.$myMethod = function(methodOptions){
          console.log('实例方法myMethod被调用啦');
        }
      }

      //调用MyPlugin
      Vue.use(MyPlugin,{someOption:true})

      //3.挂载
      new Vue({
        el:'#app'
      });

更多请戳 vue 中 extend，mixins，extends，components,install 的几个操作

##### 15.Vue.nextTick

2.1.0 新增 场景:页面加载时需要让文本框获取焦点 用法:在下次 DOM 更新循环结束之后执行延迟回调.在修改数据之后立即使用这个方法,获取更新后的 DOM

    mounted(){//因为mounted阶段dom并未渲染完毕,所以需要$nextTick
      this.$nextTick(()=>{
        this.$refs.inputs.focus()//通过$refs获取dom并绑定focus方法
      })
    }
