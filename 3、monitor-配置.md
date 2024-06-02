## client.json 客户端配置

如果你不使用monitor，不必理会

一般来说，只需要修改  **Name** 、**GroupId**、**加密证书**

```
{
  //信标服务器列表
  "Servers": [ {"Name": "默认","Host": "127.0.0.1:1802"}],
  //当前使用的信标服务器
  "Server": "127.0.0.1:1802",

  //设备名
  "Name": "DESKTOP-1RSJ",
  //所在分组
  "GroupId": "snltty",
  //共享数据
  "ShareMemoryKey": "cmonitor/share",
  "ShareMemoryCount": 100,
  "ShareMemorySize": 1024,
 
  //中继服务器列表
  "Relay": {
    "Servers": [{ "Name": "默认", "Type": 0, "SecretKey": "snltty", "Host": "127.0.0.1:1802", "Disabled": false }]
  },
  //打洞配置
  "Tunnel": {
    //外网端口服务器列表
    "Servers": [ { "Name": "默认", "Type": 0,  "Host": "127.0.0.1:1802", "Disabled": false }],
    "RouteLevelPlus": 0,
    //加密证书
    "Certificate": "./snltty.pfx",
    "Password": "snltty",
     //打洞协议
    "TunnelTransports": [
      {
        "Name": "TcpNutssb",
        "Label": "TCP、基于低TTL",
        "ProtocolType": "Tcp",
        "Disabled": false
      }
    ]
  }
}
```

## server.json 服务端配置
```
{
  //中继加密秘钥，当客户端与服务端秘钥不一致时，无法使用中继
  "Relay": {
    "SecretKey": "snltty"
  },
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