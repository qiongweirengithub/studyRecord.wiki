# 优化 : 
[经典入门](https://tech.meituan.com/mysql-index.html)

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