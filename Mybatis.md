# MYBATIS












# 知识点 :
  ${}  ->   sql 拼接, 会引起sql注入
  #{}  ->   占位符号 , 防止 sql 注入

# 博客:
## 读写分离aop实现
[读写分离aop](https://blog.csdn.net/xlgen157387/article/details/53930382)
## 拦截器获取参数
[Intercept获取参数](https://www.cnblogs.com/EasonJim/p/7056270.html)



# mybatis一级缓存
## 缓存key: session 相关, 所以肯定是需要事务支持(保证是一个session) 
## 缓存更新策略: update 会 clear所有缓存
[二级缓存](https://www.jianshu.com/p/5ff874fa696f)

