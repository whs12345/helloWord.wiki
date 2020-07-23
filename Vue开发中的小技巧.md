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
