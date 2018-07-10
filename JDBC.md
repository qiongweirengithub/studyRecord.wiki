# 数据库连接关键词: 

     1. Connection接口协议, 定义数据库链接支持的操作
          (1). 直连: 
               Connection con = DriverManager.getConnection("jdbc:mysql://127.0.0.1:3306/test","root", "");  

          (2). 数据库连接池
               Connection con = dataSource.getConnection();

     2.  Datasource接口协议, 定义数据库连接池支持的操作
            getconnection();

     3.  Statement接口协议, 定义Statement支持的操作       -> 语句的执行, 所有的sql都是通过Statement执行的   
           executeQuery(String);
           executeUpdate(String);
           execute(String, int);
           executeQuery(String, String[]);

           获取对象 stmt = conToUse.createStatement();

     4. PreparedStatement接口协议                      -> Statement增强版
           ps.setInt(1, 10);

     5. PreparedStatement 类
        3,4接口的实现流程(基本是与服务器的通信过程)

     6. resultset接口协议, 定义数据返回结果的解析
            Object get**()接口;
  


# JdbcTemplate:

   1. 封装上面的数据库连接执行过程, 与Datesource关联, 

   2. 提供的常用方法: query(string), update(), execute(), batchUpdate(), 
   
   3. 源码执行流程 : 

![JDBC](https://github.com/qiongweirengithub/studyRecord/blob/master/jdbc-query.png)

   简单用法: String sql = "UPDATE employees SET last_name = ? WHERE id = ?";  
        jdbcTemplate.update(sql, "Jack", 5);  

源码: public int update(String sql, PreparedStatementSetter pss) throws DataAccessException {
        return this.update((PreparedStatementCreator)(new JdbcTemplate.SimplePreparedStatementCreator(sql)),(PreparedStatementSetter)pss);
    }
![process](https://github.com/qiongweirengithub/studyRecord/blob/master/JdbcTemplateProcesing.png)

* **DataSourceUtils.getConnection()它首先查看当前是否存在事务管理上下文，并尝试从事务管理上下文获取连接，如果获取失败，直接从数据源中获取连接。在获取连接后，如果当前拥有事务上下文，则将连接绑定到事务上下文中。**

![jdbctemplate](https://github.com/qiongweirengithub/studyRecord/blob/master/JdbcTemplate.png)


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

   
 