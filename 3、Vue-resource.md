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


* 数据展示
