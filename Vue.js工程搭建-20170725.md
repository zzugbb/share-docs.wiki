## Vue.js学习

   ### 参考资料
   
     [vue.js入门基础](http://www.imooc.com/learn/694) 
     [vue官网教程]（https://cn.vuejs.org/v2/guide/）
     [淘宝npm镜像安装](http://npm.taobao.org/)

   ### 准备工作
   
    命令行执行下方命令，安装淘宝镜像，为了之后安装各种包迅速快捷
    npm install -g cnpm --registry=https://registry.npm.taobao.org


   ### [Vue.js工程搭建](https://cn.vuejs.org/v2/guide/installation.html)
 
     全局安装 vue-cli                      （可以使用cnpm命令提速）
     $ npm install --global vue-cli
     创建一个基于 webpack 模板的新项目
     $ vue init webpack my-project
     安装依赖，走你
     $ cd my-project
     $ npm install
     $ npm run dev
 
 
   ### 知识点
   
     vue对象属性：data（数据）   methods（方法）   watch（监听）
     v-text 渲染数据
     v-if 控制显示
     v-on 时间绑定
     v-for 循环渲染
 
     vuejs组件之间调用
      ① 导入文件 import ... from  ''
      ② components 注册
      ③ 利用标签方式调用。
 
     vuejs大写会自动转换为小写，组件调用写标签的时候不要写驼峰式。

     props 从父组件向子组件传递参数。   
 
     window.localStorage可用于存储数据
 

