# 为何使用设计模式:
   
       
# 设计原则: 
* 开闭原则 :  
    
        通过使用接口和抽象类, 做到 -> 扩展时不修改原有的代码.
* 里氏替换原则: 
 
        能够出现基类的地方一定能够出现子类. 
        基类被任意衍生类替换后, 软件功能不受影响, 才符合里氏替换原则.

* 依赖倒置原则 : 
 
        开闭原则的基础, 
        针对接口(抽象)编程而不是具体实现编程.

* 接口隔离原则 :
 
         使用多个 隔离的接口 而不是 单个接口
 
* 迪米特法则 : (最少知道原则)
 
        一个接口应当尽量少的与其他对象交互.

* 合成复用原则 :

        原则上尽量使用合成,复合的模式, 而不是继承模式.

# 设计模式  

* 普通工厂设计模式 : (大量对象需要创建, 实现同一个接口) 
  
        1. 同一接口,
        2. 对象创建

* 多个工厂方法模式, (大量对象需要创建, 实现同一个接口)

* 静态工厂方法模式, (大量对象需要创建, 实现同一个接口)

工厂类: 


# 设计模式
## Facade 模式:

        (1). 门面提供一个统一的接口( unified interface ) 进行管理所有子系统.
        (2). 子系统的高级接口抽象 -> 所有在一个门面管理下的子系统都可以实现一个抽象接口( unified interface ).
        (3). 门面通过组合子系统, 对所有子系统进行系统的管理.
[FacadePattern 代码参考](https://github.com/iluwatar/java-design-patterns/tree/master/facade)
![FacadePatttern](https://github.com/qiongweirengithub/studyRecord/blob/master/FacadePattern.png)

## Chain 模式:

        (1). 对于同一个请求(command objects), 可以进行链式handler(processing objects)进行处理, 直到被某一个handler处理结束.
[Chain 代码设计](https://github.com/iluwatar/java-design-patterns/tree/master/chain)
![ChainOfResponsibility](https://github.com/qiongweirengithub/studyRecord/blob/master/responsibilityChain.png)
  
  
## 回调模式
   核心思想: 通过接口来调用服务.
   1. 同步调用, 阻塞式回调, 同步等被调用放返回.
   2. 回调, 一种双向调用模式，也就是说，被调用方在接口被调用时也会调用对方的接口；
   3. 异步调用, A调用B,B通过接口反调用A提供的接口.
   JdbcTemplate  ->  模板模式+回调模式
   https://blog.csdn.net/c275046758/article/details/51509218

## async-method-invocation(异步方法调用) 
   
    使用场景 : 
      1. 服务执行时间很长.
      2. 同时会启动多个服务或者任务.
      3. 具体实例 : FutureTask, CompletableFuture and ExecutorService (Java), 分析见下面的链接
![异步回调模式架构](https://github.com/qiongweirengithub/studyRecord/blob/master/async-method-invocation.png)
[详见线程中的Future章节](https://github.com/qiongweirengithub/studyRecord/wiki/Threads)
     

## balking pattern

    1. 不需要执行时就不执行(也不阻塞,直接返回)
    2. 类需要控制状态字段

## Guarded Suspension Pattern
   
    1. 执行时判断状态(阻塞等待)
    2. 类需要控制状态字段

## Double Checked Locking Pattern


## bridge (柄体(Handle and Body)模式)

     1. 一个整体 存在 不同维度属性(手表-表链,电脑-品牌, 人-兴趣)
     2. 通过桥接模式组合不同维度的属性, 替代继承(继承会造成膨胀).
     3. 实际使用的例子 : JDBC的DriverManage去把对象注入在抽象接口当中
![BridgePattern](https://github.com/qiongweirengithub/studyRecord/blob/master/BridgePattern.png)
[桥接模式实例](http://www.jasongj.com/design_pattern/bridge/)
[详细分析](https://www.oschina.net/question/1435262_140274)


# command
   
    使用场景: 
      1. 调用过程复杂, 或者多次调用
      2. 调用前后需要对参数进行处理
      3. 调用前后的额外处理(日志,监控,缓存,历史记录等等)

    使用效果: 
      1. command对象调用的操作 与 实际执行操作的对象 进行解耦合.
      2. command对象可以进行扩展

    问题 : 
      1. 每次都需要新的 concreteCommand, 因为每一个command都有一个reveiver
         可以通过线程池进行隔离(Hystrix)

![Invoker](https://github.com/qiongweirengithub/studyRecord/blob/master/Invoker.png)   

##框架示例 (https://github.com/Netflix/Hystrix/wiki/How-To-Use#Asynchronous-Execution): 
      1. Hystrix 典型的命令模式

[标准示例](https://github.com/iluwatar/java-design-patterns/tree/master/command)

[示例](http://www.cnblogs.com/devinzhang/archive/2012/01/06/2315235.html)

CQRS : command-query-responsibility-segregation

      1. 命令-查询-职责分离模式
      2. 任何一个对象的方法可以分为两大类：
          (1). 命令操作, 不返回任何结果(void)，但会改变对象的状态。
          (2). 查询操作, 返回结果, 不改变系统的状态.
![CQRS](https://github.com/qiongweirengithub/studyRecord/blob/master/cqrs%E8%AF%BB%E5%86%99%E5%88%86%E7%A6%BB%E7%B1%BB%E5%9B%BE%E8%AE%BE%E8%AE%A1.png)

[标准示例](https://github.com/iluwatar/java-design-patterns/tree/master/cqrs)     

[读写分离架构分析与实现](http://www.cnblogs.com/yangecnu/p/Introduction-CQRS.html)

# decorator (wrapper) 
![decorator-pattern](https://github.com/qiongweirengithub/studyRecord/blob/master/docrete-pattern.jpg)
# delegation

    1. 一个接口定义一个对象的职能
    2. 代理通过引入一个对象实现上述接口.
    3. 通过代理 使用接口定义的功能

![delegation](https://github.com/qiongweirengithub/studyRecord/blob/master/delegation-pattern.png)

# event-aggregator (事件聚合模式)
   
    1. 如果一个系统中的Object需要监听很多的事件就会大大增加系统的复杂性. 监听者需要以一个找注册器.
    2. Event Aggregator 负责管理所有事件的注册, 
    3. 所有的事件关系都由Event Aggregator管理.



# data-bus
![date-bus](https://github.com/qiongweirengithub/studyRecord/blob/master/data-bus-pattern.png)

## factory-kit 
     

