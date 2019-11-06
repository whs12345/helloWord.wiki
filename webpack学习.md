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









