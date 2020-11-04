# 如何从零自己编写一个JavaScript语言 SDK

## 前言

由于疫情等个人原因，一年没更新文章，在我开发的JS SDK上有许多人想有一些个性需求，问我SDK 怎么开发，今天再一次遇到，对此准备写一系列文章讲解从零开始开发一个跨平台SDK。



SDK的开发并不会很难，由于有一些JS基础 就可以开发出SDK，SDK的难点不在代码以及逻辑的复杂，而在你对整个架构的理解，如何更合理的规模每个模块，所以这里不只是讲技术如何开发，这里会讲下这个SDK的开发思路，以及我们自己对开发者的一些考量。



曾经负责过旧SDK维护，做过旧SDK改造支持小程序，直到3年前，各类小程序如雨后春笋般冒出来，导致曾经13年的SDK，已经不能跟上时代的步伐，每隔2个月就会有一个小程序平台出来，如果每个平台都开发一个SDK，一个bug，需要修改多份代码，例如：（微信、快应用、支付宝、百度、今日头条、QQ、抖音），旧SDK基于JS 对象开发，常年打补丁，须支持各大平台，存在改动大，维护难等问题，于是决定重新开发一个跨平台JS SDK。



在考量过程中，是用Livescript, Coffeescript, Typescript这类寄生语言，还是直接用JavaScript 进行了研究，由于这个夸平台SDK是希望全部源码开源，并且接口调用文档也开源，所以这里面有开源的考虑在其中，最终以代码简短，易读为主要目标，虽然现在Typescript比较热门，因为有些js 基础不是很扎实的，没法参与进来，我们希望这个SDK，谁都可以进行变更，最终选择了使用原生JavaScript。当然，这里跟曾经13年1.0写SDK的方式还是有不同，我们看下13年1.0SDK 结构如下

```
(function (window) {

    // 定义你的对象名称
    var Bmob = {};

    // 初始化你的SDK
    Bmob.init = function () {
        // ...
    };

    // 把sdk对象导出到浏览器window下
    window.Bmob = Bmob;

})(window, undefined);
```

特点是简单直观，只有一个js文件，如果需要实现项目级别SDK非常麻烦，文件相对混乱，目前新SDK目录结构

```
├── index.js  //入口文件
├── package-lock.json //包依赖管理文件
├── package.json   //包依赖管理文件
└── src //源码目录
    └── lib
    		└── app.js  //sdk逻辑
```



由于这次是夸平台基于npm构建，不能像之前一样，下载SDK ，必须来我们官网下载，我们需要支持npm install 安装，我们直接用npm来构造一个SDK。



## sdk开发的一些考虑

1. 初始化方式尽量与原先保持一致，让开发者第一眼看就如此简单。
2. 所有函数名称尽量保持原来的函数名称，这样从13年开始使用我们SDK，到今天很多习惯可以保留，照顾老用户，也方便曾经的客户升级到最新SDK。
3. 包尽可能小，尽量不使用第三方包，提高加载速度
4. 使用要简单，提高SDK接口的易用性，最大程度减少sdk接入方需要了解的细节。
5. 一个方法只做一件事，接口参数尽量少，并且接口值要易于理解，难理解的部分要通过函数翻译，例如我们接口$gt 大于某值，让开发者传入【>】 更容易理解。
6. 使用对象:一定要清楚自己的使用对象是谁，像我们这个JSSDK虽然是夸非常多平台，但主流使用对象就是微信小程序的开发人员。优先照顾这类人
7. 使用时间:一个SDK的生命周期是很长的，一旦发布任何修改都会影响到其他人，所以维护时间是比较长的，像我们旧的SDK，基本从13年，维护到19年。经过前端技术发展的几个时代，当年的前端技术都还是Jquery的天下。
8. 更新节奏: 开发者每天也比较忙，函数功能固定下来了，不要随便改，天天让开发者升级SDK，是比较痛苦的事情。特别像在微信小程序审核还如此严的情况下。





考虑上面这些我们就开始做吧

## 1.初始化SDK目录

```
mkdir learn-sdk
cd learn-sdk
npm init
```

