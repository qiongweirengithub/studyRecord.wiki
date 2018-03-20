# 总介绍:
## 特性: 原子性, 隔离性, 一致性, 持久性.
## ![transactionStruct](https://github.com/qiongweirengithub/studyRecord/blob/master/transactionStruct.png)
## ![interface](https://github.com/qiongweirengithub/studyRecord/blob/master/transactionInterface.png)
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
     1. PROPEGATION_REQUIRED: 


