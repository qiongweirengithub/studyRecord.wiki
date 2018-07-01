# HyStrix 解决的问题
    
![](https://github.com/qiongweirengithub/studyRecord/blob/master/Hystrix_service_normal.png) 
![](https://github.com/qiongweirengithub/studyRecord/blob/master/Hystrix_service_blockone.png.png)
![](https://github.com/qiongweirengithub/studyRecord/blob/master/Hystrix_service_blockmany.png.png.png)
    
# Hystrix 做了什么

     1. 控制连锁故障
     2. 提供降级机制
     3. 快速失败
     4. 及时恢复

# HyStrix 如何做的

    1. 使用 HystrixCommand 和 HystrixObservableCommand 封装对外部系统的调用
    2. 调用超时配置(根据配置的要求)
    3. 为服务提供线程池或者信号量隔离
    4. 提供对 服务调用成功,失败, 超时和任务拒绝的机制
    5. 提供服务异常的(超时,错误)的熔断机制
    6. 提供服务异常降级机制
    7. 提供监控和动态配置

# Hystrix 工作原理
[Hystrix工作原理](https://github.com/Netflix/Hystrix/wiki/How-it-Works)
[Hystrix工作原理](https://www.jianshu.com/p/e07661b9bae8)

# Hystrix 特性
![Future](https://github.com/qiongweirengithub/studyRecord/blob/master/HystrixFuture.png)

     
## 好文 : 
[业务场景分析](https://segmentfault.com/a/1190000005988895)
       
 