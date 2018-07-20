# 异常: 上传文件过大, nginx 500 InternalError
  ![nginxUploadBuffer](https://github.com/qiongweirengithub/studyRecord/blob/master/nginxUploadBufferError.png)

# 相关概念

  client_body_buffer_size: 配置请求缓存体大小, 主体超过缓冲区大小，则完整主体或其一部分将写入临时文件.
                           如果NGINX配置为使用文件而不是内存缓冲区，则该指令会被忽略.
                           默认情况下，该指令为32位系统设置一个8k缓冲区，为64位系统设置一个16k缓冲区。 
                           该指令在NGINX配置的http，server和location区块使用。
 
  client_header_buffer_size: 请求头缓存

  client_body_temp_path:   临时文件地址, 当上传请求大于上述的 buffer 时, 才会将文件写入 client_body_temp_path 指定的路径中.需要注意指定路径的权限

  client_max_body_size:    限制能处理的请求的大小, 默认值1m, 如果超过这个大小, nginx会返回 HTTP 413(Request entity too large) 该指令在nginx的 server, location中.


  client_body_in_file_only : 用来禁用nginx缓存区, 并将请求体放入temp文件,
                             取值: off禁用写入文件, clean请求结束删除, on写入文件,请求结束不删除 
                             该指令用在 http, server, location中.

  
  client_body_in_single_buffer: 所有请求放入单个的缓存区.


#常用疑问: 
  ## 500 internal error :  缓冲区慢 && temp文件没有写权限.

![nginx500](https://github.com/qiongweirengithub/studyRecord/blob/master/nginxUploadBufferError.png)
   
## 413 entity too large : 请求体过大.

![nginx413](https://github.com/qiongweirengithub/studyRecord/blob/master/nginxUploadBufferError2.png)

  

[分析blog](http://blog.csdn.net/liujiyong7/article/details/20386455)




https://blog.csdn.net/qwssd/article/details/53576387
https://blog.csdn.net/wy757510722/article/details/75267431
http://www.cnblogs.com/zengkefu/p/5814780.html
https://blog.csdn.net/hguisu/article/details/8930668
https://www.cnblogs.com/wanghetao/p/3934350.html


