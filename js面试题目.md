##### 1. .VS=操作符优先级

    let a = {n:1};
    let b=a;
    a.x = a = {n:2};

    console.log(a.x);
    console.log(b.x);

    输出结果：
            undefined
            {n:2}

    解析：由于点的优先级高于=，故先执行a.x，再执行 =

![jsl01](images/jsl01.png)

##### 2.作用域相关

    let a=0,b=0;
    function A(a){
      A = function(b){
        console.log(a + b++)
      }
      console.log(a ++ )
    }
    A(1)
    A(2)

    输出答案：1 4
    解析：A(1)执行后a=2，A(2)执行的参数b的方法

![jsl02](images/jsl02.png)

##### 3.类数组的 length

    var obj={
      "2":3,
      "3":4,
      "length":2,
      "splice":Array.prototype.splice,
      "push":Array.prototype.push
    }
    obj.push(1)
    obj.push(2)
    console.log(obj)

    答案：Object(4) [empty × 2, 1, 2, splice: ƒ, push: ƒ]
    解析:obj的length为2，第一次push，obj对象的push方法设置obj[2]=1,obj.length++;第二次push,obj对象的push方法设置obj[3]=2,obj.length++;使用console.log()方法输出的时候，因为obj上有length属性和splice方法，故将其作为数组输出打印,打印时因为数组未设置下标为 0 和 1 的值，故打印的结果就是 empty，主动获取 obj[0] = undefined。

![jsl03](images/jsl03.png)
