# 特性
* 支持持久化, 可以讲内存中的值存储到磁盘中.
* 支持多种数据结构, string(最大能存储512M), list, set, zset, hash
* 支持数据备份

## 优点:
* 读: 110000, 写:80000
* 单个操作是原子性的。多个操作也支持事务，即原子性

## redis

## 配置解读
```
   1. 配置文件必须要指定 ： # ./redis-server /path/to/redis.conf
   2. 可以指定内存的大小


https://blog.csdn.net/qq_14828239/article/category/7703664?orderby=UpdateTime
https://www.cnblogs.com/kreo/p/4423362.html
https://www.cnblogs.com/happyday56/p/3916388.html
http://redisbook.readthedocs.io/en/latest/internal/rdb.html

value数据结构 ：https://www.cnblogs.com/hjwublog/p/5639990.html

字典： https://www.cnblogs.com/sfwtoms/p/3946554.html


```


## jedis
```
    1. jedis 是 一个 redis 客户端
    2. 
```





