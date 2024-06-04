## client.json 客户端配置

一般来说，只需要修改  **CApi** 和 **打洞加密证书**，其它的，都可以在管理界面中修改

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
  
  //客户端管理接口
  "CApi": { "ApiPort": 1803, "ApiPassword": "snltty", "WebPort": 1804, "WebRoot": "./web-client/"},
  //端口转发列表
  "Forward": { "Forwards": []},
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
  },
  //虚拟网卡
  "Tuntap": { "IP": "0.0.0.0", "LanIPs": [], "Running": false }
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