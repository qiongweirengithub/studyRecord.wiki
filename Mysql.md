# 优化 : 
[经典入门](https://tech.meituan.com/mysql-index.html)

![Mysql架构](https://github.com/qiongweirengithub/studyRecord/blob/master/mysqlStruct.png)

## mysql 存储引擎 
  
   1. MyISAM 与 Innodb
[常见索引区别](https://blog.csdn.net/zhangliangzi/article/details/51379274)

   2. 索引原理与优化
[原理篇](https://blog.csdn.net/zhangliangzi/article/details/51366345)
[原理与优化实践](https://tech.meituan.com/mysql-index.html)
   

   3. sql查询计划语句 : explain ...
                explain extended ....
[explain字段分析](https://blog.csdn.net/xtdhqdhq/article/details/20377273)

   2. MySQL遵循最左前缀原理, 查询条件匹配到索引的左边开头, 才会走索引.
[博客](https://www.cnblogs.com/acode/p/7489258.html)

   2. 过滤性强的条件语句放前边.
   2. use index();
   3. 索引的高选择性(区分度), show index from table   ->  Cardinality字段代表索引中不重复记录的预估值
[Cardinality](https://www.cnblogs.com/olinux/p/5140615.html)
## 死锁分析

[死锁分析](http://www.jb51.net/article/106247.htm)




# Mysql 锁分析 
## mysql 锁与事务

      1. 表锁, 叶锁, 行锁
           mysql 支持的存储引擎: myiSAM, Innodb, 
           (1). MyiSAM : 只有表锁(读/写), 无事务概念, 锁力度大
           (2). InnoDB : 行锁 和 表锁, 支持事务(**存储引擎事务决定是否支持事务 和 事务的实现方式**).
                InnoDB中, 执行select,insert,update,delete等自动获取相关锁.
![InnoDB-MyISAM](https://github.com/qiongweirengithub/studyRecord/blob/master/InnoDB-MyISAM%E5%AD%98%E5%82%A8%E5%BC%95%E6%93%8E.png)

      2. MySQL InnoDB通过 锁协议 来实现事务的一致性和隔离性
         MySQL Innodb中“MVCC多版本一致性读”功能的实现是基于 undo-log(重点) 的
![InnoDB存储结构](https://github.com/qiongweirengithub/studyRecord/blob/master/MySqlRecordStruct.png)
         MVCC 流程分析: 
                           
[Mysql架构以及其事务支持分析](https://blog.csdn.net/zx64881926/article/details/75150421)


      3. 事务的 acid 不能保证更新丢失, **需要对事务过程加一定机制进行保证**. 
            (1). acid 面临的问题,事务并发调度的问题: 脏读（dirty read）,不可重复读（unrepeatable read）,
                                                幻读（phantom read）, 丢失更新：(第一类:A事务撤销时，把已提交的B事务的数据覆盖掉。第二类：A事务提交时，把已提交的B事务的数据覆盖掉。

            (2). 隐式事务／显示事务
                 隐式事务：　autocommit=true, 每条sql是一个事务．
                 显示事务：　autocommit=false, START TRANSACTION/BEGIN 开启事务, COMMIT/ROLLBACK 显式结束事务
            
            (3). 显式查看/设置隔离级别:
                  SELECT @@global.tx_isolation, @@session.tx_isolation;
                  SET GLOBAL/SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
                  
            (4). 解决acid事务并发调度问题方案:三级封锁协议
                 一级封锁协议: 事务T对R有写操作,T在读操作前必须对R加X锁(排它锁).直到事务结束才释放.
                 二级封锁协议: 一级封锁协议 + 事务T对R读取前添加S锁. 读完后释放S锁.
                 三级封锁协议: 一级封锁协议 + 事务T对R读取前添加S锁. 事务结束后释放S锁.

            (5). mysql提供的解决方案:意向锁解决并发调度问题, 隔离性级别(与三级封锁协议类似概念) 
                 Read Uncommitted、Read Committed、Repeatable Read、Serializable
                 上述隔离性级别同样是通过使用意向锁对数据操作前进行 **加锁**, 解决并发调度问题.
                 对于一个事务可以**指定其 隔离性级别** .

            (6). 事务的实现方式:  锁协议、MVCC、时间戳排序协议、有效性检查协议

[事务深入理解与测试](https://blog.csdn.net/zyz511919766/article/details/49450849)
 

       3. 解决丢失修改--乐观锁和悲观锁
           (1). 首先乐观锁和悲观锁是一个思想,而不是具体的实现,**不要与数据库的 表锁,页锁,行锁, 混为一谈.**
           (2). 悲观锁: 假设我们操作数据期间, 其他程序会修改数据.
                       例如: 在进行操作时直接加 X 锁, 直到结束.
                乐观锁: 假设操作数据期间, 其他程序不会修改数据
                       例如: 进行操作时, 实际进行修改时, 与数据对比, 不同则进行修改, 否则放弃修改. MVCC



[InnoDB行锁与表锁-主键关系分析](http://blog.techbeta.me/2014/11/mysql-for-update/) 

[mysql事务与锁及测试](https://www.cnblogs.com/deliver/p/5730616.html)

[加锁原理分析](https://blog.csdn.net/xifeijian/article/details/20313977)

           分析数据库锁情况 : show status like 'innodb_row_lock%';





***
