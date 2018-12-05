1. 下载 `nginx`

2. 修改 `/conf/nginx.conf ` 配置文件
  
    指定了`端口80`, 指定了 `代理访问路径`,
    
    指定了允许`跨域访问`
    ```
    add_header Access-Control-Allow-Origin *;
    ```

3. 启动 `nginx` 
    点击 `nginx.exe` 即可。
 
4. 常用 `nginx` 命令--需进入nginx目录
    * 启动ng：直接双击 `nginx.exe`
    * 测试ng配置  `./nginx.exe -t`
    * reload配置 `./nginx.exe -s reload`
    * 关停ng     `./nginx.exe -s stop`



* [nginx 常见正则匹配符号表示](https://www.cnblogs.com/netsa/p/6383094.html)
* [nginx配置文件中$request_uri到底是指的url里哪部分](https://blog.csdn.net/HUXU981598436/article/details/81192081)