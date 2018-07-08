[zuul](https://www.cnblogs.com/small-k/p/8137943.html)

[架构与流程分析](https://blog.csdn.net/haha7289/article/details/54312043)

[配置详解-细读](https://www.cnblogs.com/sstone/p/7283480.html)

[配置详解](https://www.cnblogs.com/xifenglou/p/8623548.html)
   
    1. 设置 zuul.prefix 可以为所有的匹配增加前缀, 例如 /api。 
    2. 代理前缀默认会从请求路径中移除(通过 zuul.stripPrefix=false 可以关闭这个功能).
    3. websocket无法进行拦截， 需要实现过滤器
    4. 可以通过

```
ApplicationConfiguration.java
@Bean
public PatternServiceRouteMapper serviceRouteMapper() {
    return new PatternServiceRouteMapper(
        "(?<name>^.+)-(?<version>v.+$)",
        "${version}/${name}");
}

(name)-(version)

这个意思是说"myusers-v1"将会匹配路由"/v1/myusers/**". 
```

```
zuul:
  routes:
    auth:
      path: /auth/**
      url: http://localhost:8761/auth-service/

    # 直接使用服务id ( point-service ) 进行关联
    point-service:
      path: /pointx/**               #                                   localhost:8800/pointx/search/point

    point:
      path: /search/point/**
      serviceId: point-service
      stripPrefix: false             # 增加这句, 不去掉前缀, 才行.. 一直404,  localhost:8800/search/point

    point2:
      path: /point/**
      serviceId: point-service       # 去掉前缀                            localhost:8800/point/search/point


    detail:
      path: /search/detail/**
      url: http://localhost:8812/search/detail
    operation:
      path: /operation/**
      url: http://localhost:8761/operation-service/*

#  ignored-services:
#  ignored-headers:
#  ignored-patterns:
#  prefix:
#  strip-prefix:


```
# Filter
   
[Filter使用与接口](https://blog.csdn.net/u011820505/article/details/79373594)

# 隔离性能提升与测试

[隔离性能测试](https://mp.weixin.qq.com/s/ESNDwnaMjgV8IPi9yHVHBw)


[权限](https://blog.csdn.net/qq_19301269/article/details/78920821)

[性能测试]（http://blog.didispace.com/zuul-vs-nginx-performance/） 