
## 5.动态监听SDK源码变动

这时我们可以给SDK区分环境，例如是开发环境，还是测试环境，我们建立2个配置文件，来区分当前环境，例如我们SDK 运行**npm run dev** 就是开发环境 ，运行npm run pro 就是正式环境  运行npm run build 就是打包SDK代码，要实现这些，都得改我们npm 产生的 package.json 。



package.json 下面其中有个script 意思就是运行命令的定义，我们加入build，与watch

```
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack",
    "watch": "webpack --watch"
  },
```

npm run build：打包sdk压缩文件出来

npm run watch：监听变化



我们测试下，修改app.js 把return 1改为return 'sdk 开发入门'

```
const Bmob = global.Bmob || {}

Bmob.Echo = ()=>{
  return 'js sdk 开发入门'
}
window.Bmob = Bmob
module.exports = Bmob
```

刷新index.html 页面，立刻变为 js sdk 开发入门 ，我们随意改动app.js，刷新页面就能看到新的输出内容。这是由于webpack 监听了整个SDK源码，只要发生变更，立刻打包一个最新的文件到dist，所以index.js 静态页面刷新就能看到最新的内容。



## 6.实现SDK调试自动更新

改动SDK，能动态重新打包，那HTML文件能否也自动刷新，能否不需要我手动去刷新，实现更高的开发效率？

答案：是支持的



我们使用webpack-dev-server命令，在本地监听一个端口，运行HTML

## 7.使用 webpack-dev-server 

`webpack-dev-server` 为你提供了一个简单的 web server，并且具有 live reloading(实时重新加载) 功能。设置如下：

```bash
npm install --save-dev webpack-dev-server
```



我们在src/index.html 写入点文字

```
<!doctype html>
  <html>
   <head>
     <title>学习SDK开发</title>
   </head>
   <body>
    <div>这是一个示例页面</div>
   </body>
  </html>
```

我们在src/index.js 写入点输出

```
let Bmob = require('./lib/app')

console.log('进入测试页面')

console.log(Bmob.Echo())
```



这时我们来区分不同环境不同配置文件，我们在项目根目录建立一个config文件夹

```
mkdir config
touch config/dev.env.js  // 开发环境调试配置
touch config/pro.env.js  // 线上打包环境配置库
```



pro.env.js 把之前 webpack.config.js代码复制过来即可，目的就是打包成一个压缩js SDK

```
const path = require('path');

module.exports = {
  entry: './index.js',
  output: {
    filename: 'sdk.js',
    path: path.resolve(__dirname, 'dist'),
  },
};
```



dev.env.js 需要负责打包SDK与静态HTML，并监听端口，配置如下

```
const HtmlWebpackPlugin = require('html-webpack-plugin');
const {CleanWebpackPlugin} = require('clean-webpack-plugin');
const path = require('path');

module.exports = {
  entry: './src/index.js', // 入口
  output: {
    filename: 'sdk.js',
    path: path.resolve(__dirname, 'dist'),
  },
  plugins: [
    new CleanWebpackPlugin(), // 打包前清理旧文件
    new HtmlWebpackPlugin({title: 'dev', filename: 'index.html', template: 'src/index.html'})
  ],
  devServer: {
    contentBase: './dist',
    compress: true,
    open: true,
    port: 9001,
    overlay: true
  }
};
```

> 更多资料webpack 教程地址：https://webpack.docschina.org/guides/production/

上面的环境有2个配置文件，一般会有共同的配置，其实更好的做法是我们做一个公用的配置"common(通用)"  使用 webpack-merge 工具把他们合并成一个配置文件。这样就不会相同配置文件改动2次。



> webpack-merge 这块具体资料看这里：https://webpack.docschina.org/guides/production/

目前的目录结构

```
.
├── README.md
├── config
│   ├── dev.env.js
│   └── pro.env.js
├── dist
│   └── sdk.js
├── index.js
├── package-lock.json
├── package.json
├── src
│   ├── index.html
│   ├── index.js
│   └── lib
│       └── app.js
└── webpack.config.js
```



我们执行下面命令,入门没问题，我们就写入package.json 下面的script

```
webpack-dev-server --config config/dev.env.js
```

提示

```
Error: Cannot find module 'webpack-cli/bin/config-yargs'
```

> 由于我安装的最新的webpack v5.0.0以上把把，webpack-cli v4.0.0，和webpack-dev-server不兼容，所以我卸载了webpack、webpack-cli和webpack-dev-server：
>
> 查到相关问题资料：https://github.com/webpack/webpack-dev-server/issues/2759

由于webpack v5变化比较大，我们还是用 webpack v4版 ，先卸载 webpack 最新版

```
npm uninstall webpack webpack-cli webpack-dev-server
```

安装v4版本

```
npm install webpack-dev-server@3.10.3 webpack@4.42.0 webpack-cli@3.1.2 --save-dev
```

安装成功后，继续运行命令

```
webpack-dev-server --config config/dev.env.js
```

![QQ20201030-160725](https://gitee.com/shopboy/learn-sdk/raw/main/img/QQ20201030-160725.png)

成功打印出SDK输入内容，修改app.js输出，页面无需刷新，立刻输出最新内容，达到我们的预期，这样我们一个JavaScript SDK开发环境，就搭建好了。 这里说的是H5的SDK调试环境需要用到webpack-dev-server。其他像快应用，小程序则只要监听app.js变更就打包即可。这个前面有讲`webpack --watch` ，每次文件变更开发工具会自动刷新页面。

至此，代码提交给大家参考学习，版本v1.1.0