![QQ20201029-150938](https://gitee.com/shopboy/learn-sdk/blob/main/img//QQ20201029-150938.png)

过程中让你输入SDK名称，输入后，其他回车即可。

完成后，目录下有一个package.json文件

```
{
  "name": "learn-sdk",
  "version": "1.0.0",
  "description": "学习一个SDK开发",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "sdk"
  ],
  "author": "magic",
  "license": "ISC"
}

```



## 2.使用安装Webpack来打包

**webpack** 是一个用于现代 JavaScript 应用程序的*静态模块打包工具*。当 webpack 处理应用程序时，它会在内部构建一个 [依赖图(dependency graph)](https://webpack.docschina.org/concepts/dependency-graph/)，此依赖图对应映射到项目所需的每个模块，并生成一个或多个 *bundle*。



```
// 安装Webpack
tanpeng:learn-sdk tanpeng$ npm install --save-dev webpack
npm WARN learn-sdk@1.0.0 No repository field.

+ webpack@5.3.1
added 81 packages from 121 contributors and audited 81 packages in 60.452s
found 0 vulnerabilities
```

这里没有指定webpack版本，他默认按照最新稳定版，目前目录结构

```
.
├── node_modules  //依赖目录
├── package-lock.json
└── package.json
```



`npm init` 只为我们生成了 package.json 文件。我们应当参照[CommonJS的目录规范](http://wiki.commonjs.org/wiki/Packages/1.0#Package_Directory_Layout)创建我们的文件夹和脚本文件。

webpack 更多知识，可以异步webpack官网

> https://webpack.docschina.org/guides/getting-started/



我们开始建立SDK目录，首先我们把我们写的所有SDK代码都放src目录下面

```
mkdir src
```



然后在建立整个SDK的目录结构

```
├── index.js
├── package-lock.json
├── package.json
└── src
    ├── index.html // 目前为空
    ├── index.js // 目前为空
    └── lib
    		└── app.js
```

我们写入默认测试代码

```
./index.js
```

```
module.exports = require('./src/lib/app')
```

根目录下面的index，我们只用来引入SDK的开始文件

然后app.js测试代码

```
./src/lib/app.js
```

这里是我们的sdk具体业务，由于是测试，我直接导出一个Bmob对象，里面只有一个Echo方法，返回1

```
const Bmob = global.Bmob || {}  //定义一个空对象

Bmob.Echo = ()=>{
  return 1
}
window.Bmob = Bmob  //导出到浏览器window 对象下 暴露一个公共变量
module.exports = Bmob // 导出Bmob对象
```





测试代码写好后，我们创建打包环境



在项目根目录下创建 webpack.config.js, 前面提到过 webpack 是基于 node环境的， 所以同样采用的是 Commonjs 包管理规范。



webpack.config.js代码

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

这里入口以根目录下面的index.js ,src为空的那个index先暂时不管他，待会我们运行npm run dev测试用。



webpack配置好后，我们可以测试代码打包压缩后的效果，命令行输入

```
npx webpack --config webpack.config.js
```

执行后，他会生成dist 目录，并且下面有个sdk.js  里面包含了app.js里面导出的对象。



## 3.编写测试代码

**现在SDK打包出来了，如何测试？**

很简单，我们src 下面有个index.html 我们在下面写入代码

```
<!doctype html>
  <html>
   <head>
     <title>学习SDK开发</title>
    <script src="../dist/sdk.js">
    </script>
   </head>
   <body>
    <script>
      // 打印执行Echo函数，Echo我们的值是1，输出结果为1
      console.log(Bmob.Echo())
    </script>

   </body>
  </html>
```



## 4.运行测试效果

因为我们这是简单的单HTML 引入js文件，直接进入src目录，双击浏览器打开看效果

![QQ20201029-170903](https://gitee.com/shopboy/learn-sdk/blob/main/img//QQ20201029-170903.png)



这样就基本完成了我们的H5 SDK 的架构，后面封装好业务就可以。这里我发布一个版本叫v1.0.0，大家需要学习的，可以克隆下来，代码地址 https://github.com/magic007/learn-sdk.git



大家注意没有，如果每次都需要执行```npx webpack --config webpack.config.js``` 去打包一次SDK才能刷新h5看效果，非常麻烦。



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

![QQ20201030-160725](https://gitee.com/shopboy/learn-sdk/blob/main/img//QQ20201030-160725.png)

成功打印出SDK输入内容，修改app.js输出，页面无需刷新，立刻输出最新内容，达到我们的预期，这样我们一个JavaScript SDK开发环境，就搭建好了。 这里说的是H5的SDK调试环境需要用到webpack-dev-server。其他像快应用，小程序则只要监听app.js变更就打包即可。这个前面有讲`webpack --watch` ，每次文件变更开发工具会自动刷新页面。

至此，代码提交给大家参考学习，版本v1.1.0



## 8.实现JavaScript webSocket SDK功能

现在SDK的基本架构与开发环境已经搭建好了，我们可以来真正编写SDK某个模块功能了。大多数时候，大家想写教程的时候却不是真正的业务，写业务的时候没有写成教程，之前由于时间太匆忙，Bmob的websocket 协议只支持了微信小程序，这次我们支持H5来介绍，如何实现一个socket SDK 功能。



webSocket是一种长连接，客户端连接服务器，需要服务度来支持，由于搭建服务端比较麻烦，这里直接用Bmob 的测试socket地址来实现socket SDK。示例地址：http://chatroom.bmob.cn/ 这地址之前引入的SDK是旧版h5 sdk，我们看sdk 代码地址: http://chatroom.bmob.cn/javascripts/bmobSocketIo.js  我们可以看到，曾经13年要实现一个这样的socket SDK，非常复杂足有4000行代码。



因为socket 有多个方法，打开、连接、监听等等方法，这时候，我们就不能跟Echo直接定义一个方法，需要新建个socket.js文件导出socket类 `module.exports = class socket{}`

```
const Error = require('./error')
const axios = require('axios');
const Emitter = {
  setup (target) {
    let listeners = []

    Object.assign(target, {
      on (type, handle) {
        if (typeof handle === 'function') {
          listeners.push([type, handle])
        }
      },
      emit (type, ...params) {
        listeners.forEach(
          ([listenType, handle]) => type === listenType && handle(...params)
        )
      },
      removeAllListeners () {
        listeners = []
      }
    })
  }
}

let wx = {}

/**
 * H5 WebSocket 接口封装信道
 */
module.exports = class socket {
  constructor(id = '') {
    if (id === '') {
      throw new Error(415)
    }
    this.config = {
      host: 'wss.bmobcloud.com'
    }
    Emitter.setup((this.emitter = {}))
    this.applicationId = id
    this.initialize()
  }
  handshake () {
    function complete (data) {
      if (data instanceof Error) {
        self.connecting = false
        self.onError(data.message)
      } else {
        return data.split(':')[0]
      }
    }

    let url = 'http://' + this.config.host + ':3010/socket.io/1/?t=' + new Date().getTime()
 
    return new Promise((resolve, reject) => {
      // Make a request for a user with a given ID
      axios.get(url, { headers: { 'content-type': 'text/plain' } })
        .then(function (response) {
          // handle success
          return resolve(complete(response.data))

        })
        .catch(function (e) {
          // handle error
          return resolve('request error', e)
        })

    })
  }
  initialize () {
    this.emitter.removeAllListeners()
    this.handshake().then(protocol => {
      try {
        let connectObj = this.connect(
          `wss://${this.config.host}/socket.io/1/websocket/` + protocol,
          {}
        )
        connectObj.then(res => {
          console.log(res, '连接成功...')
        })
      } catch (connectError) {
        console.error({ connectError })
        throw connectError
      }
    })
    this.on('close', () => {
      console.log('连接已中断,5秒后重新连接')
      setTimeout(() => this.initialize(), 5000)
    })

    return new Promise((resolve, reject) => {
      this.on('server_pub', data => {
        switch (data.action) {
          case 'updateTable':
            this.onUpdateTable(data.tableName, data.data)
            break
          case 'updateRow':
            this.onUpdateRow(data.tableName, data.objectId, data.data)
            break
          case 'deleteTable':
            this.onDeleteTable(data.tableName, data.data)
            break
          case 'deleteRow':
            this.onDeleteRow(data.tableName, data.objectId, data.data)
            break
        }
      })

      // 连接上socket.io服务器后触发的事件
      this.on('client_send_data', resp => {
        this.onInitListen()
      })
    })
  }

  onInitListen () { }

  connect (url, header) {
    // 小程序 wx.connectSocket() API header 参数无效，把会话信息附加在 URL 上
    const query = Object.keys(header)
      .map(key => `${key}=${encodeURIComponent(header[key])}`)
      .join('&')
    const seperator = url.indexOf('?') > -1 ? '&' : ''
    url = [url, query].join(seperator)

    return new Promise((resolve, reject) => {
      wx = new WebSocket(url)

      wx.onopen = resolve
      wx.onerror = resolve
      wx.onmessage = (packet => {
        try {
          let filter = function (str) {
            const { name, args } = JSON.parse(str)
            return { name, args }
          }
          let str = packet.data
          let startStr = str.slice(0, 4)
          // 检测心跳
          if (startStr === '2:::') {
            this.emit(false, true)
          }
          str = str.slice(4)

          // 截取后不能为空
          if (str === null || str === '') {
            return
          }
          const { name, args } = filter(str)
          let data = args == null ? '' : JSON.parse(args[0])
          this.emitter.emit(name, data)
        } catch (e) {
          console.log('Handle packet failed: ' + packet.data, e)
        }
      })
      wx.onclose = () => this.emitter.emit('close')

    })
  }

  on (message, handle) {
    this.emitter.on(message, handle)
  }

  emit (message, data) {
    data = data === undefined ? '5:::' : '2:::'
    message = message ? JSON.stringify(message) : ''
    wx.send(data + message)
  }

  emitData (name, data) {
    data = JSON.stringify(data)
    return { name: name, args: [data] }
  }

  updateTable (tablename) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: '',
      action: 'updateTable'
    }
    data = this.emitData('client_sub', data)
    this.emit(data)
  }

  // 取消订阅更新数据表的数据
  unsubUpdateTable (tablename) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: '',
      action: 'unsub_updateTable'
    }
    data = this.emitData('client_unsub', data)
    this.emit(data)
  }

  // 订阅行更新的数据
  updateRow (tablename, objectId) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: objectId,
      action: 'updateRow'
    }
    data = this.emitData('client_sub', data)
    this.emit(data)
  }

  // 取消订阅行更新的数据
  unsubUpdateRow (tablename, objectId) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: objectId,
      action: 'unsub_updateRow'
    }
    data = this.emitData('client_unsub', data)
    this.emit(data)
  }

  // 订阅表删除的数据
  deleteTable (tablename) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: '',
      action: 'deleteTable'
    }
    data = this.emitData('client_sub', data)
    this.emit(data)
  }

  // 取消订阅表删除的数据
  unsubDeleteTable (tablename) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: '',
      action: 'unsub_deleteTable'
    }
    data = this.emitData('client_unsub', data)
    this.emit(data)
  }

  // 订阅更新数据表的数据
  deleteRow (tablename, objectId) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: objectId,
      action: 'deleteRow'
    }
    data = this.emitData('client_sub', data)
    this.emit(data)
  }

  // 订阅更新数据表的数据
  unsubDeleteRow (tablename, objectId) {
    let data = {
      appKey: this.applicationId,
      tableName: tablename,
      objectId: objectId,
      action: 'unsub_deleteRow'
    }
    data = this.emitData('client_unsub', data)
    this.emit(data)
  }

  // 监听服务器返回的更新数据表的数据，需要用户重写
  onUpdateTable (tablename, data) { }

  // 监听服务器返回的更新数据表的数据，需要用户重写
  onUpdateRow (tablename, objectId, data) { }

  // 监听服务器返回的更新数据表的数据，需要用户重写
  onDeleteTable (tablename, data) { }

  // 监听服务器返回的更新数据表的数据，需要用户重写
  onDeleteRow (tablename, objectId, data) { }
}

