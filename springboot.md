# annotation
 
   1. @ConfigurationProperties()
   2. @Bean
   3. @ConditionalOnProperty(value = "spring.sleuth.log.slf4j.enabled", matchIfMissing = true)
   4. @ConditionalOnBean(CurrentTraceContext.class)

   5. @Target(ElementType.TYPE)

      @Retention(RetentionPolicy.RUNTIME)

      @Import(SchedulingConfiguration.class)

      @Documented

      public @interface EnableScheduling {}
     

      @Async  

```
/**
 * 调用方法 : @Import(MyBeanPostProcessor.class)
 * 预处理所有spring的bean, 实现接口 
 * @see BeanPostProcessor
 * @author qunar-qw
 * @date 18-7-11
 */
public class MyBeanPostProcessor implements BeanPostProcessor {

    private static final Logger logger = LoggerFactory.getLogger(MyBeanPostProcessor.class);
    
    @Nullable @Override public Object postProcessBeforeInitialization(Object bean, String beanName)
            throws BeansException {
        logger.info("=========Post process beans:{}", beanName);
        return bean;
    }

    @Nullable @Override public Object postProcessAfterInitialization(Object bean, String beanName)
            throws BeansException {
        return null;
    }
}


```
https://www.cnblogs.com/wmyskxz/p/9010832.html

http://www.ityouknow.com/springboot/2016/01/06/springboot(%E4%B8%80)-%E5%85%A5%E9%97%A8%E7%AF%87.html

http://www.ityouknow.com/

[官网中文教程](https://springcloud.cc/spring-cloud-dalston.html#spring-cloud-feign)
[入门经典目录](http://www.ityouknow.com/springboot/2016/01/06/springboot(%E4%B8%80)-%E5%85%A5%E9%97%A8%E7%AF%87.html)

[eurekaServer](https://blog.csdn.net/fxq8866/article/details/76934014)
[eurekaServer](http://www.ityouknow.com/springcloud/2017/05/10/springcloud-eureka.html)

[EurekaClient-server](https://blog.csdn.net/forezp/article/details/69696915)

[sringcloud 五大神器](https://www.cnblogs.com/ilinuxer/p/6580998.html)

[Feign源码分析](https://blog.csdn.net/forezp/article/details/73480304)

[项目教程系列](https://blog.csdn.net/forezp/article/details/70148833)



[JWT](https://github.com/jwtk/jjwt)
[JWT](https://blog.csdn.net/memmsc/article/details/78122931)

[分布式定时任务](https://my.oschina.net/u/267941/blog/1606056)
[分布式定时任务](https://blog.csdn.net/u014296316/article/details/80072366)


[Spring boot2.0遇到的坑](https://blog.csdn.net/qq_36752632/article/details/79497130)
[zipbin执行jar项目（2.0不支持zipkin注释）](https://zipkin.io/pages/quickstart.html)
[zipbin执行jar项目（2.0不支持zipkin注释）](https://windmt.com/2018/04/24/spring-cloud-12-sleuth-zipkin/)





# session 原理

https://blog.csdn.net/wojiaolinaaa/article/details/62424642


https://www.cnblogs.com/package-java/p/10240921.html


http://tomcat.apache.org/tomcat-5.5-doc/servletapi/javax/servlet/http/HttpSession.html

https://docs.spring.io/spring-session/docs/1.3.0.RELEASE/reference/html5/


