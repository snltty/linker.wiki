## client.json 客户端配置

如果你不使用monitor，不必理会

一般来说，只需要修改  **Name** 、**GroupId**、**加密证书**

```
{
  //当前使用的信标服务器
  "Server": "127.0.0.1:1802",
  //设备名
  "Name": "DESKTOP-1RSJ",
  //设备ID，为空时，登入后自动生成
   "Id":"",
  //所在分组
  "GroupId": "snltty",
  //对端通信加密
  "Certificate": "./snltty.pfx",
   "Password": "snltty"
  //共享数据
  "ShareMemoryKey": "cmonitor/share",
  "ShareMemoryCount": 100,
  "ShareMemorySize": 1024
}
```

## server.json 服务端配置
```
{
  //管理界面配置
  "SApi": {
    "WebPort": 1800,
    "WebRoot": "./web/",
    "ApiPort": 1801,
    "ApiPassword": "snltty"
  },
  //监听端口
  "ServicePort": 1802,
  //加密证书
  "Certificate": "./snltty.pfx",
  "Password": "snltty"
}
```