```



我们写完后，这文件不到300行代码，却实现了跟曾经sdk一样的功能，我们下面导出到jssdk对象测试效果



由于需要发起http网络请求,拿到监听的token，这里用最常见的网络请求库axios。监听发送我们使用h5的socket原生方法。写好代码后，我们在app.js统一导出到SDK对象下。

```
const Socket = require('./socket')

const Bmob = global.Bmob || {}

Bmob.Echo = ()=>{
  return 'sdk 开发入门1'
}

// Socket通讯
Bmob.Socket = (id) => new Socket(id)
Bmob.Socket = Socket
window.Bmob = Bmob
module.exports = Bmob
```



## 9.检验socket SDK功能

我们在src/index.js 里面写入监听 `Chat` 表变化，如果变化了，就打印新的值。

```
let Bmob = require('./lib/app')

console.log('进入测试页面')

console.log('Bmob', Bmob)

// 初始化socket 服务
let BmobSocketIo = new Bmob.Socket('6939cca7f50b0f983ad317727a913cd3')

// 订阅Chat表的数据更新事件
BmobSocketIo.onInitListen = function () {
  BmobSocketIo.updateTable("Chat");
};

// 监听服务器返回的更新表的数据
BmobSocketIo.onUpdateTable = function (tablename, data) {
  if (tablename == "Chat") {
    console.log('data', data);
  }
};

