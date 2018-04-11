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
       迭代结束, 将迭代器状态置为done, 导致迭代器已经遍历结束.
       何时迭代结束的? -->  System.out.println(JSON.toJSON(filterItem3));
