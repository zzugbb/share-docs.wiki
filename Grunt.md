# grunt

## 介绍
`Grunt`是 **JavaScript** 世界的构建工具。

## 为什么要用`grunt`？

Grunt 生态系统非常庞大，并且一直在增长。由于拥有数量庞大的插件可供选择，因此，你可以利用 Grunt 自动完成任何事，并且花费最少的代价，只要配置好 `Gruntfile` 文件, 就可以实现自动执行。

## 安装

```
npm install -g grunt-cli   //全局安装

//Grunt CLI的任务很简单：调用与Gruntfile在同一目录中的Grunt，
//这样带来的好处是，允许你在同一个系统上同时安装多个版本的 Grunt。
```

## 工作原理

每次运行 `grunt` 时，他就利用 `node` 提供的 `require()` 系统查找本地安装的 `Grunt`。正是由于这一机制，你可以在项目的任意子目录中运行`grunt` 。如果找到一份本地安装的 `Grunt` ，`CLI` 就将其加载，并传递`Gruntfile` 中的配置信息，然后执行你所指定的任务。

## Gruntfile

`Gruntfile`主要有以下几个模块组成。

* "wrapper" 函数
* 项目与任务配置
* 加载grunt插件和任务
* 自定义任务

### "wrapper" 函数

```
module.exports = function(grunt) {
  // Do grunt-related things in here
};
```
### 项目和任务配置

```
grunt.initConfig({
});
```

### 加载grunt插件和任务

```
// 加载能够提供"uglify"任务的插件。
grunt.loadNpmTasks('grunt-contrib-uglify');
```

### 自定义任务

```
// Default task(s)，可添加执行多个任务
grunt.registerTask('default', ['uglify']);
```

## 配置任务

### Grunt配置

`Grunt` 的 `task` 配置都是在 `Gruntfile` 中的 `grunt.initConfig` 方法中指定的。

此配置主要是以任务名称命名的属性，也可以包含其他任意数据。一旦这些代表任意数据的属性与任务所需要的属性相冲突，就将被忽略。


## 参考

* [grunt官网](https://www.gruntjs.net/)