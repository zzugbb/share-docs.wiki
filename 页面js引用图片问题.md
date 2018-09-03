## 说明

页面js中的图片路径加载的域名为页面的域名，若js和页面不在一个地方，则出现图片路径问题。

需要获取js域名。给图片指定。

```js
// 计算访问本js时使用的域名
var __scripts = document.scripts;
var __jsHostname = __scripts[__scripts.length - 1].src.replace(/^(http:|https:)?\/\//, '').replace(/\/.*/, '');
var __imgPrefix = '//' + __jsHostname + '/a/b'; // 图片前缀
```
   
* [(转)CSS与JS中的相对路径引用简单介绍](https://www.cnblogs.com/aliceQin/p/4815022.html)
* [JS获取当前文件所在的文件夹全路径](https://blog.csdn.net/AlbenXie/article/details/70613473)
* [Javascript 获取当前JS文件路径](https://blog.csdn.net/zsg88/article/details/68921402) 