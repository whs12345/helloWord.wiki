## 1.判断对象的数据类型

    const isType = type=> target=> `[object ${type}]` === Object.prototype.toString.call(target)

    const isArray = isType('Array')

    console.log(isArray([]))

使用 Object.prototype.toString 配合闭包，通过传入不同的判断类型来返回不同的判断函数，一行代码，简洁优雅灵活（注意传入 type 参数时首字母大写）

不推荐将这个函数用来检测可能会产生包装类型的基本数据类型上,因为 call 会将\*\*\*个参数进行装箱操作

## 2.ES5 实现数组 map 方法

    const selfMap = function(fn,context){

          let arr = Array.prototype.slice.call(this)

          let mappedArr = []

          for(let i=0;i < arr.length;i++){

                if(!arr.hasOwnProperty(i)) continue

                mappedArr.push(fn.call(context,arr[i],i,this))

          }

          return mappedArr

    }

值得一提的是，map 的第二个参数为**_个参数回调中的 this 指向，如果_**个参数为箭头函数，那设置第二个 this 会因为箭头函数的词法绑定而失效

另外就是对稀疏数组的处理，通过 hasOwnProperty 来判断当前下标的元素是否存在与数组中

## 3.使用 reduce 实现数组 map 方法

    const selfMap2 = function (fn,context){

      let arr = Array.prototype.slice.call(this)

      return arr.reduce((pre,cur,index) =>{

          return [...pre,fn.call(context,cur,index,this)]

      },[])

    }

## 4.ES5 实现数组 filter 方法

    const selfFilter = function(fn,context){

        let arr = Array.prototype.slice.call(this)

        let filteredArr=[]

        for(let i=0;i < arr.length;i++){

            if(!arr.hasOwnProperty(i)) continue

            fn.call(context,arr[i],i,this) && filteredArr.push(arr[i])

        }

        return filteredArr

    }

## 5.使用 reduce 实现数组 filter 方法

    const selfFilter2 = function(fn,context){

      return this.reduce((pre,cur,index)=>{

          return fn.call(context,cur,index,this)?[...pre,cur]:[...pre]

      },[])

    }

## 6.ES5 实现数组的 some 方法

    const selfSome = function(fn,context){

      let arr = Array.prototype.slice.call(this)

      if(!arr.length) return false

      let flag = false

      for(let i=0;i < arr.length;i++){

        if(!arr.hasOwnProperty(i)) continue

        let res = fn.call(context,arr[i],i,arr)

        if(res){

          flag = true

          break

        }

      }

      return

    }

执行 some 方法的数组如果是一个空数组，最终始终会返回 false，而另一个数组的 every 方法中数组如果是一个空数组，会始终返回 true

## 7.ES5 实现数组的 reduce 方法

    const selfReduce = function(fn,initialValue){

      let arr = Array.prototype.slice.call(this)

      if(initialValue) arr.unshift(initialValue)

      let res = arr[0];

      for(let i=0;i < arr.length;i++){

        if(!arr.hasOwnProperty(i+1)) contine

        res = fn.call(

          null,

          res,

          arr[i+1],

          initalValue === undefined ? i+1 :1,

          arr

        )

      }

      return res

    }

当初始值不存在时，下标从 1 开始计算，当初始值存在时，下标从 0 开始计算
