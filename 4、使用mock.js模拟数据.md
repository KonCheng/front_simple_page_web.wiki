# 使用mock.js模拟数据
## 简介
[mock.js](http://mockjs.com/)可以通过拦截URL请求，按照配置的规则随机返回数据。使用mock.js可以让前端独立于后端程序进行开发、测试；并且不需要修改已经写好的HTML、vue代码，便于管理；通过随机数据提高测试的真实性。数据类型丰富，用法简单。

## 使用
详细用法请参考[官方文档](https://github.com/nuysoft/Mock/wiki/Getting-Started)。
### 安装mockjs
```
npm install mockjs --save-dev
```
### 使用mockjs
在src目录下创建mock文件夹，用于存放拦截ajax请求，生成mock数据的配置规则文件。

1. 在mock文件夹下新建index.js文件
2. 引入mockjs
```  
import Mock from 'mockjs'
```
3. 配置规则，生成数据
```
const data = Mock.mock(
  '/api/book/get',
  {
    'books|0-10': [{
      'id|+1': 1,
      'title': "@ctitle(2, 10)"
    }]
  }
)
```
拦截'/api/book/get'的请求，按下面的规则生成返回数据，具体语法请参考[官方文档](https://github.com/nuysoft/Mock/wiki/Syntax-Specification)。

4. 输出数据
```
export default {
  data
}
```
5. 在工程入口文件main.js中使用Mockjs数据
```
import mockdata from '@/mock'
```
测试

在浏览器输入localhost:8080/book，发现显示的数据已变为随机数据。
