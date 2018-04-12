# Vue.js开发之旅第一步-Vue组件
* 推荐使用[WebStorm](https://download.jetbrains.8686c.com/webstorm/WebStorm-2018.1.exe)软件进行开发

## 项目结构
![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/2.png)

* build：build配置文件
* config：配置文件
* node_modules：node.js插件
* src：源文件目录，开发程序所在的目录
  * assets：资源文件、图片、js、css文件目录等
  * components：Vue组件目录
  * router：vue路由目录
  * app.vue：项目主页面，是其他页面和组件的容器
  * **main.js：项目入口文件**
* static：静态文件存放的目录，比如图片,js,css文件
* wiki：编辑github wiki的图片目录，请忽略

## Vue.js基础
请在[vue.js官网](https://cn.vuejs.org/v2/guide/index.html)学习Vue基础，这里简要介绍vue声明式渲染与数据绑定
### 声明式渲染
1、 创建一个.html文件，需包含一个id为'app'的\<div>[（或点击下载）](https://gist.githubusercontent.com/chrisvfritz/7f8d7d63000b48493c336e48b3db3e52/raw/ed60c4e5d5c6fec48b0921edaed0cb60be30e87c/index.html)

```
<!DOCTYPE html>
<html>
<head>
  <title>My first Vue app</title>
</head>
<body>
  <div id="app">
  </div>
</body>
</html>
```

2、 引入vue.js
```
<script src="https://unpkg.com/vue"></script>
```

3、 创建一个Vue实例
```
<script>
    var app = new Vue({
      el: '#app',
      data: {
        message: 'Hello Vue!'
      }
    })
</script>
```
4、 使用Vue模版语法
```
<div id="app">
    {{ message }}
</div>
```

用浏览器打开.html文件，会发现使用模版语法的地方，已经被替换成了Vue实例中用data声明的值。

![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/3.png)

### 数据绑定
在id为'app'的/<div>里添加一个input输入框
```
<input v-model="message" />
```

在输入框输入数值，会发现上面显示的数值随之改变，这就是vue的数据绑定.

![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/4.png)

除此之外，Vue还可以与从服务器获取来的值进行数据绑定.

## Vue组件
组件 (Component) 是 Vue.js 最强大的功能之一。组件可以扩展 HTML 元素，封装可重用的代码。在较高层面上，组件是具有特殊功能的自定义元素。可以像垒积木一样通过组合组件组成一个页面。
### 创建一个组件
1. 在components目录下，仿照app.vue创建一个FirstComponent.vue文件，在这个文件中，没有使用其他组件构建页面
```
<template>
  <div id="firstcomponent">
    <h1>This is a title.</h1>
    <a href="mailto:cydyx00@vip.qq.com"> written by {{ author }} </a>
  </div>
</template>
<script>
  export default {
    name: "firstComponent",
    data() {
     return {
        author: 'KonCheng<cydyx00@vip.qq.com>'
      }
    }
}
</script>

<style scoped>
</style>
```
2. 把这个组件应用到HelloWorld.vue中
  * 导入组件
    在<script></script>标签的第一行写
```
import FirstComponent from '@/components/FirstComponent'
```
    注：@表示项目的src文件夹，import文件时，可以不带文件的后缀名
  * 注册组件
    在data()数据后面添加
```
components :{
     FirstComponent
}
```
  * 使用组件
    在\<template>\</template>标签的\<div>\</div>里最后面添加
```
<FirstComponent></FirstComponent>
```
此时的HelloWorld.vue部分代码如下
```
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
    ...
    此处部分代码被隐去
    ...
      <li>
        <a
          href="https://github.com/vuejs/awesome-vue"
          target="_blank"
        >
          awesome-vue
        </a>
      </li>
    </ul>
    <FirstComponent></FirstComponent>
  </div>
</template>

<script>
  import FirstComponent from '@/components/FirstComponent'
export default {
  name: 'HelloWorld',
  data () {
    return {
      msg: 'Welcome to Your Vue.js App'
    }
  },
  components :{
    'FirstComponent' : FirstComponent
  }
}
</script>

```
  * 在浏览器输入localhost:8080，可以发现FirstComponent.vue的内容显示在页面最下方
![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/7.png)

### 注意组件和一个单独的页面中，使用Vue数据的方式不同
### 