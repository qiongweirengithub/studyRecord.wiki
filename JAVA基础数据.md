# iterator
  
       踩坑过程: 
       Iterator<Item> filterItem3 = Iterators.filter(source.iterator(), new Predicate<Item>() {

            @Override public boolean apply(Item input) {
                return input.getX()==20;
            }
        });
        // 调用此句时, 会遍历迭代器, 遍历结束, 导致transform时获取的输入为空集合
        System.out.println(JSON.toJSON(filterItem3));

        List<ItemTrans> trans = Lists.transform(Lists.newArrayList(filterItem3), new Function<Item, ItemTrans>() 
        {
            @Override public ItemTrans apply(Item input) {
                return new ItemTrans(input.getX().toString());
            }
        });

       原因分析: 
![迭代过程](https://github.com/qiongweirengithub/studyRecord/blob/master/Iterators%23filter.png)
![核心函数](https://github.com/qiongweirengithub/studyRecord/blob/master/AbstractIterator%23coreFunction.png)
       1. 迭代结束, 将迭代器状态置为done, 导致迭代器已经遍历结束.
       2. 何时迭代结束的? -->  System.out.println(JSON.toJSON(filterItem3));
       3. 上述过程获取的是一个迭代器.

# Iterator 与 Iterable 的区别 
  
       iterator 是一个迭代器, (上述问题是, 一个迭代器只能使用一次)
       iterable 是一个可迭代对象, 通过 iterable.iterator 获取此对象的迭代器, 可获取多次
![](https://github.com/qiongweirengithub/studyRecord/blob/master/iterators%26iterable.png)

[迭代器设计](http://www.jb51.net/article/124373.htm)
[迭代器设计](https://blog.csdn.net/lemon_tree12138/article/details/50799562)

# 优点: 
 
       1. 只暴露给外部一个遍历方法, 不需要外部关心数据内部的组织结构.
       2. 元素游走访问的责任交给了迭代器对象, 而不是要访问的对象.

# 设计模式: 
![迭代器模式](https://github.com/qiongweirengithub/studyRecord/blob/master/IteratorPattern)



# Queue
## LinkedTransferQueue 

   生产消费模型 FIFO

![transferqueue-node](https://github.com/qiongweirengithub/studyRecord/blob/master/LinkedTransfer-Node.png)

![transferStruct](https://github.com/qiongweirengithub/studyRecord/blob/master/TransferQueue-struct.png)

## LinkedBlockingDeque


