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
