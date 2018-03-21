# 数据库连接池:
   ## 优点:
      跟其他的池化技术一样, 使用数据库连接池能够节省资源的创建和释放.
      1. 池化  2. 管理策略, 3. 避免泄露
   ## 常用连接池:
      1. dbcp, 2. cp30 3. Druid 4. proxool

#  基本的创建方法:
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

# spring 注入方法
   [http://blog.csdn.net/hj7jay/article/details/51686418](配置详情)
以dbcp为例, 介绍简单的配置参数:
   
 