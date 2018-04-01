# 簡介：
* 接近实时， 轻微延时
* 集群（cluster）：

                 一个集群由一个名字表示， 默认为elasticsearch，                 
                 一个集群多个节点组成， 节点指定集群名称加入集群。
* 节点（node）： 

                 一个节点时一个集群中的服务器， 存储数据， 参与搜索和索引数据 (互相发现)。
                 节点也是由一个名字表示, 
                 集群的节点有任意多个。
* 索引（index）: 数据库
               
                 相似特征的文档的集合， 
                 索引由一个名字标识（全小写），
                 操作是基于索引(由索引名指引)的， 例如对某一个索引进行搜索， 删除， 等等 

* 类型（type）： 表
  
                 可以在索引中定义一个或多个类型， 
                 类型 是索引的逻辑分区，

* 文档（document）

                 可被索引的基础单元
                 格式为 JSON
                 存在于 /index/type 中， 必须被赋予一个 type
* 分片和复制

                 一个索引可以存储超过 单个节点的硬件限制的大量数据。
                 索引可以分片和（将索引划分为多份？）， 复制（多分）。
                 索引的分片具备完整的索引功能。

* 安装与使用
            
                 https://www.elastic.co/downloads/elasticsearch
                 ubuntu： jdk版本1.6以上
                 tar -zxvf elasticsearch-6.2.3.tar.gz
                 cd conf, 进行简单的配置， cluster名字， node名字
                 cd bin， 
                 ./elasticsearch 运行软件;  ./elasticsearch -d(后台方式) 

* 指令介绍 ：
                   
[elasticSearch入门指令](https://blog.csdn.net/u011404265/article/details/51321453)

[GEO指令](https://blog.csdn.net/bingduanlbd/article/details/52253542)

[GEO官方文档](https://www.elastic.co/guide/en/elasticsearch/reference/2.1/geo-point.html)

[csdn总览](https://blog.csdn.net/column/details/15461.html)

[指令实例](https://www.cnblogs.com/pilihaotian/p/5830754.html)
                  
* java api 客户端实现：

[搜索附近的人](https://blog.csdn.net/luosai19910103/article/details/53729783)
[搜索附近的人](https://blog.csdn.net/tianyaleixiaowu/article/details/76177583)


* 常用指令： 

           curl 'localhost:9200/_cat/nodes?v' 
           curl 'localhost:9200/_cat/indices?v'
           curl  'localhost:9200/locationsshare/_mapping/message'
           curl 'localhost:9200/locationsshare/_search?q=*&pretty'
           curl -H "Content-Type: application/json"  -XPOST 'localhost:9200/locationsshare/_search?pretty' -d ' {"query":{"match_all":{}}}'


   
* EROR LOG:

         1. java.lang.IllegalArgumentException: Validation Failed: 1: [geo_distance] center point latitude is invalid: 100.0;

        2. java.lang.IllegalArgumentException: The number of object passed must be even but was [1]   ->  必须时偶数
	   org.elasticsearch.action.index.IndexRequest.source(IndexRequest.java:360)
	   org.elasticsearch.action.index.IndexRequest.source(IndexRequest.java:347)
	   org.elasticsearch.action.index.IndexRequestBuilder.setSource(IndexRequestBuilder.java:161)
        2 原因分析 ： 
         IndexRequest request = esClient.prepareIndex(newRecord.getRepository(), newRecord.getTable()).setSource(record).request();
         setSource(record)， record 值应该是xml XContentBuilder (filed:value)格式， 不应该是XContentBuilder.toString  
       