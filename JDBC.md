# 数据库连接关键词: 

     1. Connection接口协议, 定义数据库链接支持的操作(java.sql.Connection)
          (1). 直连: 
               Connection con = DriverManager.getConnection("jdbc:mysql://127.0.0.1:3306/test","root", "");  

          (2). 数据库连接池
               Connection con = dataSource.getConnection();

     2.  Datasource接口协议, 定义数据库连接池支持的操作(javax.sql.DataSource)
            getconnection();

     3.  Statement接口协议, 定义Statement支持的操作(java.sql.Statment)
          语句的执行, 所有的sql都是通过Statement执行的   
           executeQuery(String);
           executeUpdate(String);
           execute(String, int);
           executeQuery(String, String[]);

           获取对象 stmt = conToUse.createStatement();

     4. PreparedStatement接口协议(java.sql.PreparedStatement)                     
           Statement增强版
           ps.setInt(1, 10);

     5. resultset接口协议, 定义数据返回结果的解析(java.sql.resultset)
            Object get**()接口;
  
# 核心-驱动

   1. com.mysql.jdbc.PreparedStatement, mysql-connector-java包
   2. PreparedStatement 类
        3,4接口的实现流程(基本是与服务器的通信过程)
   3. 所以实现了Statment的实现类, 最终都是由上述驱动实际与数据库通信的
      (相当于代理上述驱动实现实际的通信流程)

## JdbcTemplate执行流程:

   1. 关联 datesource. (实现了datasource接口的即可, 所以可以自动以datasource) 
   2. 通过 datasource提供的接口获取链接
   3. 通过 connection提供的接口生成statement对象
   4. 通过 Statement 对象执行sql
## 典型源码执行流程 : 
![JDBC](https://github.com/qiongweirengithub/studyRecord/blob/master/jdbc-query.png)


## jdbctemplate提供的方法:

   1. 提供的常用方法: query(string), update(), execute(), batchUpdate(), 
   
   2. 简单用法: 
        (1). String sql = "UPDATE employees SET last_name = ? WHERE id = ?";  
        (2). jdbcTemplate.update(sql, "Jack", 5);  

![process](https://github.com/qiongweirengithub/studyRecord/blob/master/JdbcTemplateProcesing.png)


### DataSourceUtils.getConnection()
     它首先查看当前是否存在事务管理上下文，并尝试从事务管理上下文获取连接，如果获取失败，直接从数据源中获取连接。
     在获取连接后，如果当前拥有事务上下文，则将连接绑定到事务上下文中。**

![jdbctemplate](https://github.com/qiongweirengithub/studyRecord/blob/master/JdbcTemplate.png)


# Mybatis
## 对象职责 : 
```
    sqlsessionfactory : sqlsession 工厂, 负责sqlsession的创建.
    sqlsession : mybatis的门面, 负责与用户交互, 完成数据库的 增删改查
    Executor : mybatis调度中心(获取Statementhandler, 获取连接, 执行Statement) 以及缓存的管理
    Statementhandler : 处理jdbc Statement对象
    parameterhandler : 负责对输入参数的处理
    resultsethandler : 负责对结果的转换
    typeHandle  : 负责数据类型的转换
     
    configuration :     
    

```




# 数据库连接池:
   ## 优点:
      跟其他的池化技术一样, 使用数据库连接池能够节省资源的创建和释放.
      1. 池化  2. 管理策略, 3. 避免泄露
   ## 常用连接池:
      1. dbcp, 2. cp30 3. Druid 4. proxool
# Droid支持 : 
  web监控, 连接有效性监控, 连接管理与控制, 支持一些插件配置()

# 常用的插件有： 
  监控统计用的filter:stat, 日志用的filter:log4j, 防御sql注入的filter:wall

# 基本的创建方法:
   datasource = new DruidDataSource();
   datasource.setDriverClassName("com.mysql.jdbc.Driver");
   dataSource.setUsername("root");
   dataSource.setPassword("11111111");
   dataSource.setUrl("jdbc:mysql://127.0.0.1:3306/jspdemo");
   dataSource.setInitialSize(5);
   dataSource.setMinIdle(1);
   dataSource.setMaxActive(10);     
   dataSource.setFilters("stat");                 // 启用监控统计功能
   dataSource.setPoolPreparedStatements(false);   // for mysql 

## spring 注入方法

   [完整实例](https://segmentfault.com/a/1190000005642328)

   [配置详情](http://blog.csdn.net/hj7jay/article/details/51686418)

   [配置详解2](https://www.cnblogs.com/wuyun-blog/p/5679073.html)

   
 