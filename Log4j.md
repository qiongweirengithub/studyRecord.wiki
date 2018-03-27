# 包结构:
![package](https://github.com/qiongweirengithub/studyRecord/blob/master/Log4j_package.png)

# 门面模式:
  
# 核心类与方法解读:
## LoggerFactory:

* private static String STATIC_LOGGER_BINDER_PATH = "org/slf4j/impl/StaticLoggerBinder.class";  
* 使用classloader加载上述class(其实就是实现类), 所有实现了Log4j接口的包名称都是上述的.
* findPossibleStaticLoggerBinderPathSet()  ->  
* * 流程见下图, 目的获取实现类:
![process](https://github.com/qiongweirengithub/studyRecord/blob/master/Log4jFactory.png)

# 配置详解:


# Logback:
##  配置读取:
![配置读取](https://github.com/qiongweirengithub/studyRecord/blob/master/Logback_configure_read.png)
![flow](https://github.com/qiongweirengithub/studyRecord/blob/master/Logback_configure_readFlow.png)

# 链接:
* LINK: 
 [讲解](https://www.cnblogs.com/xing901022/p/4149524.html)
[slf4j, log4j, logback 讲解](https://www.cnblogs.com/Sinte-Beuve/p/5758971.html)




