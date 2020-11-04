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

![QQ20201102-144430](https://gitee.com/shopboy/learn-sdk/raw/main/img/QQ20201102-144430.png)



> 调试环境无刷新，接收到一条消息

![QQ20201102-144452](https://gitee.com/shopboy/learn-sdk/raw/main/img/QQ20201102-144452.png)



至此，websocket SDK已经开发完成，如果还有更多功能，只需要在src目录下，不断增加具体功能类即可。

> 这里我把代码提交一下，版本v1.1.0  有兴趣可以下载下来，按照这章教程调用socket SDK服务，测试SDK功能