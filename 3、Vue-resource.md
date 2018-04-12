# 通过Vue-resource添加一点动态数据
我们可以通过ajax或者axios进行http请求，获取后台服务器的数据在页面上显示。此外，vue也提供了vue-resource插件用于http请求
## 用法
* 在工程入口文件main.js中引入并使用vue-resource
```
import VueResource from 'vue-resource'

Vue.use(VueResource)
```
* 新建一个RankComponent.vue用于获取并展示数据
```
<template>

</template>

<script>
    export default {
        name: "RankComponent"
    }
</script>

<style scoped>

</style>
```
* 在Vue的生命周期钩子中获取数据
```
mounted: function () {
      this.$http.jsonp('https://api.douban.com/v2/movie/top250?count=10', {}, {
        headers: {},
        emulateJSON: true
      }).then(function (response) {
        this.books = response.data.subjects;
      }), function (response) {
        console.log(response);
      }
}
```
vue的生命周期钩子是指在Vue实例生命周期对应过程中执行的方法，我们可以利用生命周期钩子在Vue实例创建、挂载、销毁等多个过程中执行我们需要的代码

Vue的生命周期如下图

![](https://cn.vuejs.org/images/lifecycle.png)

* 数据展示
```
<div id="rankcomponent">
    <h2>Ranks</h2>
    <ul>
      <li v-for="book in books">{{book.title}}</li>
    </ul>
</div>
```
完整的RankComponent.vue文件如下
```
<template>
  <div id="rankcomponent">
    <h1>This is a title.</h1>
    <a href="mailto:cydyx00@vip.qq.com"> written by {{ author }} </a>
    <h2>Ranks</h2>
    <ul>
      <li v-for="book in books">{{book.title}}</li>
    </ul>
  </div>
</template>

<script>
  export default {
    name: "firstComponent",
    data() {
      return {
        author: 'KonCheng<cydyx00@vip.qq.com>',
        books: []
      }
    },
    mounted: function () {
      this.$http.jsonp('https://api.douban.com/v2/movie/top250?count=10', {}, {
        headers: {},
        emulateJSON: true
      }).then(function (response) {
        this.books = response.data.subjects;
      }), function (response) {
        console.log(response);
      }
    }
  }
</script>

<style scoped>

</style>
```
为RankComponent添加一条路由
```
import RankComponent from '@/components/RankComponent'
...
{
      path: '/rank',
      name: 'RankComponent',
      component: RankComponent
}
```
测试

在浏览器地址栏输入localhost:8080/rank，看到以下界面
![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/9.png)

## 解决Vue-Resource跨域请求问题
我们仿照上面写一个BookComponent.vue，并为它分配一个path为'/book'的路由，不过把http请求的内容换成如下内容
```
mounted: function () {
      this.$http.get('http://111.206.102.123:8080/test/book/get', {}, {
        headers: {},
        emulateJSON: true
      }).then(function (response) {
        this.books = response.data.books;
      }), function (response) {
        console.log(response);
      }
}
```
在浏览器地址栏输入localhost:8080/book，回发现页面并没有展示数据。（不要怀疑这个url没有返回数据，你可以在浏览器直接访问这个链接查看）

![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/10.png)

在本页面右键检查，在console控制台发现错误

![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/11.png)

```
Failed to load http://111.206.102.123:8080/test/book/get: No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost:8080' is therefore not allowed access.
```
原因：ajax和vue-resource不能进行跨域访问，请求源，即服务器也没有设置'Access-Control-Allow-Origin：*'的响应头信息

关于跨域请求的详细内容请点击阅读[此文章](https://segmentfault.com/a/1190000012469713)

解决方法：
* 服务器设置'Access-Control-Allow-Origin：*'的响应头信息

  需要服务器端，不采取
* 服务器返回jsonp数据

  需要服务器端，不采取
* 通过设置代理进行http请求
 
  修改config/index.js，配置代理
```
proxyTable: {
      '/api':{
        target:'http://111.206.102.123:8080/test',
        changeOrigin:true,
        pathRewrite:{
          '^/api':''
        }
      }
}
```
通过配置，可以把所有以/api开头的请求地址的'/api'转换成target参数配置的地址

参数列表
* target：目的地址
* changeOrigin：是否开启代理
* pathRewrite：代理重写规则

修改BookComponent.vue中的请求地址为'/api/book/get'，刷新页面，已经可以看到显示了数据，DONE!