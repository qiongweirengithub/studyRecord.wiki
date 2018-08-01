# 总介绍:
![flow](https://github.com/qiongweirengithub/studyRecord/blob/master/transactionFlow.png)

[事务拦截器原理](https://blog.csdn.net/u010853261/article/details/78118619)

# 我的理解
## 关键类
```
1. 入口JdbcTemplate,
2. DataSourceUtils, 使用datasource获取数据库连接 
3. TransactionSynchronizationManager, -> threadLocal管理事务上下文, 保证是同一个对象. 核心方法(getResource()), 存储类型(*holder)
4. ConnectionHolder, 存储到TransactionSynchronizationManager的connection

5. TransactionAwareDataSourceProxy 数据库事务连接池代理, -> 获取连接, 获取connection前增加事务的一些操作.(事务上下文,autocommit=false)

6. DataSourceTransactionManager, 提供事务支持的函数, doGetTransaction, doBegin, doSuspend
7. AbstractPlatformTransactionManager, 事务模板, getTransaction()

https://blog.csdn.net/chjttony/article/details/6538452

```

## 特性: 原子性, 隔离性, 一致性, 持久性.
## 事务必须知识:

     事务是基于数据库链接Connection对象的, 要想保证事务, 必须保证是同一个链接.
     事务默认是自动提交的, 声明事务时, 需要关闭自动提交. 委托给具体实现PlateformTransactionManager接口的方法.
     对于事务一般会配置到数据库连接池上, 也就是说, 想要保证事务, 从连接池上获取的必须是同一个连接.
## ![connection](https://github.com/qiongweirengithub/studyRecord/blob/master/ConnectionProperty.png)     
## ![transactionStruct](https://github.com/qiongweirengithub/studyRecord/blob/master/transactionStruct.png)
## ![interface](https://github.com/qiongweirengithub/studyRecord/blob/master/transactionInterface.png)
## ![struct](https://github.com/qiongweirengithub/studyRecord/blob/master/Struct.png)
## spring framework 对事物管理的抽象:
     1. spring 本身不处理事物, 只是为各个平台提供事物处理的接口, 见上图, 具体的事物处理由各个平台实现接口来保证事务性.
     2. TransactionDefinition: 定义事务的属性, 隔离, 传播, 超时, 回滚规则, 只读事务

# 隔离级别: 见TransactionDefinition 定义
     1. ISOLATION_DEFAULT: 默认级别, 一般与3相同
     2. ISOLATION_READ_UNCOMMITTED : 未提交也可以读(可能导致脏读)
     3. ISOLATION_READ_COMMITTED : 提交可以读 
     4. ISOLATION_SERIALIZABLE : 事务按顺序执行
     5. ISOLATION_REPEATBLE_READ : 一个事务期间可以重复读(可能导致幻读)

# 传播行为: 见TransactionDefinition 定义
     1. PROPAGATION_REQUIRED: 有->加入, 无->新建
     2. PROPAGATION_SUPPORTS: 有->加入, 无->非事务运行
     3. PROPAGATION_MANDATORY: 有->加入, 无->异常
     4. PROPAGATION_REQUIRES_NEW: 有->挂起旧的并新建, 无->新建
     5. PROPAGATION_NOT_SUPPORTS: 有->挂起, 以非事务运行, 无->非事务运行
     6. PROPAGATION_NEVER: 有->异常, 无->非事务运行
     7. PROPAGATION_NESTED: 保存点机制

# 回滚规则:
     1. 默认: 运行时异常回滚, 检查型异常不会回滚,
     2. 可以指定回滚规则, rollbackfor:{}

# 编程式事务: TransactionTemplate
![struct](https://github.com/qiongweirengithub/studyRecord/blob/master/transactionTemplate.png)
     配置方法: 
     <!-- 创建模板 -->

    <bean id="transactionTemplate" class="org.springframework.transaction.support.TransactionTemplate">
        <property name="transactionManager" ref="txManager"></property>
    </bean>
     
    <!-- 配置事务管理器 ,管理器需要事务，事务从Connection获得，连接从连接池DataSource获得 -->
    <bean id="txManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"></property>
    </bean>

# 声明式事务(注解)
    <bean id="txManager" class="org.springframework.jdbc.datasource.DataSourceTransactionManager">
        <property name="dataSource" ref="dataSource"></property>
    </bean>
    <!-- 将管理器交予spring
        * transaction-manager 配置事务管理器
        * proxy-target-class
            true ： 底层强制使用cglib 代理
    -->
    <tx:annotation-driven transaction-manager="txManager" proxy-target-class="true"/>

    @Transactional(propagation=Propagation.REQUIRED , isolation = Isolation.DEFAULT)

# 支持aspectj的事务:

   ## springAOP事务
      springAOP的事务是由代理(cglib动态代理 和 java动态代理)实现的,
      cglib代理只能代理类的public, 并且类内部调用是不通过代理的. 

   ## aspectj 优点: 
      支持所有方法代理, 类内部调用同样满足事务特性.

   ## 配置:
      <tx:annotation-driven transaction-manager="b2bselfoperate_txmanager" mode="aspectj" />

# 支持 aspectj 的其他配置方法: [http://bencmai.iteye.com/blog/393182](aspecj)

[https://www.cnblogs.com/ysocean/p/7617620.html#_label0](收获链接)
[https://www.cnblogs.com/xusir/p/3650522.html](收获链接)
[https://www.cnblogs.com/kangyanxiang/p/4582483.html](需要读)
