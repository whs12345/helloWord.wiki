###### 一、数组的创建

      1.使用数字字面量表示法
        var arr1=[] //创建一个空数组
        var arr2=[1] //创建一个包含1项数据为1的数组
        var arr3=['a','b','c'] //创建一个包含3个字符串的数组

      2.使用Array构造函数
        无参构造
        var arr4=new Array() //创建一个空数组

        带参构造
        如果只传一个参数，则表示创建一个初始长度为指定数值的空数组
        var arr5=new Array(10) //创建一个长度为10的空数组

        如果传入一个非数值的参数或者参数个数大于1，则表示创建一个包含指定元素的数组
        var arr6 = new Array('a','b','c') //创建一个3项的数组
        var arr7 = new Array( 23 ) //['23']

      3.Array.of方法创建数组（es6新增）

        ES6为数组新增创建方法的目的之一，是帮助开发者在使用Array构造器时避开js语言的一个怪异点。
        Array.of()方法总会创建一个包含所有传入参数的数组，而不管参数的数量和类型。

        let arr = Array.of(1,2);
        console.log(arr.length) //2

        let arr1 = Array.of(3);
        console.log(arr1.length);//1
        console.log(arr1[0]);//3

        let arr2 = Array.of( 2 );
        console.log(arr2.length);//1
        console.log(arr2[0]);// 2

      4.Array.from方法创建数组（es6新增）
        在js中将非数组对象转换为真正的数组非常麻烦的。在ES6中，将可迭代对象或者类数组对象作为第一个参数传入，
        Array.from()就能返回一个数组。
        function arga(...args) {  //...args剩余参数数组,由传递给函数的实际参数提供
            let arg = Array.from(args);
            console.log(arg);
        }

        arga( arr1 , 26,  from ); // [ arr1 ,26, from ]

        映射转换

        如果你想实行进一步的数组转换，你可以向 Array.from()方法传递一个映射用的函数作为第二个参数。此函数
        会将数组对象的每一个值转换为目标形式，并将其存储在目标数组的对应位置上。
        function arga(...args) {
            return Array.from(args, value => value + 1);
        }

        let arr = arga( arr , 26,  pop );
        console.log(arr);//[ arr1 ,27, pop1 ]

        如果映射函数需要在对象上工作，你可以手动传递第三个参数给 Array.from()方法，从而指定映射函数内部的 this 值
        const helper = {
          diff: 1,
          add(value) {
            return value + this.diff;
          }
        }

        function translate() {
        //arguments 是一个对应于传递给函数的参数的类数组对象
          return Array.from(arguments, helper.add, helper);
        }

        let arr = translate( liu , 26,  man );
        console.log(arr); // ["liu1", 27, "man1"]
