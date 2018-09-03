## 背景
`post请求` 总是指定 `contentType: 'application/json'` ,为什么呢？

```js
$.ajax({
  url: url,
  type: 'post',
  data: JSON.stringify(data),
  contentType: 'application/json',
  success: function (data) {
  }
})
```

## 原因

1. `contentType` 一般默认`application/x-www-form-urlencoded`，`but` 后端对于 `post` 指定为 `'application/json'` 。

2. 则前端必须附加 `contentType: 'application/json'`

3. 指定了 `'application/json'`， 则参数格式必须为 `json字符串`。

## 为什么要指定为 `'application/json'`？

   因为默认的 `application/x-www-form-urlencoded` 提交数据时，按照`key1=val1&key2=val2 `的方式进行传输编码，而对于复杂的数据结构，并不能满足数据的传递，那么如何解决那？
 
   使用`application/json`这个`Content-Type`用来告诉服务端消息主体是序列化的 `JSON字符串`，则非常方便。

## 后端是如何解析传递的参数？

   前端使用 `JSON.stringify` 将json对象序列化为字符串，传递给后端，那么后端是如何解析的那？
   
   后端现在框架大都集成了此类方法，对于接收到的参数都直接以对象的形式使用了，以 `Spring MVC`为例，使用 `@RequestBody注解`, 直接读取请求body里面的值映射成参数。对于`@ResponseBody`,这个注解会直接把返回的对象以json形式写在body里。 
     
## 参考相关资料

* [$.ajax中contentType: “application/json” 的用法](https://blog.csdn.net/calyxmelo/article/details/54969244)
* [jquery ajax contentType为application/json](https://www.cnblogs.com/Anne3/p/7852456.html)
* [四种常见的 POST 提交数据方式](https://imququ.com/post/four-ways-to-post-data-in-http.html#toc-2)
* [Spring MVC是如何支持application/json的？](https://www.jianshu.com/p/7e1432aad92f)

