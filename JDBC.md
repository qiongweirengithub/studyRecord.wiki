# 数据库连接池:
   ## 优点:
      跟其他的池化技术一样, 使用数据库连接池能够节省资源的创建和释放.
      1. 池化  2. 管理策略, 3. 避免泄露
   ## 常用连接池:
      1. dbcp, 2. cp30 3. Druid 4. proxool

#  基本的创建方法:

``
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
    ##配置文件
`   url: jdbc:mysql:// localhost :3306/ newm
    driverClassName: com.mysql.jdbc.Driver
    username: root
    password: root
    filters: stat
    maxActive: 20
    initialSize: 1
    maxWait: 60000
    minIdle: 10
    maxIdle: 15
    timeBetweenEvictionRunsMillis: 60000
    minEvictableIdleTimeMillis: 300000
    validationQuery: SELECT 'x'
    testWhileIdle: true
    testOnBorrow: false
    testOnReturn: false
    maxOpenPreparedStatements: 20
    removeAbandoned: true
    removeAbandonedTimeout: 1800
    logAbandoned: true
`
    ## 配置详情
`   <!-- 阿里 druid 数据库连接池 -->
    < bean id = "dataSource" class = "com.alibaba.druid.pool.DruidDataSource"destroy-method = "close" >  
         <!-- 数据库基本信息配置 -->
         < property name = "url" value = "${url}" />    <!-- 之所以不配置driverClassName, 可根据url自动适配, 也可以显示配置 -->    
         < property name = "username" value = "${username}" />  
         < property name = "password" value = "${password}" />  
         < property name = "driverClassName" value = "${driverClassName}" />  
         < property name = "filters" value = "${filters}" />  
          <!-- 最大并发连接数 -->
         < property name = "maxActive" value = "${maxActive}" />
         <!-- 初始化连接数量 -->
         < property name = "initialSize" value = "${initialSize}" />
         <!-- 配置获取连接等待超时的时间 -->
         < property name = "maxWait" value = "${maxWait}" />
         <!-- 最小空闲连接数 -->
         < property name = "minIdle" value = "${minIdle}" />  
         <!-- 配置间隔多久才进行一次检测，检测需要关闭的空闲连接，单位是毫秒 -->
         < property name = "timeBetweenEvictionRunsMillis" value ="${timeBetweenEvictionRunsMillis}" />
         <!-- 配置一个连接在池中最小生存的时间，单位是毫秒 -->
         < property name = "minEvictableIdleTimeMillis" value ="${minEvictableIdleTimeMillis}" />  
         < property name = "validationQuery" value = "${validationQuery}" />  
         < property name = "testWhileIdle" value = "${testWhileIdle}" />  
         < property name = "testOnBorrow" value = "${testOnBorrow}" />  
         < property name = "testOnReturn" value = "${testOnReturn}" />  
         < property name = "maxOpenPreparedStatements" value ="${maxOpenPreparedStatements}" />
         <!-- 打开 removeAbandoned 功能 -->
         < property name = "removeAbandoned" value = "${removeAbandoned}" />
         <!-- 1800 秒，也就是 30 分钟 -->
         < property name = "removeAbandonedTimeout" value ="${removeAbandonedTimeout}" />
         <!-- 关闭 abanded 连接时输出错误日志 -->   
         < property name = "logAbandoned" value = "${logAbandoned}" />
    </ bean >
`
     

以dbcp为例, 介绍简单的配置参数:
   
 