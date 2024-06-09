## client.json 客户端配置
```
{
  //当前使用的信标服务器
  "Server": "127.0.0.1:1802",
  //设备名
  "Name": "DESKTOP-1RSJ",
  //所在分组
  "GroupId": "snltty",
  //客户端管理接口
  "CApi": { "ApiPort": 1803, "ApiPassword": "snltty", "WebPort": 1804, "WebRoot": "./web-client/"},
  //中继配置
  "Relay": {
    "Certificate": "./snltty.pfx",
    "Password": "snltty"

  },
  //打洞配置
  "Tunnel": {
    //加密证书
    "Certificate": "./snltty.pfx",
    "Password": "snltty"
  }
}
```

## server.json 服务端配置
```
{
  //中继加密秘钥，当客户端与服务端秘钥不一致时，无法使用中继
  "Relay": {
    "SecretKey": "snltty",
    "GuestRelay": false,  //是否允许游客中继，当秘钥不对时为游客
    "GuestRelayLmit": 102400 //游客中继限速  byte/s
  },
  //监听端口
  "ServicePort": 1802,
  //加密证书
  "Certificate": "./snltty.pfx",
  "Password": "snltty"
}
```