console.log(Bmob.Echo())
```



websocket是一种长连接，这里只要表记录变更即可打印数据，我们打开http://chatroom.bmob.cn/  来进行触发，这里是个群聊页面，只要发言，chat表就会新增一条记录，我们本地代码就会有打印，我们试试



1.分2个浏览器或者标签打开http://chatroom.bmob.cn/  与 `npm  run dev`



> socket 群聊天发送一条消息

![QQ20201102-144430](https://gitee.com/shopboy/learn-sdk/blob/main/img//QQ20201102-144430.png)



> 调试环境无刷新，接收到一条消息

![QQ20201102-144452](https://gitee.com/shopboy/learn-sdk/blob/main/img//QQ20201102-144452.png)



至此，websocket SDK已经开发完成，如果还有更多功能，只需要在src目录下，不断增加具体功能类即可。

> 这里我把代码提交一下，版本v1.1.0  有兴趣可以下载下来，按照这章教程调用socket SDK服务，测试SDK功能



## 10.如何生成在线文档

当我们SDK写完了，这时需要在线一份文档让开发者学习使用，这里推荐docsify， 我们使用makedown语法写好文档后，通过docsify 命令一键生成，再通过github的免费托管功能免费托管，我们看下效果

https://bmob.github.io/hydrogen-js-sdk/#/?id=登陆



![QQ20201103-111032](https://gitee.com/shopboy/learn-sdk/blob/main/img//QQ20201103-111032.png)



## 11.如何实现SDK跨平台

实现夸平台后，你只需要编写一套H5代码（或是微信小程序代码）就可以达到运行于多平台的目的，无需关心如何适配多平台的难题。这里最常见就是mpvue、uni-app之类的第三方跨平台UI框架，配合跨平台SDK，实现逻辑与UI都跨平台。



一个项目要实现夸平台，首先我们要理解平台是什么，平台提供了哪些功能，以及平台的差异。



首先我们得整理出SDK使用了哪些模块，整理出每个模块的用法。例如Bmob  的JavaScript SDK，登陆成功，都会用到本地存储，缓存登陆用户的详细信息，H5、微信、头条小程序都是有区别的，如何实现？



我们那SDK里面的存储跨平台举例，当然SDK不只是有存储、还有网络、文件上传等等各平台私有方法



首先我们在导出storage对象时判断当前SDK类型，我们看下Bmob SDK  `storage.js` 如何写的

```
const utils = require('./utils')

