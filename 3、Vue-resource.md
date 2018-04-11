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
