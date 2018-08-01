
# mysql  执行过程
[经典图片](https://www.cnblogs.com/liujiacai/p/7605612.html)

# 优化注意事项
```
     1. 非独立的列(数学运算)
     2. 前缀索引
     3. 多列索引和索引顺序
     4. 索引选择性
     5. 避免多个范围条件
     6. 覆盖索引
```
# 优化分析指令
```
     1. explain -> sql 执行计划
               type: system > const > eq_ref > ref > fulltext > ref_or_null > index_merge > unique_subquery > index_subquery > range > index > ALL 至少是range级别才行
               possible_keys(可选索引)， key(实际索引)， rows(扫描行数), Extra

     2. show index from table_name  ->  Cardinality,索引区分不预估值

 
```

# 优化 : 
[经典入门](https://tech.meituan.com/mysql-index.html)

![Mysql架构](https://github.com/qiongweirengithub/studyRecord/blob/master/mysqlStruct.png)

## mysql 存储引擎 
  
   1. MyISAM 与 Innodb
[常见索引区别](https://blog.csdn.net/zhangliangzi/article/details/51379274)
```
myisam与innodb使用的都是B+TREE
myisam: B+tree叶子节点存储的是数据地址（非聚集索引）  ->   非聚簇索引
innodb: B+tree叶子节点存储的是实际数据 (主索引存储数据，辅助索引存储的是主索引引用)   >   聚簇索引

```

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
## mysql 锁
      1. 表锁, 叶锁, 行锁
           mysql 支持的存储引擎: myiSAM, Innodb, 
           (1). MyiSAM : 只有表锁(读/写), 无事务概念, 锁力度大, 适合于读取请求多的系统.  
           (2). InnoDB : 行锁 和 表锁, 支持事务(**存储引擎事务决定是否支持事务 和 事务的实现方式**). 
                适合与写请求多的系统
                InnoDB中, 执行select,insert,update,delete等自动获取相关锁.
           (3). mysql锁类型 : X锁(排它锁),S锁(共享锁)
![InnoDB-MyISAM](https://github.com/qiongweirengithub/studyRecord/blob/master/InnoDB-MyISAM%E5%AD%98%E5%82%A8%E5%BC%95%E6%93%8E.png)

## 数据库事务
      1. 事务特性 (ACID): 
      2. 事务问题: 脏读（dirty read）,不可重复读（unrepeatable read）,幻读（phantom read）, 
                 丢失更新：(第一类:A事务撤销时，把已提交的B事务的数据覆盖掉。第二类：A事务提交时，把已提交的B事务的数据覆盖掉。
      3. 事务的隔离级别 : 
           RU(read uncommit)  →  性能最好, 但是会出现脏读,不可重复读.
           RC(read commited)  →  防止脏读, 会出现不可重复
           RR(repeatable read) →  防止脏读,不可重复读.
           Serializable               →  性能最低, 防止所有问题(包括幻读).
      4. mysql事务机制相关知识: 
           (1). 隐式事务／显示事务
                 隐式事务：　autocommit=true, 每条sql是一个事务．
                 显示事务：　autocommit=false, START TRANSACTION/BEGIN 开启事务, COMMIT/ROLLBACK 显式结束事务
           (2). 显式查看/设置隔离级别:
                  SELECT @@global.tx_isolation, @@session.tx_isolation;
                  SET GLOBAL/SESSION TRANSACTION ISOLATION LEVEL SERIALIZABLE;
                  查看隔离级别 : select @@session.tx_isolation; 
                  设置隔离级别 : set session tx_isolation = 'REPEATABLE-READ'
                  开始事务 : start transaction; .... ;commit;
                  查看在执行的事务 : select * from information_schema.innodb_trx\G
                 
## 事务与锁的关系
     事务为何需要锁: 
      1. 事务机制实现的基础是锁.
      2. 仅仅通过事务的特性无法保证数据的正确性(更新丢失).

## 事务隔离级别实现:
 
       事务隔离级别常用实现方式:  锁协议、MVCC、时间戳排序协议、有效性检查协议 
 
### MySQL InnoDB 锁协议来实现事务的隔离级别
           
           (1)解决acid事务并发调度问题方案:三级封锁协议
                 一级封锁协议: 事务T对R有写操作,T在读操作前必须对R加X锁(排它锁).直到事务结束才释放.
                 二级封锁协议: 一级封锁协议 + 事务T对R读取前添加S锁. 读完后释放S锁.
                 三级封锁协议: 一级封锁协议 + 事务T对R读取前添加S锁. 事务结束后释放S锁.

           (2). mysql提供的解决方案:意向锁解决并发调度问题, 隔离性级别(与三级封锁协议类似概念) 
                 Read Uncommitted、Read Committed、Repeatable Read、Serializable
                 上述隔离性级别同样是通过使用意向锁对数据操作前进行 **加锁**, 解决并发调度问题.
                 对于一个事务可以**指定其 隔离性级别** .
[锁协议实现事务分析](https://blog.csdn.net/huifeidedaxiang/article/details/79623256)

### MySQL Innodb MVCC实现事务的隔离级别 
         MVCC分为快照读和当前读.
           快照读：简单的Select操作，不加锁（也会有例外）
           当前读：特殊的读操作，Insert、Update、Delete操作，需要加锁
         MVCC操作详情:
           Insert：InnoDB在MVCC机制中，会在创建时间隐藏列更新为当前的事务ID，删除时间列是undefined
           Select：MVCC中只会返回创建时间小于或等于当前事务ID且删除时间要么是undefined要么大于当前事务ID的记录，两个条件都满足的记录才是正确的
           Delete：MVCC会在删除时间列更新当前事务ID，然后真正删除是由MySQL后台运行的独立线程去定时清理的
           Update：MVCC中的Update被拆分成了Insert和Delete操作，显示插入一个更新后的记录（主键可能重复），然后标记原始记录，等待其被删除
         “MVCC多版本一致性读”功能的实现是基于 undo-log(重点) 的
![InnoDB存储结构](https://github.com/qiongweirengithub/studyRecord/blob/master/MySqlRecordStruct.png)

[MVCC流程](http://www.cnblogs.com/chenpingzhao/p/5065316.html)
[MVCC流程](https://blog.csdn.net/heroqiang/article/details/79024333)
![MVCC流程图](https://github.com/qiongweirengithub/studyRecord/blob/master/MVCC_FLOW.png)                           

[Mysql架构以及其事务支持分析](https://blog.csdn.net/zx64881926/article/details/75150421)

[事务深入理解与测试](https://blog.csdn.net/zyz511919766/article/details/49450849)

[mvcc与锁-仔细阅读](http://www.cnblogs.com/cjsblog/p/8365921.html)

[InnoDB行锁与表锁-主键关系分析](http://blog.techbeta.me/2014/11/mysql-for-update/) 

[mysql事务与锁及测试](https://www.cnblogs.com/deliver/p/5730616.html)

[加锁原理分析](https://blog.csdn.net/xifeijian/article/details/20313977)

### 解决丢失修改--乐观锁和悲观锁
        (1). 首先乐观锁和悲观锁是一个思想,而不是具体的实现,**不要与数据库的 表锁,页锁,行锁, 混为一谈.**
        (2). 悲观锁: 假设我们操作数据期间, 其他程序会修改数据.
                       例如: 在进行操作时直接加 X 锁, 直到结束.
                乐观锁: 假设操作数据期间, 其他程序不会修改数据
                       例如: 进行操作时, 实际进行修改时, 与数据对比, 不同则进行修改, 否则放弃修改. MVCC

分析数据库锁情况 : show status like 'innodb_row_lock%';





***
