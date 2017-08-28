## nodejs安装
   ```
  1. 下载.msi安装文件，双击安装文件，按提示步骤进行安装 路径G:\Nodejs\nodejs

  2. 命令行输入 path 发现其中已有相关配置
      输入 node -v  显示v6.10.1
      输入 npm  -v  显示v3.10.10        (新版nodejs安装时自动配置了path并且集成安装了npm)
		  
  3. 配置npm的全局模块的存放路径以及cache的路径
        在上述目录下新建文件夹"node_global"及"node_cache"
        命令行输入 npm config set prefix "G:\Nodejs\nodejs\node_global" 
               及 npm config set cache "G:\Nodejs\nodejs\node_cache"

  4. 安装常用模块express（4.x版本中将命令工具单独分出来了,所有要先按装express-generator，否则创建项目时，会提示express命令没找到）
       npm install express-generator -g  （在上述文件夹对应生成）
       npm install express -g
   
      (以上命令会将express安装在\..\node_global的node_modules(自动创建)目录中,node_modules目录下会自动创建express目录。）
	
  5.系统变量下
       新建NODE_PATH 值为"G:\Nodejs\nodejs\node_global\node_modules"
       此时的path变量为G:\Nodejs\nodejs; 无需改变
    用户变量
       path 值为"G:\Nodejs\nodejs\node_global" 		  
    注意两个path变量区别。
		  
		  
  6. 命令行输入express --version  4.14.1
     输入path ：部分值为G:\Nodejs\nodejs;G:\Nodejs\nodejs\node_global;（前者为系统path，后者为用户path）
     
     命令行进入node， 输入require('express') 显示express的信息  安装完成。
		  
  ```		  
  ## 参考
    [NodeJS、NPM安装配置步骤(windows版本) ](http://xiaoyaojones.blog.163.com/blog/static/28370125201351501113581/)
