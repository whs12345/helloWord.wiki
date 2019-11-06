#  第一天：webpack的安装和简单使用
## 一：webpack安装

1.创建项目文件（例如Helloworld）

2.npm i -D 是 npm install --save-dev 的简写，是指安装模块并保存到 package.json 的 devDependencies
    
     a)npm i -D webpack  安装最新稳定版本

     b)npm i -D webpack@<version>  安装指定版本

     c)npm i -D webpack@beta 安装最新体验版本

  执行命令后，生产package.json文件，该文件里包含依赖，scripts对象{}，配置执行脚本   全局安装（npm i -g webpack）

## 二：使用webpack

1.创建页面入口文件index.html

`<html>`

`<head>`

    `<meta charset="UTF-8" />`

`</head>`

`<body>`

    `<div id="app"></div>`

    <!--导入 Webpack 输出的 JavaScript 文件-->

    <script src="./dist/bundle.js"></script>

  `</body>`

`</html>`

2.创建js工具函数文件show.js

// 操作 DOM 元素，把 content 显示到网页上

`function show(content) {`

     `window.document.getElementById('app').innerText = 'Hello,' + content`

`}`

// 通过 CommonJS 规范导出 show 函数

module.exports = show

3.创建js执行入口文件main.js

// 通过 CommonJS 规范导入 show 函数

const show = require('./show.js')

// 执行 show 函数

show('Webpack')

4.Webpack 在执行构建时默认会从项目根目录下的 webpack.config.js 文件读取配置,重建该文件

 const path = require('path')

 module.exports = {

    // JavaScript 执行入口文件

    entry: './main.js',

    output: {

       // 把所有依赖的模块合并输出到一个 bundle.js 文件

       filename: 'bundle.js',

       // 输出文件都放到 dist 目录下

       path: path.resolve(__dirname, './dist')

    }

 }

三：运行代码

   1.执行npm run start(start为package.json文件scripts中的配置项)

   2.浏览其中打开index.html文件，查看效果


# 第二天：webpack中Loader的使用

## 一：引入css样式（Loader）

1.创建main.css文件

#app {   
    text-align: center;   
    background: red;   
    color: #fff;   
}

2.在main.js中引入main.js

// 通过 CommonJS 规范导入 CSS 模块

require('./main.css')

// 通过 ES6 规范导入 CSS 模块
import './main.css'

## 二：problem

1.至此，执行webpack会报错，原因是webpack不能解析原生css文件，**需要支持非js文件，需要使用weboack的Loader机制**

在webpack.config.js中天机module 

module.exports = {

     // JavaScript 执行入口文件

     entry: './main.js',

     output: {

       // 把所有依赖的模块合并输出到一个 bundle.js 文件

       filename: 'bundle.js',

       // 输出文件都放到 dist 目录下

       path: path.resolve(__dirname, './dist'),

    }, 

    module: {

       rules: [

          {

            // 用正则去匹配要用该 loader 转换的 CSS 文件
            test: /\.css$/,
        
            use: ['style-loader', 'css-loader?minimize'],

          }

       ]

   }

Loader 可以看作具有文件转换功能的翻译员，配置里的 module.rules 数组配置了一组规则，告诉 Webpack 在遇到哪些文件时使用哪些 Loader 去加载和转换。 如上配置告诉 Webpack 在遇到以 .css 结尾的文件时先使用 css-loader 读取 CSS 文件，再交给 style-loader 把 CSS 内容注入到 JavaScript 里。

注意：use 属性的值需要是一个由 Loader 名称组成的数组，Loader 的执行顺序是由后到前的；     
每一个 Loader 都可以通过 URL querystring 的方式传入参数，例如 css-loader?minimize 中的 minimize 告诉 css-loader 要开启 CSS 压缩。

其中，?minimize先不加，，后续添加

2.安装Loader

npm i -D style-loader css-loader

# 第三天：Plugin的使用

   Plugin 是用来扩展 Webpack 功能的，通过在构建流程里注入钩子实现，它给 Webpack 带来了很大的灵活性。

   webpack.config.js配置extract-text-webpack-plugin

   const path = require('path');

   const ExtractTextPlugin = require('extract-text-webpack-plugin');

   module.exports = {

     // JavaScript 执行入口文件

     entry: './main.js',

     output: {

        // 把所有依赖的模块合并输出到一个 bundle.js 文件

       filename: 'bundle.js',

       // 把输出文件都放到 dist 目录下

       path: path.resolve(__dirname, './dist'),

     },

     module: {

        rules: [

        {

           // 用正则去匹配要用该 loader 转换的 CSS 文件

           test: /\.css$/,

           use: ExtractTextPlugin.extract({

            // 转换 .css 文件需要使用的 Loader

            use: ['css-loader'],

           }),

         }

      ]

     },

     plugins: [

        new ExtractTextPlugin({

            // 从 .js 文件中提取出来的 .css 文件的名称

            filename: `[name]_[contenthash:8].css`,

       }),
    ]
  };

   先安装依赖   
   npm install extract-text-webpack-plugin@next --save-dev

   安装成功后重新执行构建，你会发现 dist 目录下多出一个 main_1a87a56a.css 文件，bundle.js 里也没有 CSS 代码了，再把该 CSS 文件引入到 index.html 里就完成了

   目前extract-text-webpack-plugin和webpack存在版本冲突问题

   新的 css extract 方案    
      mini-css-extract-plugin    
         与extract-text-webpack-plugin相比：
         1.异步加载
         2.没有重复的编译（性能）
         3.更容易使用
         4.特定于CSS

      extract-loader    











