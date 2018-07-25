# spring 框架

![FrameWork](https://github.com/qiongweirengithub/studyRecord/blob/master/spring_framework.gif)


## 容器初始化
### factory初始化
![容器初始化](https://github.com/qiongweirengithub/studyRecord/blob/master/beanRgisterFlowComplete.png)
### bean初始化
![容器初始化](https://github.com/qiongweirengithub/studyRecord/blob/master/ApplicationContextInit.png)

## spring核心接口 
```
    自定义Person类，实现了
          BeanFactoryAware, 
          BeanNameAware,
          InitializingBean,
          DisposableBean接口：
    spring 容器接口
          InstantiationAwareBeanPostProcessorAdapter
          BeanPostProcessor
```
[核心接口与bean流程分析](https://blog.csdn.net/ysjian_pingcx/article/details/8968591)

## BeanFactory 接口
```
    . HierarchicalBeanFactory extends BeanFactory{}
    . root interface for bean container
    . spring 的 DI 就是通过BeanFactory接口实现的.
    . bean的加载方式 : xml配置读取,  @bean注释,  
    . bean 层级查找, 子接口实现 -> 父接口实现,
    . beanFactory的实现 应当实现 所有bean 生命管理周期的 接口.

```
### bean标准的初始化方法和顺序 :
![bean初始化](https://github.com/qiongweirengithub/studyRecord/blob/master/BeanFactory-function.png)
![bean初始化](https://github.com/qiongweirengithub/studyRecord/blob/master/beanLifeDetail.png)


## spring ApplicationContext
```
   1. beanFactory 只支持简单的bean管理.
   2. applicationContext 实现了
      (1). beanFactory
      (2). 自动注册特殊用途的bean, 例如实现了下述三种接口 
              1. BeanFactoryPostProcessor, (bean 创建之前对bean properties修改, 例如scope等信息)
              2. BeanPostProcessor,        (new bean instance创建之后, before bean initialization callbacks, 对bean进行操作).
              3. ApplicationListener       (实现这个接口注册为 application event listeners.)
              4. MessageSource  
              5. ApplicationEventMulticaster(实现这个接口, 可以管理一些ApplicationListener)

      (4). 通过 extend DefaultResourceLoader, 加载resource.
      (5). 时间分发, publishEvent(ApplicationEvent event), 
      (6). bean生命周期管理器 privat lifecycleProcessor
            -> Start all registered beans that implement Lifecycle and are not already running

```
### ApplicationContext 关键属性分析 :   
```
    private beanFactoryPostProcessors  -> list
    private LifecycleProcessor         -> bean 生命周期管理器
    ApplicationEventMulticaster        -> 时间分发器
    Set<ApplicationListener>           -> 时间listener
    close();                           -> LifecycleProcessor.close()
    destroy();                         -> LifecycleProcessor.close()
```
### 执行流程

![ApplicationContext](https://github.com/qiongweirengithub/studyRecord/blob/master/AbstractApplicationContext.png)

![lifeCycle](https://github.com/qiongweirengithub/studyRecord/blob/master/InitBeanLifeCycle.png)


## bean 生命周期
![](https://github.com/qiongweirengithub/studyRecord/blob/master/beanLife.png)


# AOP
```
https://blog.csdn.net/Jacabe/article/details/80089407
```

# spring 接口汇总
```
    1. ApplicationContextAware
    2. ApplicationListener
    
```
# spring 工具类
```
    1. AnnotationUtils.getAnnotation()
```
# spring 容器

```
ApplicationContext

```

## ApplicationContextAware 

```
/**
**实现这个接口, 根据 Class(或者bean的name) 从 spring的获取对应 的 bean
*/
package com.qunar.flight.pifa.b2b.context;
import org.apache.commons.lang3.Validate;
import org.springframework.beans.BeansException;
import org.springframework.context.ApplicationContext;
import org.springframework.context.ApplicationContextAware;
import org.springframework.stereotype.Component;

@Component
public class SpringContextHolder implements ApplicationContextAware {

    private static ApplicationContext applicationContext = null;

    @SuppressWarnings("unchecked")
    public static <T> T getBean(String name) {
        assertContextInjected();
        return (T) applicationContext.getBean(name);
    }

    public static <T> T getBean(Class<T> requiredType) {
        assertContextInjected();
        return applicationContext.getBean(requiredType);
    }

    @Override
    public void setApplicationContext(ApplicationContext applicationContext) throws BeansException {
        if (SpringContextHolder.applicationContext == null) {
            SpringContextHolder.applicationContext = applicationContext;
        }
    }

    /**
     * 检查ApplicationContext不为空.
     */
    private static void assertContextInjected() {
        Validate.validState(applicationContext != null,
                "applicaitonContext属性未注入, 请在applicationContext.xml中定义SpringContextHolder.");
    }
}

```


## ApplicationListener<ContextRefreshedEvent> 

```
/**
* 实现这个接口, 监听spring容器的所有bean是否都加载完毕
*/
private void scheduledQmonitor(){

        ScheduledExecutorService scheduledTask = Executors.newSingleThreadScheduledExecutor();
        // 定时任务与redis服务有关, 需要等bean加载结束才执行.
        // 此处的问题在于, 本方法是aspectj生成的切面类中, 只能通过容器获取bean, 所以碰到了获取为空的错误.
        // 如果这个类是一个普通的spring托管的bean, 可直接通过注释@PostConstruct执行, @PostConstruct会在所有的依赖注入完成后执行. 
        final RedisService redisService = SpringContextHolder.getBean(RedisService.class);

        scheduledTask.scheduleAtFixedRate(new Runnable() {
            @Override public void run() {
                // dosoming
            }
        }, 0,DateTimeConstants.SECONDS_PER_MINUTE *2, TimeUnit.SECONDS);

    }

    @Override public void onApplicationEvent(ContextRefreshedEvent event) {
        // 容器加载完成, 调用指定服务
        if(event.getApplicationContext().getParent()==null) {
            logger.info("加载bean结束2--");
            scheduledQmonitor();
        }
    }

```
[监听spring容器加载结束](http://zhaoshijie.iteye.com/blog/1974682)
[监听spring容器加载结束-postconstruct](https://www.cnblogs.com/rollenholt/p/3612440.html)




