# 通过vue-router搭建一个单页面应用
## vue-router的作用
vue-router（路由）可以通过URL访问不同的网页
## 使用
如果要在工程中使用它，必须通过Vue.use()明确地安装路由功能
```
import Vue from 'vue'
import VueRouter from 'vue-router'

Vue.use(VueRouter)
```
在本项目中，通过router/index.js文件安装路由功能，并在工程入口文件main.js中通过导入router/index.js使用。

## 添加一条路由的步骤
0. 导入Vue和vue-router
1. 定义（路由）组件
2. 创建并输出路由实例
3. 将组件映射到路由
4. 挂载到根实例
5. 设置路由渲染组件的位置（显示的位置）
## 利用本项目的根路由（/）理解上述步骤
0. 导入Vue和vue-router
  router/index.js文件是路由配置文件，在本文件中，通过一下代码导入Vue和vue-router
```
import Vue from 'vue'
import Router from 'vue-router'

Vue.use(Router)
```
1. 定义（路由）组件
  定义HelloWorld组件的代码如下
```
import HelloWorld from '@/components/HelloWorld'
```
2. 创建并输出路由实例
```
export default new Router({
  routes: [
  ]
})
```
3. 将组件映射到路由
  在路由实例的routes数组中添加
```
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld
    }
```
  完整的路由实例如下：
```
export default new Router({
  routes: [
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld
    }
  ]
})
```
  各参数释义：
  * path：路由路径
  * name：名称
  * component：对应组件

4. 挂载到根实例
  在工程入口文件main.js中，获取该路由实例
```
import router from './router'
```
  挂在到根实例
```
new Vue({
  el: '#app',
  router,  //此处为挂在到根实例
  components: { App },
  template: '<App/>'
})
```
5. 设置路由渲染组件的位置（显示的位置）
  在App.vue中添加\<router-view/>标签，\<router-view/>标签所在的位置即路由渲染的位置
```
<template>
  <div id="app">
    <img src="./assets/logo.png">
    <router-view/>
  </div>
</template>
```
  另外，可通过\<router-link>\</router-link>标签进行导航，\<router-link>\</router-link>标签默认会被渲染成一个\<a>标签
```
<router-link to="/">to Home</router-link>
```

## 为FirstComponent组件添加一条路由
上节把FirstComponent组件添加到了HelloWorld组件中，本次我们为FirstComponent单独建立一个页面，并为它添加一条路由

同项目根路由的步骤，我们添加一条新路由，但是无需重复上面已有的步骤

1. 在router/index.js文件中定义FirstComponent组件
```
import FirstComponent from '@/components/FirstComponent'
```
2. 将组件映射到路由实例
```
{
      path: '/first',
      name: 'FirstComponent',
      component: FirstComponent
}
```
此时完整的router/index.js文件如下
```
import Vue from 'vue'
import Router from 'vue-router'
import HelloWorld from '@/components/HelloWorld'
import FirstComponent from '@/components/FirstComponent'

Vue.use(Router)

export default new Router({
  routes: [
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld
    },
    {
      path: '/first',
      name: 'FirstComponent',
      component: FirstComponent
    }
  ]
})
```
3. 测试
  在浏览器地址栏输入localhost:8080/#/first，显示如下界面
![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/6.png)
## 细节
我们发现在地址栏，总会带有一个丑陋的#号，会影响用户体验，现在我们删掉它

在创建路由实例时，设置为history模式
```
mode: 'history',
```
完整代码如下
```
import Vue from 'vue'
import Router from 'vue-router'
import HelloWorld from '@/components/HelloWorld'
import FirstComponent from '@/components/FirstComponent'

Vue.use(Router)

export default new Router({
  mode: 'history',
  routes: [
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld
    },
    {
      path: '/first',
      name: 'FirstComponent',
      component: FirstComponent
    }
  ]
})

```
再次刷新浏览器，发现#号已经不见了，DONE!
![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/7.png)

## 动态路由匹配
下面介绍一个实际的业务场景：
  有一个用户信息组件，需要根据用户id显示不同的信息。例如我们要用/usr/KonCheng显示用户id为KonCheng的用户信息，用/usr/Zhaoz显示用户id为Zhaoz的用户信息，但是我们不肯为每一个用户添加一条路由，这时，我们就需要动态路由匹配。
### 用法
1. 创建一个UserComponent.vue用来显示用户信息
```
<template>
  <div id="usercomponent">
    <h1>This is usercomponent</h1>
  </div>
</template>
<script>
  export default {
    name: "NameComponent"
  }
</script>

<style scoped>
</style>
```
2. 为UserComponent添加动态路由
* 在router/index.js文件中定义FirstComponent组件
```
import UserComponent from '@/components/UserComponent'
```
  * 将组件映射到路由实例
```
{
      path:'/user/:id',  //注意此处的写法
      name:'UserComponent',
      component: UserComponent
}
```
3. 在UserComponent中处理用户id
  通过$route.params.id获取id
```
data() {
      return {
        id: this.$route.params.id
      }
}
```
  使用
```
this user's id is {{ id }} !
```
完整的UserComponent.vue文件如下
```
<template>
  <div id="usercomponent">
    <h1>This is usercomponent</h1>
     this user's id is {{ id }} !
  </div>
</template>
<script>
  export default {
    name: "NameComponent",
    data() {
      return {
        id: this.$route.params.id
      }
    }
  }
</script>

<style scoped>
</style>
```
### 测试
  在浏览器地址栏输入localhost:8080/usr/KonCheng，浏览器显示如下界面
![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/8.png)