let storage
// //获取当前应用类型
const type = utils.getAppType()
// h5
if (type === 'h5') {
  storage = require('./webstorage')
} else if (type === 'wx') {
  // 小程序
  storage = require('./wxstorage')
} else if (type === 'hap') {
  storage = require('./hapStorage')
  // 快应用功能
} else if (type === 'nodejs') {
  // 快应用功能
  storage = require('./nodestorage')
}

module.exports = storage
```



上面首先 `const type = utils.getAppType()` 获取当前客户环境类型，根据类型，调用对应的存储方法，顺便学习下，如何判断当前环境，每个环境都有自己独特的全局变量，判断是否undefined即可

```
// 获取SDK类型
const getAppType = () => {
  const config = getConfig()
  let type
  // 小程序
  if (typeof wx !== 'undefined') {
    type = 'wx'
  }

  // html5
  if (typeof window !== 'undefined' && typeof type !== 'string') {
    type = 'h5'
  }

  // node
  if (typeof process !== 'undefined' && typeof type !== 'string') {
    type = 'nodejs'
  }

  // 快应用
  if (config.type === 3 && typeof type !== 'string') {
    type = 'hap'
  }

  return type
}

```



这样就实现开发者调用同一个函数名称，实现不同平台的兼容，跟对象里面的多态概念有点相似。

## 12.如何发布自己SDK 到npm 

当JavaScript SDK开发完成，可以发布到npm远程仓库，让开发者 npm install  SDK名称 ，即可引入你的SDK。



发布到npm只需要在项目下执行

```
npm publish
```

当然，前提要npm login 先登陆npm，对方才知道发送到哪个库，具体npm 的注册登陆，百度一下资料。我本地由于发布过Bmob的JavaScript SDK，这里直接执行`npm publish` 



```
npm notice 
npm notice 📦  learn-sdk@1.1.0
npm notice === Tarball Contents === 
npm notice 647B   package.json     
npm notice 10.2kB .DS_Store        
npm notice 41B    index.js         
npm notice 57B    README.md        
npm notice 158B   webpack.config.js
npm notice 841B   config/dev.env.js
npm notice 402B   config/pro.env.js
npm notice 370B   src/index.html   
npm notice 714B   src/index.js     
npm notice 448B   src/lib/app.js   
npm notice 781B   src/lib/error.js 
npm notice 7.2kB  src/lib/socket.js
npm notice === Tarball Details === 
npm notice name:          learn-sdk                               
npm notice version:       1.1.0                                   
npm notice package size:  5.5 kB                                  
npm notice unpacked size: 21.9 kB                                 
npm notice shasum:        4aac0b8ccf2fe0e168e01010c1fb816ccd7f6b3f
npm notice integrity:     sha512-JNN6vEORB7ly9[...]hJYM4leFMV+iQ==
npm notice total files:   12                                      
npm notice 
+ learn-sdk@1.1.0
```

> 发布SDK npm地址 https://www.npmjs.com/package/learn-sdk

就这样，一个npm包就发布成功，大家想下载下来，直接执行

```
npm install learn-sdk
```

大家写SDK如果觉得搭建框架麻烦，可以直接`npm install learn-sdk@1.0.0`  里面没有任何业务文件。只需基于上面增加自己的业务逻辑即可



## 13.版本管理

SDK 如果我们长期维护，势必会不断修改，这时就需要版本管理，首先需要了解版本定义的规则。

版本格式：主版本号.次版本号.修订号，版本号递增规则如下：

1. 主版本号：当你做了不兼容的 API 修改，
2. 次版本号：当你做了向下兼容的功能性新增，
3. 修订号：当你做了向下兼容的问题修正。

> 先行版本号及版本编译元数据可以加到“主版本号.次版本号.修订号”的后面，作为延伸。



**patch**：小变动，比如修复bug等，版本号变动 **v1.0.0->v1.0.1**

**minor**：增加新功能，不影响现有功能,版本号变动 **v1.0.0->v1.1.0**

**major**：破坏模块对向后的兼容性，版本号变动 **v1.0.0->v2.0.0**

> 更多资料查看 https://semver.org/lang/zh-CN/



目前我们打包还没版本号，每次打包出来的压缩文件在dist下 sdk.js 这时我们给SDK打包自动加上npm版本号，例如sdk-1.1.0.mini.js 怎么做？

首先我们npm的版本号记录在`package.json` ,我们打包的配置在`config/pro.env.js` 

我们修改打包配置`config/pro.env.js` 

```
const path = require('path');
const packageInfo = require('../package.json');
module.exports = {
  entry: './index.js',
  output: {
    filename: 'sdk-' + packageInfo.version + '.min.js',
    path: path.resolve(__dirname, 'dist'),
  }
};
```

这时运行

```
npm run build
```

dist目录下生成文件`sdk-1.2.0.min.js`

## 14.总结

本源码教程，从零开始搭建一个JavaScript SDK 过程最终形成本源码，讲解了SDK的设计理念，如何大家一个JavaScript SDK测试环境，如何实操一个SDK模块功能，如何实现跨平台，如何打包发布npm，如何生成开发文档以及在开发SDK中遇到的一些问题，最终解决这些问题，形成一个标准的SDK，如果你想构建一个JavaScript SDK，希望本源码教程能帮助到你，从零开始，我们一起出发。


