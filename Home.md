Welcome to the front_simple_page_web wiki!
# 这是一个前后端分离的单页面前端项目
## 应用技术
1、**[node.js](http://nodejs.cn/)** 轻量、高效的JavaScript 运行环境

2、**webpack** 打包工具，Vue生成的是一系列列.vue文件，需要webpack解析成js、css文件，才能在浏览器正常访问

3、**vue全家桶**（[vue.js](https://cn.vuejs.org/index.html), vue-cli, [vue-router](https://router.vuejs.org/zh-cn/), vue-resource, vue-loader）一款轻量级、高性能、渐进式JavaScript 框架

4、**[iView](https://www.iviewui.com/)** 一套基于 Vue.js 的高质量 UI 组件库

5、**[mock.js](http://mockjs.com/)** 生成随机数据，拦截 Ajax 请求

6、**nginx** 前端服务器

## 搭建教程
### 一、安装node.js运行环境
1. 下载[node.js安装包](http://nodejs.cn/download/)，选择对应操作系统安装包（Windows 64为msi格式）
2. 双击下载的文件运行安装，一路next无悬念
3. 检验安装
* 打开命令提示符窗口（按`win+r`，输入`cmd`，点击回车）
* 输入命令
  `node -v`

回车，如果安装正常则打印出当前node.js的版本号（v-8.9.3）；

 `npm -v`

回车，如果安装正常则打印出当前npm的版本号（5.5.1）

![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/1.png)

 注：npm是nodejs提供的包管理工具，后续我们会使用npm安装众多的软件包
### 二、安装软件
1. **安装淘宝镜像。**在使用npm安装包时，有可能因为资源在国外造成包下载过慢。通过安装淘宝镜像，可以使用淘宝提供的国内镜像，加快包的下载安装速度。

  `npm install -g cnpm --registry=“https://registry.npm.taobao.org”`

2. **安装webpack**

  `cnpm install webpack -g`

注：使用cnpm命令是使用淘宝镜像下载安装包

3. **安装vue脚手架（vue-cli）。**通过vue脚手架，可以快速创建vue项目

  `npm install vue-cli -g`

### 三、创建一个Vue项目
1. **进入要创建项目的根目录**

  `cd 目录路径`

2. **使用vue-cli初始化一个vue项目**

  `vue init webpack 工程名称`

（工程名称不能用中文）

随后依次按提示输入，可直接回车选择默认值
* Project name:（Project name不能含中文和大写字母）
* Project description:（项目介绍）
* Author:（项目作者）
* Vue bulid:（回车选择默认值）
* Install vue-router:（输入Y回车）
* Use ESLint to lint your code:（使用ESLint规范化Vue代码，如果不规范编译时报错，本次不使用，输入n，回车）
* Set up unit tests:（输入n，回车）
* Setup e2e tests with Nightwatch:（输入n，回车）
* Should we run \`npm install\` for you after the project has been created?（按上下键选择No,I will handle that myself）
3. **安装插件**

* **进入vue-cli创建的工程目录**

  `cd 工程目录`（工程目录名同工程名称）

* **安装nodejs插件**（不要使用国内镜像cnpm安装）

  `npm install` 

  如果出现npm ERR!请输入命令重试

* **安装vue-router和vue-resource**

  `npm install vue-router vue-resource --save`

  注：--save参数的意义是把vue-router和vue-resource的配置写进项目配置文件

* **启动项目**

  `npm run dev`

* **测试**

  出现编译成功提示后，在浏览器输入http://localhost:8080，显示出 Welcome to Your Vue.js App 界面，即安装成功。

![](https://github.com/KonCheng/front_simple_page_web/blob/master/wiki/5.png)
## 填坑！！
执行`npm run dev`命令后，提示Error: Cannot find module 'opn'等

原因：依赖项没有被安装

解决方法： 

`cnpm install opn --save-dev`

安装后重新执行`npm run dev`
