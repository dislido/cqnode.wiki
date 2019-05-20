从一个全新的项目开始开发CQNode模块
# 安装
文件目录：
```
cqnode-tutorial
|-package.json
```
运行`npm i @dislido/cqnode`安装CQNode  

# 尝试启动CQNode
在编写模块前，最好先尝试启动一次CQNode以确保所需配置已经准备好了
先创建一个文件`index.js`:
```javascript
const CQNode = require('@dislido/cqnode');

CQNode.createRobot();
```
然后运行`node .`  
如果你对酷Q HTTP API的配置正确并且启动了酷Q和HTTP API插件，那么控制台会输出以下文字
```
cqnode: 初始化中......
cqnode: 初始化完成
```
否则，会输出以下文字
```
cqnode: 初始化中......
cqnode warn: 未能获取到运行信息，可能因为酷Q或HTTP API插件未启动，CQNode会在接收到HTTP API启动事件后开始初始化
```
此时，应该检查酷Q HTTP API插件的配置是否正确