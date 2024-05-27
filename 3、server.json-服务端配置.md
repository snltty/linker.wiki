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
  "Password": "snltty"
}
```