Welcome to the front_simple_page_web wiki!
# 这是一个前后端分离的单页面前端框架
## 应用技术
1、**[node.js](http://nodejs.cn/)** 轻量、高效的JavaScript 运行环境

2、**webpack** 打包工具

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
 注：npm是nodejs提供的包管理工具，后续我们会使用npm安装众多的软件包
### 二、安装软件
1. 安装淘宝镜像。在使用npm安装包时，有可能因为资源在国外造成包下载过慢。通过安装淘宝镜像，可以使用淘宝提供的国内镜像，加快包的下载安装速度。

`npm install -g cnpm --registry= https://registry.npm.taobao.org`

2. 安装webpack
`cnpm install webpack -g`

注：使用cnpm命令是使用淘宝镜像下载安装包

3. 安装vue脚手架（vue-cli）。通过vue脚手架，可以快速创建vue项目

`npm install vue-cli -g`

