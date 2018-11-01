
title: 使用说明
speaker: gbb
url: https://zzugbb.github.io/
transition: slide3
files: /js/demo.js,/css/demo.css,/js/zoom.js
theme: moon
usemathjax: yes
date: 2018年11月1日

[slide]
# nodeppt
## nodeppt-网页版演示库-使用说明

[slide]

## 本地部署
----
* npm install -g nodeppt {:&.rollIn}
* mkdir nodeppts && cd nodeppts
* mkdir demo.md
* nodeppt start -p 8080 -H 127.0.0.1
* http://127.0.0.1:8080/

[slide]
## 导出
----
* html版
    * nodeppt generate demo.md -a //导出指定 {:&.rollIn}
    * nodeppt generate -a  //导出全部，包含nodelist列表
* pdf版
    * url中添加 `?print=1` {:&.rollIn}
    * 谷歌 `ctrl+P` 选择另存为 pdf
    * 预览，横向, 保存

[slide]

## 基本语法指南
----
<pre><code class="markdown">
/* 先写总的配置 */
title: 这是title，网页名称
speaker: 演讲者名称
url: 设置链接
transition: 全局转场动效
files: 引入的js和css文件，多个以半角逗号隔开
theme: 皮肤样式
highlightStyle: 代码高亮样式，默认monokai_sublime
usemathjax: yes 启用MathJax渲染公式

/* 以&#91;slide&#93; 隔开每个ppt页面 */
&#91;slide&#93;
## 二级标题
这里写内容即可

&#91;slide&#93;
...
</code></pre>

[slide style="background-image:url('/img/bg1.png')"]

# 支持添加背景图片 {:&.flexbox.vleft}

使用方法：&#91;slide style="background-image:url('/img/bg1.png')"&#93;

完全style写法，更加灵活，视频背景、repeat背景更不在话下

[slide]
## 使用LaTex公式：
$$ x = {-b \pm \sqrt{b^2-4ac} \over 2a}.    s = ut + \frac{1}{2}at^2 $$
矩阵：\\( x = {\begin{bmatrix} 1 & 2 & 3 \\\\ 4 & 5 & 6 \end{bmatrix}}  \\)

[slide]

[magic data-transition="cover-circle"]
## 演示magic标签效果

-----
<div class="columns3">
  <img src="/img/girl.jpg" height="450">
  <img src="/img/girl.jpg" height="450">
  <img src="/img/girl.jpg" height="450">
</div>
========

## 演示cover-circle转场效果
-----

<div class="columns4">
  <img src="/img/girl.jpg" height="320">
  <img src="/img/girl.jpg" height="320">
  <img src="/img/girl.jpg" height="320">
  <img src="/img/girl.jpg" height="320">
</div>
[/magic]

[slide]
## 动效：fadeIn
----
* 列表支持渐显动效哦 {:&.fadeIn}
    * 使用方法
    * markdown列表第一条加上：{:&.动效类型}
* 动效类型
    * fadeIn {:&.bounceIn}
    * rollIn
    * bounceIn
    * moveIn
    * zoomIn

[slide]
# nodeppt快捷键介绍
[slide]
## 快速翻页
----
1. 输入页码，然后enter
2. 使用O键，开启纵览模式，然后翻页

[slide]
## 动效样式强调
----

这段话里面的**加粗**和*em*字体会动效哦~

按下【H】键查看效果

[slide]
## 支持zoom.js
----

增加了zoom.js的支持，在演示过程中使用`alt`+鼠标点击，则点击的地方就开始放大，再次`alt+click`则回复原状

[slide]

## 图片，点击全屏
----

![小萝莉](/img/girl.jpg "小萝莉")


[slide]

## 图片，禁止全屏
----

<img src="/img/girl.jpg" class="no-screenfull">

[slide]

[note]
##这里是note

使用n键，才能显示
[/note]

## 使用note笔记
### note笔记是多窗口，或者自己做一些笔记用的
---
按下键盘【N】键测试下note，

markdown语法如下：
```markdown
[note]
这里是note，{ 要换成中括号啊！！
{/note]
```
[slide]

## 使用画笔
### 使用画笔做标记哦~你也可以随便作画啊！
---
按下键盘【P】键：按下鼠标左键，在此处乱花下看看效果。

按下键盘【B/Y/R/G/M】：更换颜色，按下【1~4】：更换粗细

按下键盘【C】键：清空画板


[slide]

## 宽度不够？？
---
按下键盘【W】键，切换到更宽的页面看效果，第二次按键返回

 |less| sass | stylus
:-------|:------:|-------:|--------
环境 |js/nodejs | Ruby(这列右对齐) | nodejs(高亮) {:.highlight}
扩展名 | .less | .sass/.scss | .styl
特点 | 老牌，用户多，支持js解析 | 功能全，有成型框架，发展快 | 语法多样，小众
案例/框架 | [Bootstrap](http://getbootstrap.com/) | [compass](http://compass-style.org) [bourbon](http://bourbon.io) |

[slide]
## 使用overview模式
---
按下键盘【O】键。看下效果。

在overview模式下，方向键下一页，【enter】键进入选中页

或者按下键盘【O】键，退出overview模式

[slide]

## 更多玩法
---
https://github.com/ksky521/nodeppt

什么？这些功能还不够用？

socket远程控制可以在手机上摇一摇换页哦~

查看项目目录ppts获取更多帮助信息