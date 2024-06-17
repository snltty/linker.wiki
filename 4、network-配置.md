## client.json 客户端配置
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
  //对端通信加密证书
  "Certificate": "./snltty.pfx",
  "Password": "snltty"
  //客户端管理接口
  "CApi": { "ApiPort": 1803, "ApiPassword": "snltty", "WebPort": 1804, "WebRoot": "./web-client/"}
}
```

## server.json 服务端配置
```
{
  //中继加密秘钥，当客户端与服务端秘钥不一致时，无法使用中继
  "Relay": {
    "SecretKey": "snltty"
  },
  //监听端口
  "ServicePort": 1802,
  //加密证书
  "Certificate": "./snltty.pfx",
  "Password": "snltty",
  "SForward": {
    //服务器代理秘钥
    "SecretKey": "snltty",
    //网页端口，可以根据域名区分不同客户端
    "WebPort": 8088,
    //隧道端口范围，根据不同端口区分不同客户端
    "TunnelPortRange": [
      10000,
      60000
    ]
  },
}
```