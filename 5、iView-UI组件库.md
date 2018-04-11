# 使用iView简便的为页面增加点美观度
[iView](https://www.iviewui.com/)是一套基于Vue2.x的组件库
## 安装
```
npm install iview --save-dev
```
## 使用
### 在工程入口文件main.js中引入
```
import iView from 'iview'
import 'iview/dist/styles/iview.css';  //引入默认样式文件

Vue.use(iView)
```
### 使用iView组件
参考[官方文档](https://www.iviewui.com/components/button)，在HelloWorld.vue中添加一个加载按钮
```
<Button type="primary" :loading="loading">Loading...</Button>

data () {
    return {
      loading: true
    }
}
```
测试

启动服务器，在浏览器地址栏输入localhost:8080，发现下方有一个正在旋转且不可点击的按钮，说明iView组件引入成功

修改loading的值为false
```
data () {
    return {
      loading: false
    }
}
```
发现页面上的按钮停止了旋转且可以点击

## 自定义主题
iView允许开发者[自定义主题](https://www.iviewui.com/docs/guide/theme)
### 用法
* 在src目录下建立theme文件夹，用于保存样式文件
* 在theme文件夹下建立样式文件index.less，并写入以下内容
```
@import '~iview/src/styles/index.less';

// Here are the variables to cover, such as:
@primary-color: #8c0776;
```
* 在工程入口文件main.js中引入此样式文件
```
// import 'iview/dist/styles/iview.css';  //注释掉本行，取消其默认样式
import './theme/index.less';
```
测试
刷新页面，提示出错
```
Failed to compile.

Module not found: Error: Can't resolve 'less-loader'
```
原因：没有找到'less-loader'插件，无法解析.less文件

解决方法：使用npm安装
```
npm install less-loader --save-dev

npm install less --save-dev
```

启动服务器，打开页面，发现按钮的颜色已更改为自定义主题中配置的颜色。

修改更多主题配置，请参考[官方文档](https://github.com/iview/iview/blob/2.0/src/styles/custom.less)。