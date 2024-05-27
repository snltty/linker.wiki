## 发布模式
1. **full** 是全功能
2. **monitor** 只包含监控功能
3. **network** 只包含组网功能

## 配置文件
1. 第一次运行后，在 configs/  文件夹下，会生成配置文件，可以根据需要进行修改，然后再次运行
2. 有哪些端口不想监听，设置为 0 即可

## 运行流程(仅network发布模式)
1. 修改 common.json，确定你想运行在哪个模式下
2. 有client模式，则可酌情修改client.json
3. 有server模式，则可酌情修改server.json

