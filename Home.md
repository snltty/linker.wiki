## 发布模式
1. **monitor** 只包含监控功能
2. **network** 只包含组网功能

## 配置文件
1. 第一次运行后，在 configs/  文件夹下，会生成配置文件，可以根据需要进行修改，然后再次运行
2. 有哪些端口不想监听，设置为 0 即可

## 运行流程

仅第一次运行时需要修改这些配置

1. 修改 common.json，确定你想运行在哪个模式下
2. 运行程序(直接运行或者安装为服务)，让其自动生成其它配置文件
3. 关闭程序
4. 有client模式，则可酌情修改client.json
5. 有server模式，则可酌情修改server.json
6. 重新运行

## msquic
1. 默认仅支持 win11+、linux <a target="_blank" href="https://github.com/dotnet/runtime/tree/main/src/libraries/System.Net.Quic">官方库说明</a>
2. 如果目录下存在 **msquic-openssl.dll**，在win10下，删除 **msquic.dll**，然后将 **msquic-openssl.dll** 更名为**msquic.dll**，这或许能让win10支持msquic
3. linux安装命令，debian/12  可以替换为具体的系统和版本
```
 apt update \
    && apt-get install -y --no-install-recommends curl \
    && curl -sSL -O https://packages.microsoft.com/config/debian/12/packages-microsoft-prod.deb \
    && dpkg -i packages-microsoft-prod.deb \
    && rm packages-microsoft-prod.deb \
    && apt-get update \
    && apt-get install -y libmsquic \
    && apt-get purge -y --auto-remove wget && apt-get clean && rm -rf /var/lib/apt/lists/*
```

