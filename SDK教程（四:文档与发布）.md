
## 10.如何生成在线文档

当我们SDK写完了，这时需要在线一份文档让开发者学习使用，这里推荐docsify， 我们使用makedown语法写好文档后，通过docsify 命令一键生成，再通过github的免费托管功能免费托管，我们看下效果

https://bmob.github.io/hydrogen-js-sdk/#/?id=登陆



![QQ20201103-111032](https://gitee.com/shopboy/learn-sdk/raw/main/img/QQ20201103-111032.png)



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