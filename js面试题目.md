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
