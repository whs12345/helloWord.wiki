# vue-cli2、vue-cli3配置babel 兼容低版本安卓5.0（修复低版本机型--app或者浏览器加载h5页面白屏问题--）

## 配置babel
Babel 是一个工具链，主要用于将 ECMAScript 2015+ 版本的代码转换为向后兼容的 JavaScript 语法，以便能够运行在当前和旧版本的浏览器或其他环境中。

下面列出的是 Babel 能为你做的事情：1.语法转换2.通过 Polyfill 方式在目标环境中添加缺失的特性 (通过 @babel/polyfill 模块)3.源码转换 (codemods)

解决兼容性问题的关键就是，低版本浏览器不兼容ES6语法，需要将代码中的ES6语法要通过插件的方式进行转换。此问题是由于babel会忽略node_modules，导致依赖包中的ES6语法无法被转换


### 第一步：
npm安装以下babel相关的插件

### package.json（加粗必要的）

"devDependencies": {

   ###  "@babel/core": "^7.10.4",

###     "@babel/plugin-transform-runtime": "^7.10.4",

###     "@babel/polyfill": "^7.10.4",

###     "@babel/preset-env": "^7.10.4",

    "@vue/cli-plugin-babel": "~4.2.0",

    "@vue/cli-plugin-router": "~4.2.0",

    "@vue/cli-plugin-vuex": "~4.2.0",

    "@vue/cli-service": "~4.2.0",

    "babel-plugin-import": "^1.13.0",

###     "babel-plugin-transform-remove-console": "^6.9.4",

###     "babel-preset-es2015": "^6.24.1",

###     "es6-promise": "^4.2.8",

    "less": "^3.0.4",

    "less-loader": "^5.0.0",

    "mockjs": "^1.1.0",

    "postcss-aspect-ratio-mini": "^1.0.1",

    "postcss-px-to-viewport": "^1.1.1",

    "postcss-write-svg": "^3.0.1",

    "vue-template-compiler": "^2.6.11",

    "webpack-spritesmith": "^1.1.0"

  }

### main.js

import '@babel/polyfill'

import Es6Promise from 'es6-promise'

require('es6-promise').polyfill()

Es6Promise.polyfill()

# 第二步骤：
### 针对vue-cli3项目
新建一个babel的配置文件 babel.config.js

`module.exports = {`
  `presets: [`
    `// '@vue/cli-plugin-babel/preset'`
    `[`
      `'@vue/app',`
      `{`
        `useBuiltIns: 'entry',`
        `polyfills: [`
          `'es6.promise',`
          `'es6.symbol'`
        `]`
      `}`
    `]`
  `],`
  `plugins: []`
`}`

配置： vue-cli3项目的配置信息统一写到vue.config.js

这里通过add方法，配置babel需要另外转换的文件

`transpileDependencies: ['node_modules/webpack-dev-server/client'],`
  `chainWebpack: config => {`
    `config.module.rule('compile')`
      `.test(/\.js$/)`
      `.include`
      `.add(resolve('src'))`
      `.add(resolve('test'))`
      `.add(resolve('static'))`
      `.add(resolve('node_modules/webpack-dev-server/client'))`
      `.add(resolve('node_modules'))`
      `.end()`
      `.use('babel')`
      `.loader('babel-loader')`
      `.options({`
        `presets: [`
          `['@babel/preset-env', {`
            `modules: false`
          `}]`
        `]`
      `});`
  `}`


function resolve(dir) {

  return path.join(__dirname, '.', dir);

}

transpileDependencies: ['node_modules/webpack-dev-server/client'],

  chainWebpack: config => {

    config.module.rule('compile')

      .test(/\.js$/)

      .include

      .add(resolve('src'))

      .add(resolve('test'))

      .add(resolve('static'))

      .add(resolve('node_modules/webpack-dev-server/client'))

      .add(resolve('node_modules'))

      .end()

      .use('babel')

      .loader('babel-loader')

      .options({

        presets: [

          ['@babel/preset-env', {

            modules: false

          }]

        ]

      });

  }


### 针对vue-cli2项目
创建一个.babelrc文件

{

  "presets": [

    "es2015" ,

    "stage-2"

  ],

  "plugins": [

    "transform-vue-jsx", 

    "transform-runtime",

    ["import", [{ "libraryName": "vant", "style": true }]]

  ],

}


在build文件夹下找到webpack.base.conf.js

在module.exports添加如下配置项

配置babel需要另外转换的文件时，可以根据你的项目实际引用的依赖，将其写进include数组中

const path = require('path')

function resolve (dir) {

  return path.join(__dirname, '..', dir)

}



module.exports = {

  context: path.resolve(__dirname, '../'),

  entry: {

    app: ["babel-polyfill", "./src/main.js"]

    // app: './src/main.js'

  },

  module: {

    rules: [

      {
        test: /\.js$/,

        loader: 'babel-loader',

        // include: [resolve('src'), resolve('test'), resolve('node_modules/webpack-dev-server/client')]

        query: {

          presets: ['es2015']

        },

        include: [

          resolve('src'), 

          resolve('static/js'), 

          resolve('test'), 

          resolve('node_modules/webpack-dev-server/client'),

          resolve('node_modules/vant')

        ]

      },

    ]

  }

}


vue-cli3已验证可以，vue-cli2未验证，因为我的项目是vue-cli3，，另外本人走了弯路，vue-cli3当作vue-cli2处理了，导致浪费了时间

参考地址： https://blog.csdn.net/Maggie_01/article/details/101159448








### JS语法转换-ES6转ES5（单个文件的转化--vue-cli2）
步骤：
### 1.新建项目
### 2.src中的index.js为你写的es6语法代码
### 3.初始化项目
### 4.安装所需的包
### 5.全局安装babel工具
### 6.安装转换包
### 7.新建.babelrc文件
### 8.完成，尝试
### 9.可更改命令

1.新建项目

项目目录结构：

app

   --src
        --index.js

2.src中的index.js为你写的es6语法代码

我们例子写：

let b = 1;

console.log(b);

const name = "肖二";

console.log(name);

3.初始化项目

npm init

得到node_modules文件夹，package.json文件，package-lock.json


4.安装所需的包

npm install --save-dev @babel/core @babel/cli @babel/preset-env

npm install --save @babel/polyfill

5.全局安装babel工具

npm install -g babel-cli

6.安装转换包

npm install --save-dev babel-preset-es2015 babel-cli

此时，package.json中，有如下：

"devDependencies": {

    "babel-cli": "^6.26.0",

    "babel-preset-es2015": "^6.24.1"

  }

7.新建.babelrc文件

添加以下内容：

{

    "presets": [

        "es2015"

    ],

    "plugins": []

}

8.完成，尝试

输入命令：babel src --out-dir dist

dist目录下面就生成了编译后的index.js文件，里面便是转换后的es5语法代码


"use strict";

var b = 1;

console.log(b);

var name = "肖二";

console.log(name);

es5中，都是使用var来定义，没有let const

9.可更改命令

通过修改package.json里面的别名来实现编译

"scripts": {

    "build": "babel src --out-dir dist"

  },

复制

运行：npm run build

相关链接：https://www.kancloud.cn/xiaomingjun/daily/1130346
